

# Kubernetes Access Management Cheat Sheet (DevOps)

## 1. Access Flow Mental Model

Every request to Kubernetes follows this pipeline:

```
kubectl / API client
        │
        ▼
Authentication → Who are you?
        │
        ▼
Authorization (RBAC) → Are you allowed?
        │
        ▼
Admission Controllers → Additional policies
        │
        ▼
API executes request
```

If something fails, it’s almost always **RBAC authorization**.

---

# 2. Quickly Check Permissions

### Check what you can do

```bash
kubectl auth can-i create pods
```

Example:

```bash
kubectl auth can-i delete deployment -n backend
```

---

### Check permissions as another user

Very useful for debugging RBAC.

```bash
kubectl auth can-i list pods --as pejman -n backend
```

For service accounts:

```bash
kubectl auth can-i get pods \
--as system:serviceaccount:backend:backend-sa \
-n backend
```

---

# 3. List RBAC Resources

### List roles

```bash
kubectl get roles -A
```

### List cluster roles

```bash
kubectl get clusterroles
```

---

### List bindings

```bash
kubectl get rolebindings -A
kubectl get clusterrolebindings
```

---

### Inspect a role

```bash
kubectl describe role backend-developer -n backend
```

---

# 4. RBAC Core Objects

## Role (namespace scoped)

Permissions **inside a namespace**.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: backend
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get","list","watch"]
```

---

## ClusterRole (cluster-wide)

Permissions for:

- cluster resources (nodes)
- reusable roles

```yaml
kind: ClusterRole
metadata:
  name: read-all-pods
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get","list","watch"]
```

---

## RoleBinding

Attach **Role → user/group/serviceaccount**

```yaml
kind: RoleBinding
metadata:
  name: backend-dev-binding
  namespace: backend
subjects:
- kind: User
  name: pejman
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## ClusterRoleBinding

Attach **ClusterRole → identity**

```yaml
kind: ClusterRoleBinding
metadata:
  name: devops-readonly
subjects:
- kind: Group
  name: devops-team
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```

---

# 5. Built‑in Kubernetes Roles

Kubernetes already provides useful default roles.

### View (read only)

```bash
clusterrole/view
```

Permissions:

- get
- list
- watch

---

### Edit

```bash
clusterrole/edit
```

Can modify most resources except RBAC.

---

### Admin

```bash
clusterrole/admin
```

Namespace admin.

---

### Cluster Admin

```bash
clusterrole/cluster-admin
```

Full cluster control.

Dangerous. Avoid giving this casually.

---

# 6. Service Accounts (For Pods)

Pods use **ServiceAccounts** to authenticate to the API.

---

## Create ServiceAccount

```bash
kubectl create serviceaccount backend-sa -n backend
```

---

## Use it in Deployment

```yaml
spec:
  serviceAccountName: backend-sa
```

---

## Check service accounts

```bash
kubectl get sa -n backend
```

---

# 7. RBAC for Service Accounts

Grant permissions to pods.

### Role

```yaml
kind: Role
metadata:
  name: configmap-reader
  namespace: backend
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get","list"]
```

---

### RoleBinding

```yaml
kind: RoleBinding
metadata:
  name: backend-sa-binding
  namespace: backend
subjects:
- kind: ServiceAccount
  name: backend-sa
  namespace: backend
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
```

---

# 8. Common DevOps Tasks

## Give developer access to a namespace

```bash
kubectl create rolebinding dev-access \
--clusterrole=edit \
--user=pejman \
--namespace=backend
```

---

## Give read-only cluster access

```bash
kubectl create clusterrolebinding read-only \
--clusterrole=view \
--user=pejman
```

---

## Give CI/CD deployment access

Typical permissions:

- deployments
- pods
- services
- configmaps
- secrets

Attach role to **CI ServiceAccount**.

---

# 9. Debugging RBAC Problems

Typical error:

```
Error from server (Forbidden):
pods is forbidden:
User "pejman" cannot list resource "pods"
```

Debug steps:

### 1 Check permission

```bash
kubectl auth can-i list pods -n backend
```

---

### 2 Check bindings

```bash
kubectl get rolebindings -n backend
```

---

### 3 Inspect binding

```bash
kubectl describe rolebinding backend-dev-binding -n backend
```

---

### 4 Inspect role rules

```bash
kubectl describe role backend-developer -n backend
```

---

# 10. Best Practices (DevSecOps)

### Always apply Least Privilege

Bad:

```
resources: ["*"]
verbs: ["*"]
```

Good:

```
resources: ["pods"]
verbs: ["get","list"]
```

---

### Never use default ServiceAccount for apps

Create dedicated SA per app.

---

### Separate roles

Typical production structure:

```
cluster-admin  → SRE only
admin          → namespace owners
edit           → developers
view           → monitoring/readonly
```

---

### Manage RBAC in Git

Treat RBAC YAML like infrastructure:

```
Git
  ├── rbac
  │   ├── roles.yaml
  │   ├── bindings.yaml
```

Apply via:

```
kubectl apply -f rbac/
```

---

# 11. Quick RBAC Command Reference

### Create role

```bash
kubectl create role pod-reader \
--verb=get,list,watch \
--resource=pods \
-n backend
```

---

### Bind role to user

```bash
kubectl create rolebinding read-pods \
--role=pod-reader \
--user=pejman \
-n backend
```

---

### Bind cluster role

```bash
kubectl create clusterrolebinding dev-view \
--clusterrole=view \
--user=pejman
```

---

# 12. DevOps Quick Memory Trick

Remember RBAC like this:

```
Role        → permissions
ClusterRole → cluster permissions
RoleBinding → attach role in namespace
ClusterRoleBinding → attach role cluster-wide
```
