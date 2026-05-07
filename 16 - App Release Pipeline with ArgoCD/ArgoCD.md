# Argo CD: DevSecOps Document

## 1. What is Argo CD?

**Argo CD** is a declarative **GitOps continuous delivery tool for Kubernetes**. It keeps Kubernetes applications in sync with configuration stored in Git. In GitOps, Git is treated as the **single source of truth** for application manifests, Helm charts, Kustomize files, or other Kubernetes deployment definitions. ([Argo Project](https://argoproj.github.io/cd/?utm_source=chatgpt.com "Argo CD | Argo - GitHub Pages"))

Instead of manually applying YAML files with `kubectl apply`, teams define the desired state in Git, and Argo CD compares that desired state with the actual live state in Kubernetes.

---

## 2. Use Cases

### Common use cases

1. **Kubernetes application deployment**
    
    - Deploy microservices to Kubernetes from Git repositories.
        
2. **GitOps-based CI/CD**
    
    - CI builds and pushes container images.
        
    - Git is updated with the new image tag.
        
    - Argo CD deploys the change to Kubernetes.
        
3. **Multi-environment deployments**
    
    - Manage `dev`, `staging`, and `production` using separate folders, branches, or repositories.
        
4. **Configuration drift detection**
    
    - Detect when the live Kubernetes cluster differs from Git.
        
5. **Rollback**
    
    - Revert a Git commit to restore a previous application version.
        
6. **DevSecOps governance**
    
    - Enforce code review, audit trails, approvals, and controlled deployment through Git history.
        

---

## 3. How Argo CD Works

Argo CD follows the **pull-based GitOps model**.

### Basic workflow

```text
Developer → Git Commit → Git Repository → Argo CD → Kubernetes Cluster
```

### Step-by-step explanation

1. A developer updates Kubernetes manifests in Git.
    
2. Argo CD watches the Git repository.
    
3. Argo CD compares Git state with the Kubernetes cluster state.
    
4. If they are different, the application becomes **OutOfSync**.
    
5. Argo CD can sync manually or automatically.
    
6. After sync, Kubernetes matches the desired state from Git.
    

A deployed application is considered **OutOfSync** when the live cluster state differs from the target state stored in Git. Argo CD can show the difference and sync the cluster back to the desired state. ([Argo CD](https://argo-cd.readthedocs.io/?utm_source=chatgpt.com "Argo CD - Declarative GitOps CD for Kubernetes"))

### Main Argo CD components

|Component|Purpose|
|---|---|
|API Server|Provides REST/gRPC API for UI, CLI, and integrations|
|Repository Server|Reads manifests from Git, Helm, or Kustomize|
|Application Controller|Compares desired state with live cluster state|
|Redis|Caches application state|
|Web UI / CLI|Used to manage and inspect applications|

The Argo CD API server supports the Web UI, CLI, CI/CD systems, application operations, rollback, and credential management. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/?utm_source=chatgpt.com "Architectural Overview - Argo CD - Declarative GitOps CD for Kubernetes"))

---

## 4. Benefits

### Technical benefits

1. **Git as source of truth**
    
    - All changes are version controlled.
        
2. **Automated deployments**
    
    - Reduces manual `kubectl` operations.
        
3. **Auditability**
    
    - Git history shows who changed what and when.
        
4. **Rollback support**
    
    - Reverting Git commits can restore previous states.
        
5. **Drift detection**
    
    - Argo CD detects manual cluster changes.
        
6. **Self-healing**
    
    - With automated sync and self-heal enabled, Argo CD can correct drift automatically. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/?utm_source=chatgpt.com "Automated Sync Policy - Argo CD - Declarative GitOps CD for Kubernetes"))
        
7. **Security-friendly workflow**
    
    - Production changes can require pull requests, reviews, branch protection, signed commits, and policy checks.
        

---

## 5. Example Argo CD Application

Example `Application` manifest:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/example-org/k8s-manifests.git
    targetRevision: main
    path: apps/nginx

  destination:
    server: https://kubernetes.default.svc
    namespace: demo

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### What this does

- Reads manifests from `apps/nginx` in the Git repo.
    
- Deploys them into the `demo` namespace.
    
- Automatically syncs changes.
    
- Removes resources deleted from Git using `prune: true`.
    
- Restores changed resources using `selfHeal: true`.
    

By default, automated sync does not delete resources unless pruning is explicitly enabled, which is a safety mechanism. ([GitHub](https://github.com/argoproj/argo-cd/blob/master/docs/user-guide/auto_sync.md?utm_source=chatgpt.com "argo-cd/docs/user-guide/auto_sync.md at master - GitHub"))

---

## 6. Example Git Repository Structure

```text
k8s-manifests/
├── apps/
│   └── nginx/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── ingress.yaml
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
```

---

## 7. DevSecOps View

From a DevSecOps perspective, Argo CD is useful because it supports controlled, auditable, and repeatable deployments.

### Security practices with Argo CD

|Practice|Benefit|
|---|---|
|Pull request reviews|Prevent unauthorized production changes|
|Branch protection|Protect deployment branches|
|RBAC|Limit who can sync, delete, or modify apps|
|Secrets management|Use tools like Sealed Secrets, External Secrets, or Vault|
|Policy checks|Validate manifests before deployment|
|Audit logs|Track deployment actions|

---

## 8. Simple Real-World Example

### Scenario

A team wants to deploy a FastAPI application to Kubernetes.

### Flow

```text
1. Developer pushes code
2. CI builds Docker image
3. CI pushes image to registry
4. CI updates Kubernetes manifest image tag in Git
5. Argo CD detects Git change
6. Argo CD syncs Kubernetes
7. New FastAPI version runs in the cluster
```

Example image update:

```yaml
containers:
  - name: fastapi-app
    image: registry.example.com/fastapi-app:v1.2.0
```

When changed to:

```yaml
containers:
  - name: fastapi-app
    image: registry.example.com/fastapi-app:v1.3.0
```

Argo CD detects the Git change and deploys version `v1.3.0`.

---

## 9. Summary

Argo CD is a Kubernetes GitOps CD tool that continuously compares Git configuration with the live Kubernetes cluster. It helps teams deploy applications safely, detect drift, automate sync, roll back changes, and improve DevSecOps governance.

In simple terms:

```text
Git defines what should run.
Kubernetes shows what is running.
Argo CD keeps both in sync.
```