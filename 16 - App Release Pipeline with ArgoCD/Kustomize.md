**Kustomize.io**

---

# **1. Introduction**

Kustomize is a Kubernetes-native configuration management tool that allows customization of YAML manifests without modifying the original files. It is integrated into `kubectl` and widely used in GitOps and DevSecOps workflows.

Unlike templating tools (e.g., Helm), Kustomize operates declaratively by layering and patching configurations.

---

# **2. Why Kustomize in DevSecOps**

From a DevSecOps perspective, Kustomize supports:

- **Environment separation** (dev, staging, production)
- **Immutable base configurations**
- **Reduced configuration drift**
- **Security policy consistency**
- **Auditability through Git**

It enables secure, repeatable deployments while keeping configurations clean and maintainable.

---

# **3. Core Concepts**

## **3.1 Base and Overlays**

- **Base**: Common configuration shared across environments
- **Overlay**: Environment-specific modifications

Example structure:

```
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
│
├── overlays/
│   ├── dev/
│   │   └── kustomization.yaml
│   └── prod/
│       └── kustomization.yaml
```

---

## **3.2 kustomization.yaml**

This is the main configuration file.

Example:

```yaml
resources:
  - deployment.yaml
  - service.yaml

namePrefix: dev-

commonLabels:
  app: my-app
```

---

## **3.3 Resources**

Defines which Kubernetes manifests are included.

```yaml
resources:
  - deployment.yaml
  - service.yaml
```

---

## **3.4 Patches**

Used to modify base configurations.

### **Strategic Merge Patch**

```yaml
patches:
  - path: patch.yaml
```

Example patch:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
```

---

## **3.5 Name Prefix/Suffix**

```yaml
namePrefix: dev-
nameSuffix: -v1
```

---

## **3.6 ConfigMap and Secret Generators**

```yaml
configMapGenerator:
  - name: app-config
    literals:
      - ENV=dev
```

```yaml
secretGenerator:
  - name: db-secret
    literals:
      - password=secure123
```

---

# **4. Workflow**

## **Step 1: Create Base**

```bash
kubectl create deployment my-app --image=nginx --dry-run=client -o yaml > deployment.yaml
```

Create `kustomization.yaml`:

```yaml
resources:
  - deployment.yaml
```

---

## **Step 2: Create Overlay**

Example: `overlays/dev/kustomization.yaml`

```yaml
resources:
  - ../../base

namePrefix: dev-

patches:
  - path: patch.yaml
```

---

## **Step 3: Build and Apply**

```bash
kubectl kustomize overlays/dev
kubectl apply -k overlays/dev
```

---

# **5. DevSecOps Use Cases**

## **5.1 Environment Isolation**

Each environment has its own overlay:

- dev → debug configs
- prod → hardened configs

---

## **5.2 Security Hardening**

Apply security patches without touching base:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
```

---

## **5.3 Secrets Management**

Avoid hardcoding secrets in YAML:

- Use `secretGenerator`
- Integrate with tools like:
    - Sealed Secrets
    - External Secrets Operator

---

## **5.4 Policy Enforcement**

Kustomize works well with:

- OPA (Open Policy Agent)
- Kyverno

---

## **5.5 GitOps Integration**

Used with:

- ArgoCD
- Flux

Workflow:

1. Developer commits overlay changes
2. GitOps tool detects changes
3. Cluster reconciles state automatically

---

# **6. Advantages**

- Native Kubernetes support
- No templating language
- Easy to audit and version
- Encourages immutable infrastructure

---

# **7. Limitations**

- Less flexible than Helm for complex logic
- YAML patching can become complex
- No built-in secret encryption

---

# **8. Best Practices (DevSecOps Focus)**

- Keep **base minimal and reusable**
- Store overlays per environment
- Avoid hardcoding secrets
- Use **RBAC and securityContext patches**
- Integrate with **CI/CD pipelines**
- Validate configs using:
    - `kubeval`
    - `conftest`
- Use Git for **version control and auditing**

---

# **9. Example CI/CD Integration**

Pipeline steps:

1. Lint YAML
2. Validate manifests
3. Build with Kustomize:
4. Security scan
5. Deploy using:

```bash
kubectl apply -k overlays/prod
```

---

# **10. Summary**

Kustomize is a powerful tool for managing Kubernetes configurations in a structured and secure way. For a DevSecOps engineer, it enables:

- Clean separation of environments
- Secure configuration practices
- Seamless GitOps workflows
- Maintainable infrastructure as code

It is especially effective when combined with policy enforcement, CI/CD pipelines, and secret management solutions.
