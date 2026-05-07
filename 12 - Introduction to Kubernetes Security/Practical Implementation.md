# Kubernetes Security Starter Kit (Practical Implementation)

This section translates Kubernetes security best practices into **real configurations, policies, and workflows** that a DevOps team can apply.

---

# 1. Image Scanning in CI/CD

Image scanning does not happen inside Kubernetes itself. It should happen **before deployment**, inside the CI/CD pipeline.

## Example Pipeline (GitLab CI)

```yaml
stages:
  - build
  - scan
  - push
  - deploy

variables:
  IMAGE: registry.example.com/myapp:$CI_COMMIT_SHA

build:
  stage: build
  script:
    - docker build -t $IMAGE .

scan:
  stage: scan
  image: aquasec/trivy
  script:
    - trivy image --exit-code 1 --severity CRITICAL,HIGH $IMAGE

push:
  stage: push
  script:
    - docker push $IMAGE

deploy:
  stage: deploy
  script:
    - kubectl apply -f k8s/deployment.yaml
```

### Explanation

The important line:

```
trivy image --exit-code 1
```

If **critical vulnerabilities exist**, the pipeline fails and deployment stops.

### Common Image Scanners

Used in production platforms:

- Trivy
- Clair
- Anchore
- Snyk
- Aqua

For Kubernetes-native runtime scanning:

- Falco
- Kubescape

---

# 2. Running Containers as Non‑Root

Containers should never run as root unless absolutely necessary.

## Secure Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      containers:
      - name: app
        image: myrepo/secure-app:1.0
        securityContext:
          runAsUser: 1000
          runAsGroup: 1000
          runAsNonRoot: true
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
```

### Important Security Fields

| Field                    | Purpose                       |
| ------------------------ | ----------------------------- |
| runAsNonRoot             | Prevents root execution       |
| runAsUser                | Explicit UID                  |
| allowPrivilegeEscalation | Prevents sudo-like escalation |
| readOnlyRootFilesystem   | Prevents filesystem tampering |

---

## Secure Dockerfile Example

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser

CMD ["node", "server.js"]
```

---

# 3. RBAC (Role Based Access Control)

RBAC is the **core access control mechanism** in Kubernetes.

---

# Example: Read-only Access to a Namespace

## Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: dev-readonly
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
```

---

## RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-readonly-binding
  namespace: dev
subjects:
- kind: User
  name: developer1
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: dev-readonly
  apiGroup: rbac.authorization.k8s.io
```

---

## Example: Service Account for an Application

Applications should never use cluster-admin privileges.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: production
```

Bind minimal permissions:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: app-service-account
roleRef:
  kind: Role
  name: dev-readonly
  apiGroup: rbac.authorization.k8s.io
```

---

# 4. Network Policies

Without network policies:

**Every pod can talk to every other pod.**

This is extremely dangerous in multi-service environments.

---

# Example: Default Deny Policy

First rule in secure clusters:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

This blocks **all traffic**.

---

# Allow Frontend → Backend Only

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

Result:

Only pods with label **frontend** can reach **backend**.

---

# 5. Encrypt Cluster Communication

Internal cluster traffic should be encrypted.

Most organizations implement this with **Service Mesh**.

---

# Example: Istio mTLS Policy

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

This forces **mutual TLS between services**.

Benefits:

- encryption
- service identity
- protection against traffic sniffing

---

# 6. Securing Kubernetes Secrets

Kubernetes secrets are **base64 encoded**, not encrypted.

Example secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

Anyone with access can decode:

```
echo cGFzc3dvcmQ= | base64 -d
```

Result:

```
password
```

---

# Encrypt Secrets in etcd

API server must use **EncryptionConfiguration**.

Example config:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: c2VjcmV0a2V5MTIzNDU2
  - identity: {}
```

This encrypts secrets before they are stored in etcd.

---

# 7. Using HashiCorp Vault for Secrets

Production systems often store secrets **outside Kubernetes**.

Architecture:

```
Application
      |
Vault Agent
      |
HashiCorp Vault
```

Workflow:

1. Vault stores secrets securely.
2. Pod authenticates using Kubernetes service account.
3. Vault injects secrets at runtime.

Example annotation-based injection:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "app-role"
    vault.hashicorp.com/agent-inject-secret-db: "database/creds/app"
spec:
  serviceAccountName: vault-auth
  containers:
  - name: app
    image: myapp:1.0
```

---

# 8. Protecting the system:masters Group

The group:

```
system:masters
```

is **superuser in Kubernetes**.

It bypasses almost everything.

Check cluster admin bindings:

```
kubectl get clusterrolebindings
```

Look for:

```
cluster-admin
system:masters
```

Best practice:

- restrict membership
- use RBAC roles instead
- audit access regularly

---

# 9. DevOps Cluster Hardening Checklist

A DevOps team should validate these controls regularly.

### Workload Security

- Containers run as non-root
- readOnlyRootFilesystem enabled
- privilege escalation disabled

### Image Security

- image scanning in CI/CD
- trusted registries only
- signed images (optional advanced)

### Network Security

- default deny network policy
- service-to-service allow lists

### Access Control

- RBAC least privilege
- no unnecessary cluster-admin
- service accounts scoped properly

### Secrets Security

- encryption at rest enabled
- external secret manager
- secrets rotation

### Runtime Security

- Falco or runtime detection
- audit logging enabled

---

# What a Real DevOps Security Stack Often Looks Like

In many production clusters:

```
CI/CD
 ├─ Trivy (image scanning)
 ├─ Cosign (image signing)
 └─ OPA Gatekeeper (policy enforcement)

Kubernetes Cluster
 ├─ RBAC
 ├─ NetworkPolicies
 ├─ Pod Security Standards
 ├─ Secrets encryption
 └─ Audit logs

Runtime Security
 ├─ Falco
 └─ Kubescape

Secrets
 └─ Hashicorp Vault
```

---