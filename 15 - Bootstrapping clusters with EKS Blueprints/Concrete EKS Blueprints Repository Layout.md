# Concrete EKS Blueprints Repository Layout

The main goal of the repo is to separate:

• **Platform blueprint logic**  
• **Reusable modules**  
• **Environment-specific cluster definitions**  
• **GitOps / add-ons configuration**

A good structure looks like this:

```
eks-platform-blueprints/
│
├── README.md
├── docs/
│
├── global/
│   ├── providers.tf
│   ├── backend.tf
│   └── variables.tf
│
├── modules/
│   ├── eks-cluster/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── addons/
│   │   ├── cluster-autoscaler/
│   │   ├── aws-load-balancer-controller/
│   │   ├── metrics-server/
│   │   ├── external-dns/
│   │   └── karpenter/
│   │
│   └── security/
│       ├── irsa/
│       ├── rbac/
│       └── policies/
│
├── blueprints/
│   ├── base/
│   │   ├── addons.tf
│   │   ├── cluster.tf
│   │   └── networking.tf
│   │
│   └── production/
│       ├── addons.tf
│       ├── cluster.tf
│       └── security.tf
│
├── environments/
│   ├── dev/
│   │   ├── account.hcl
│   │   ├── cluster-dev.tf
│   │   └── variables.tf
│   │
│   ├── staging/
│   │   └── cluster-staging.tf
│   │
│   └── prod/
│       └── cluster-prod.tf
│
├── gitops/
│   ├── argocd/
│   │   ├── applications/
│   │   └── bootstrap.yaml
│   │
│   └── workloads/
│       ├── monitoring/
│       ├── logging/
│       └── platform-services/
│
└── scripts/
    ├── bootstrap.sh
    └── deploy.sh
```

---

# 1. `modules/` — Reusable Infrastructure Components

This contains **Terraform modules your platform team owns**.

Example:

```
modules/
  eks-cluster/
  addons/
  security/
```

Examples of modules:

### eks-cluster

Handles:

• EKS control plane  
• node groups  
• IAM roles  
• VPC integration  

Example:

```
modules/eks-cluster/main.tf
```

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"

  cluster_name    = var.cluster_name
  cluster_version = var.cluster_version

  vpc_id     = var.vpc_id
  subnet_ids = var.private_subnets

  eks_managed_node_groups = var.node_groups
}
```

---

### addons modules

Each add-on is modularized.

```
modules/addons/
   cluster-autoscaler/
   external-dns/
   metrics-server/
```

Example:

```
modules/addons/cluster-autoscaler/main.tf
```

```hcl
resource "helm_release" "cluster_autoscaler" {
  name       = "cluster-autoscaler"
  repository = "https://kubernetes.github.io/autoscaler"
  chart      = "cluster-autoscaler"

  namespace  = "kube-system"

  set {
    name  = "autoDiscovery.clusterName"
    value = var.cluster_name
  }
}
```

---

# 2. `blueprints/` — Platform Standards

This layer defines **what every cluster should look like**.

Example:

```
blueprints/base
```

This defines:

• baseline add-ons  
• default node groups  
• common networking  
• standard security  

Example:

```
blueprints/base/addons.tf
```

```hcl
module "metrics_server" {
  source = "../../modules/addons/metrics-server"
}

module "cluster_autoscaler" {
  source       = "../../modules/addons/cluster-autoscaler"
  cluster_name = module.eks.cluster_name
}
```

Think of this directory as:

**Platform engineering standards.**

---

# 3. `environments/` — Actual Clusters

Now we define **real clusters**.

Example:

```
environments/
   dev/
   staging/
   prod/
```

Example dev cluster:

```
environments/dev/cluster-dev.tf
```

```hcl
module "dev_cluster" {
  source = "../../blueprints/base"

  cluster_name    = "dev-eks"
  cluster_version = "1.29"

  node_groups = {
    dev_nodes = {
      instance_types = ["t3.large"]
      min_size       = 2
      max_size       = 4
    }
  }
}
```

Production cluster:

```
environments/prod/cluster-prod.tf
```

```hcl
module "prod_cluster" {
  source = "../../blueprints/production"

  cluster_name = "prod-eks"

  node_groups = {
    prod_nodes = {
      instance_types = ["m6i.large"]
      min_size       = 4
      max_size       = 20
    }
  }
}
```

This lets you:

• keep **one blueprint**  
• create **many clusters**

---

# 4. `gitops/` — Cluster Applications

The blueprint installs **platform add-ons**.

Applications go through **GitOps**.

Typical stack:

```
ArgoCD
Flux
```

Example structure:

```
gitops/
   argocd/
   workloads/
```

Example:

```
gitops/workloads/monitoring/
```

Contains:

```
prometheus
grafana
loki
```

---

# 5. `scripts/` — Bootstrap Automation

Bootstrap scripts help automate:

```
cluster creation
argocd installation
gitops bootstrap
```

Example:

```
scripts/bootstrap.sh
```

```bash
terraform init
terraform apply

kubectl apply -f gitops/argocd/bootstrap.yaml
```

---

# 6. Lifecycle Flow

Here’s how the system operates in practice.

### Step 1 — DevOps updates blueprint

Example:

```
add external-dns
upgrade autoscaler
add security policies
```

---

### Step 2 — Terraform apply

```
cd environments/prod
terraform apply
```

---

### Step 3 — Cluster gets bootstrapped

Cluster is created with:

• EKS control plane  
• node groups  
• add-ons  
• security roles  

---

### Step 4 — GitOps installs workloads

ArgoCD installs:

• monitoring  
• logging  
• ingress  
• apps  

---

# 7. What This Gives Your Platform Team

Benefits:

### Standardization

Every cluster has:

```
same add-ons
same security
same monitoring
```

---

### Multi-account support

You can deploy clusters to:

```
dev account
staging account
prod account
```

---

### Repeatability

New region?

Just run:

```
terraform apply
```

---

# 8. What a Fully Bootstrapped Cluster Looks Like

After blueprint deployment you have:

```
EKS Control Plane
Worker Nodes
CoreDNS
kube-proxy

+ Platform Addons
  - Cluster Autoscaler
  - Metrics Server
  - External DNS
  - AWS Load Balancer Controller
  - Monitoring stack
```

---