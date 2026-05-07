# **Using Argo CD with Terraform and EKS**

## **1. Main idea**

Use **Terraform** for infrastructure and platform bootstrap:

```text
Terraform → AWS VPC → EKS Cluster → Argo CD Installation
```

Use **Argo CD** for application delivery:

```text
Git Repository → Argo CD → Kubernetes workloads on EKS
```

Terraform should create the EKS platform. Argo CD should manage Kubernetes applications.

---

## **2. Recommended architecture**

```text
GitHub / GitLab
├── infra-repo
│   ├── vpc
│   ├── eks
│   └── argocd-install
│
└── app-config-repo
    ├── dev
    ├── staging
    └── prod
```

### **Responsibility split**

|**Tool**|**Responsibility**|
|---|---|
|Terraform|AWS infrastructure, VPC, EKS, IAM, node groups, add-ons|
|Helm provider|Install Argo CD into EKS|
|Argo CD|Deploy and sync Kubernetes apps from Git|
|Git|Source of truth|

The common Terraform EKS module creates Amazon EKS resources, and the Helm provider can manage Helm chart releases inside Kubernetes.  

---

## **3. Terraform creates EKS**

Example:

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = "devsecops-eks"
  kubernetes_version = "1.33"

  endpoint_public_access = true

  enable_cluster_creator_admin_permissions = true

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  addons = {
    coredns    = {}
    kube-proxy = {}
    vpc-cni    = {}
  }

  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      min_size       = 1
      max_size       = 3
      desired_size   = 2
    }
  }

  tags = {
    Environment = "dev"
    Terraform   = "true"
  }
}
```

---

## **4. Configure Kubernetes and Helm providers**

Terraform needs access to the EKS cluster so it can install Argo CD.

```hcl
data "aws_eks_cluster" "this" {
  name = module.eks.cluster_name
}

data "aws_eks_cluster_auth" "this" {
  name = module.eks.cluster_name
}

provider "kubernetes" {
  host                   = data.aws_eks_cluster.this.endpoint
  cluster_ca_certificate = base64decode(data.aws_eks_cluster.this.certificate_authority[0].data)
  token                  = data.aws_eks_cluster_auth.this.token
}

provider "helm" {
  kubernetes = {
    host                   = data.aws_eks_cluster.this.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.this.certificate_authority[0].data)
    token                  = data.aws_eks_cluster_auth.this.token
  }
}
```

---

## **5. Install Argo CD with Terraform**

Use the Helm chart through Terraform:

```hcl
resource "kubernetes_namespace" "argocd" {
  metadata {
    name = "argocd"
  }
}

resource "helm_release" "argocd" {
  name       = "argocd"
  namespace  = kubernetes_namespace.argocd.metadata[0].name

  repository = "https://argoproj.github.io/argo-helm"
  chart      = "argo-cd"

  version = "7.8.2"

  values = [
    file("${path.module}/values/argocd-values.yaml")
  ]
}
```

Argo CD has an official Helm chart, and Helm-based deployment is a standard way to install it into Kubernetes.  

---

## **6. Example Argo CD Helm values**

`values/argocd-values.yaml`

```yaml
server:
  service:
    type: LoadBalancer

configs:
  params:
    server.insecure: true

controller:
  replicas: 1

repoServer:
  replicas: 1

applicationSet:
  replicas: 1
```

For production, avoid `server.insecure: true`. Use TLS with an ingress controller and a valid certificate.

---

## **7. Create an Argo CD Application with Terraform**

After Argo CD is installed, Terraform can bootstrap the first Argo CD application.

```hcl
resource "kubernetes_manifest" "nginx_app" {
  manifest = {
    apiVersion = "argoproj.io/v1alpha1"
    kind       = "Application"

    metadata = {
      name      = "nginx-demo"
      namespace = "argocd"
    }

    spec = {
      project = "default"

      source = {
        repoURL        = "https://github.com/example-org/k8s-apps.git"
        targetRevision = "main"
        path           = "apps/nginx"
      }

      destination = {
        server    = "https://kubernetes.default.svc"
        namespace = "nginx"
      }

      syncPolicy = {
        automated = {
          prune    = true
          selfHeal = true
        }

        syncOptions = [
          "CreateNamespace=true"
        ]
      }
    }
  }

  depends_on = [
    helm_release.argocd
  ]
}
```

Argo CD compares Git state with the live cluster and can automatically sync the cluster when there is drift or a new Git change.  

---

## **8. Example application repo**

```text
k8s-apps/
└── apps/
    └── nginx/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml
```

Example `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

---

## **9. DevSecOps workflow**

```text
Developer pushes code
        ↓
CI builds Docker image
        ↓
CI scans image
        ↓
CI pushes image to ECR
        ↓
CI updates Kubernetes manifest in Git
        ↓
Argo CD detects Git change
        ↓
Argo CD deploys to EKS
```

Example image update:

```yaml
image: 123456789012.dkr.ecr.eu-central-1.amazonaws.com/api:v1.0.0
```

Changed to:

```yaml
image: 123456789012.dkr.ecr.eu-central-1.amazonaws.com/api:v1.1.0
```

Argo CD detects the Git change and syncs the new version to EKS.

---

## **10. Best practices**

### **Terraform best practices**

- Use Terraform for infrastructure, not every application deployment.
- Keep Terraform state in S3 with DynamoDB locking.
- Separate environments with workspaces or separate state files.
- Use modules for VPC, EKS, IAM, and add-ons.

### **Argo CD best practices**

- Use Git as the source of truth.
- Enable RBAC.
- Use SSO for production.
- Use `ApplicationSet` for many apps or many clusters.
- Enable `prune` carefully.
- Use `selfHeal` for controlled environments.
- Do not store plaintext secrets in Git.

### **Security best practices**

- Store secrets with External Secrets Operator, Sealed Secrets, SOPS, or Vault.
- Scan manifests before merging.
- Use branch protection.
- Require pull request approvals.
- Use ECR image scanning or tools like Trivy.
- Apply Kubernetes policies using Kyverno, OPA Gatekeeper, or Validating Admission Policies.

---

## **11. Simple command flow**

```bash
terraform init
terraform plan
terraform apply
```

Then check Argo CD:

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

Port-forward for local access:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

---

## **12. Summary**

The clean pattern is:

```text
Terraform provisions EKS.
Terraform installs Argo CD.
Argo CD deploys applications from Git.
Git becomes the source of truth.
```

For DevSecOps, this gives:

```text
version control + review process + audit trail + automated deployment + drift detection
```