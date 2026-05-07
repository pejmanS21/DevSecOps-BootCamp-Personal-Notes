# **Hands-On Project: Kustomize + ArgoCD DevSecOps Pipeline**

## **Project Goal**

Deploy a Kubernetes application using:

- Kustomize for environment-based configuration
- ArgoCD for GitOps deployment
- DevSecOps checks before deployment

---

## **1. Project Structure**

```bash
kustomize-devsecops-demo/
├── k8s/
│   ├── base/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   │
│   └── overlays/
│       ├── dev/
│       │   ├── patch.yaml
│       │   └── kustomization.yaml
│       │
│       └── prod/
│           ├── patch.yaml
│           └── kustomization.yaml
│
├── argocd/
│   └── application.yaml
│
└── README.md
```

---

## **2. Base Kubernetes Manifests**

### **`k8s/base/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-app
  template:
    metadata:
      labels:
        app: nginx-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          securityContext:
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            readOnlyRootFilesystem: true
```

### **`k8s/base/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx-app
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

### **`k8s/base/kustomization.yaml`**

```yaml
resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  managed-by: kustomize
```

---

## **3. Dev Overlay**

### **`k8s/overlays/dev/kustomization.yaml`**

```yaml
resources:
  - ../../base

namePrefix: dev-

patches:
  - path: patch.yaml
```

### **`k8s/overlays/dev/patch.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
```

---

## **4. Production Overlay**

### **`k8s/overlays/prod/kustomization.yaml`**

```yaml
resources:
  - ../../base

namePrefix: prod-

patches:
  - path: patch.yaml
```

### **`k8s/overlays/prod/patch.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

---

## **5. Test Kustomize Locally**

Run:

```bash
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/prod
```

Apply dev:

```bash
kubectl apply -k k8s/overlays/dev
```

Apply prod:

```bash
kubectl apply -k k8s/overlays/prod
```

Check resources:

```bash
kubectl get deployments
kubectl get services
```

---

## **6. ArgoCD Application**

### **`argocd/application.yaml`**

Replace `<YOUR_GIT_REPO_URL>` with your repository URL.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-kustomize-prod
  namespace: argocd
spec:
  project: default

  source:
    repoURL: <YOUR_GIT_REPO_URL>
    targetRevision: main
    path: k8s/overlays/prod

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply it:

```bash
kubectl apply -f argocd/application.yaml
```

---

## **7. DevSecOps Checks**

Before deployment, run:

```bash
kubectl kustomize k8s/overlays/prod > rendered.yaml
```

Validate YAML:

```bash
kubectl apply --dry-run=client -f rendered.yaml
```

Scan with Checkov:

```bash
checkov -f rendered.yaml
```

Scan with Trivy:

```bash
trivy config rendered.yaml
```

Optional policy check with Conftest:

```bash
conftest test rendered.yaml
```

---

## **8. Example GitHub Actions Pipeline**

Create:

```bash
.github/workflows/kustomize-security.yml
```

```yaml
name: Kustomize DevSecOps Pipeline

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  validate-kustomize:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up kubectl
        uses: azure/setup-kubectl@v4

      - name: Build production manifests
        run: |
          kubectl kustomize k8s/overlays/prod > rendered.yaml

      - name: Validate Kubernetes manifests
        run: |
          kubectl apply --dry-run=client -f rendered.yaml

      - name: Run Trivy config scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: config
          scan-ref: rendered.yaml

      - name: Run Checkov scan
        uses: bridgecrewio/checkov-action@master
        with:
          file: rendered.yaml
```

---

## **9. What This Project Demonstrates**

This project shows a basic DevSecOps Kubernetes deployment workflow:

- Kustomize manages reusable Kubernetes manifests.
- Dev and production environments use different overlays.
- Security settings are defined in the base deployment.
- Production has replicas and resource limits.
- ArgoCD continuously syncs the desired state from Git.
- CI/CD validates and scans manifests before deployment.

---

## **10. Recommended Next Improvements**

Add these next:

- Namespace per environment
- Ingress configuration
- Sealed Secrets or External Secrets Operator
- Kyverno policy enforcement
- Image scanning before deployment
- ArgoCD AppProject restrictions
- Separate Git branches for dev and prod
- Promotion workflow from dev to prod