# External Secrets Operator: Connecting Kubernetes to AWS Secrets Manager and HashiCorp Vault

## 1. Purpose

This document explains how to use External Secrets Operator (ESO) to synchronize secrets from external secret backends into Kubernetes `Secret` objects.

It covers two integrations:

1. AWS Secrets Manager
2. HashiCorp Vault

The goal is to avoid storing sensitive values directly in Kubernetes manifests, Helm values, Git repositories, or CI/CD variables. ESO lets Kubernetes workloads consume normal Kubernetes Secrets while the source of truth remains in a managed secret backend.

---

## 2. What External Secrets Operator Does

External Secrets Operator is a Kubernetes controller that reads secrets from an external provider and writes them into Kubernetes as native `Secret` resources.

Typical flow:

1. A secret is stored in AWS Secrets Manager or HashiCorp Vault.
2. A Kubernetes `SecretStore` or `ClusterSecretStore` defines how ESO connects to that backend.
3. An `ExternalSecret` defines which remote secret should be fetched and how it should be mapped.
4. ESO creates or updates a Kubernetes `Secret`.
5. Applications consume the generated Kubernetes Secret using environment variables, mounted files, or other standard Kubernetes mechanisms.

---

## 3. Core ESO Resources

### 3.1 SecretStore

A `SecretStore` is namespace-scoped. It can only be referenced by `ExternalSecret` resources in the same namespace.

Use `SecretStore` when each namespace or team should manage its own provider configuration.

### 3.2 ClusterSecretStore

A `ClusterSecretStore` is cluster-scoped. It can be referenced by `ExternalSecret` resources across namespaces.

Use `ClusterSecretStore` when platform teams want to provide a shared, centrally managed provider configuration.

### 3.3 ExternalSecret

An `ExternalSecret` tells ESO:

- Which provider configuration to use
- Which remote secret to read
- Which Kubernetes Secret to create
- How often to refresh the Kubernetes Secret
- How to map remote secret fields into Kubernetes Secret keys

---

## 4. Prerequisites

### 4.1 Kubernetes

You need:

- A Kubernetes cluster
- `kubectl` access
- Permission to install CRDs and controllers
- A namespace for ESO, usually `external-secrets`
- One or more application namespaces

### 4.2 Helm

ESO is commonly installed with Helm.

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
```

### 4.3 Install ESO

```bash
helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --set installCRDs=true
```

Verify the installation:

```bash
kubectl get pods -n external-secrets
kubectl get crds | grep external-secrets
```

Expected result:

- ESO controller pod is running
- ESO CRDs are installed
- Resources such as `externalsecrets`, `secretstores`, and `clustersecretstores` are available

---

# Part 1: AWS Secrets Manager Integration

## 5. AWS Secrets Manager Architecture

For AWS Secrets Manager, ESO connects to AWS using IAM credentials and reads secrets from a specific AWS region.

Recommended production authentication method on EKS:

- IAM Roles for Service Accounts, also called IRSA

Alternative methods:

- Static AWS access key and secret key stored in a Kubernetes Secret
- Pod identity mechanisms supported by the cloud/platform

For production, prefer workload identity or IRSA over long-lived static credentials.

---

## 6. AWS IAM Permissions

ESO needs permission to read only the secrets it should manage.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": [
        "arn:aws:secretsmanager:eu-central-1:123456789012:secret:prod/app/*"
      ]
    }
  ]
}
```

Adjust:

- AWS region
- Account ID
- Secret path/prefix
- Environment naming convention

Avoid wildcard access to all secrets unless there is a deliberate platform-level reason.

---

## 7. Example AWS Secret

Example AWS Secrets Manager secret name:

```text
prod/app/database
```

Example value:

```json
{
  "username": "app_user",
  "password": "super-secret-password",
  "host": "postgres.example.internal",
  "port": "5432"
}
```

---

## 8. AWS Authentication Option A: IRSA on EKS

### 8.1 Create IAM Role

Create an IAM role trusted by the EKS OIDC provider and attach the read-only Secrets Manager policy.

The trust policy should allow the ESO service account to assume the role.

Example trust condition:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE:sub": "system:serviceaccount:external-secrets:external-secrets"
    }
  }
}
```

### 8.2 Annotate ESO Service Account

If installing ESO with Helm, configure the service account annotation:

```bash
helm upgrade --install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --set installCRDs=true \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"="arn:aws:iam::123456789012:role/eso-secretsmanager-role"
```

Verify:

```bash
kubectl get serviceaccount external-secrets -n external-secrets -o yaml
```

---

## 9. AWS ClusterSecretStore with IRSA

Create a cluster-wide AWS provider configuration:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: aws-secretsmanager
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-central-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

Apply it:

```bash
kubectl apply -f aws-clustersecretstore.yaml
```

Check status:

```bash
kubectl get clustersecretstore aws-secretsmanager
kubectl describe clustersecretstore aws-secretsmanager
```

---

## 10. AWS ExternalSecret Example

Create an application namespace:

```bash
kubectl create namespace app
```

Create an `ExternalSecret`:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app-database-secret
  namespace: app
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: ClusterSecretStore
  target:
    name: app-database-secret
    creationPolicy: Owner
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: prod/app/database
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/app/database
        property: password
    - secretKey: DB_HOST
      remoteRef:
        key: prod/app/database
        property: host
    - secretKey: DB_PORT
      remoteRef:
        key: prod/app/database
        property: port
```

Apply it:

```bash
kubectl apply -f aws-externalsecret.yaml
```

Verify:

```bash
kubectl get externalsecret -n app
kubectl describe externalsecret app-database-secret -n app
kubectl get secret app-database-secret -n app
```

Decode a value for testing only:

```bash
kubectl get secret app-database-secret -n app \
  -o jsonpath='{.data.DB_USERNAME}' | base64 -d
```

---

## 11. AWS Static Credentials Option

Use this only when workload identity is unavailable.

Create a Kubernetes Secret containing AWS credentials:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: aws-credentials
  namespace: external-secrets
type: Opaque
stringData:
  access-key: AKIAEXAMPLE
  secret-access-key: example-secret-key
```

Create a `ClusterSecretStore`:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: aws-secretsmanager-static
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-central-1
      auth:
        secretRef:
          accessKeyIDSecretRef:
            name: aws-credentials
            namespace: external-secrets
            key: access-key
          secretAccessKeySecretRef:
            name: aws-credentials
            namespace: external-secrets
            key: secret-access-key
```

Security note: rotate static credentials regularly and restrict IAM permissions tightly.

---

# Part 2: HashiCorp Vault Integration

## 12. Vault Integration Architecture

ESO can read secrets from HashiCorp Vault and create Kubernetes Secrets from those values.

Common Vault setup:

- Vault is reachable from the Kubernetes cluster
- Vault KV secrets engine is enabled
- Kubernetes authentication is enabled in Vault
- ESO authenticates to Vault using a Kubernetes service account token
- Vault policy grants read access to specific secret paths

The recommended production authentication method is Vault Kubernetes auth, not a static root token.

---

## 13. Example Vault Secret

Assume Vault KV v2 is enabled at path:

```text
secret
```

Create a secret:

```bash
vault kv put secret/prod/app/database \
  username="app_user" \
  password="super-secret-password" \
  host="postgres.example.internal" \
  port="5432"
```

With KV v2:

- Mount path: `secret`
- Secret path in ESO: `prod/app/database`
- Version: `v2`

---

## 14. Vault Policy

Create a read-only policy for the application secrets.

Example policy for KV v2:

```hcl
path "secret/data/prod/app/*" {
  capabilities = ["read"]
}

path "secret/metadata/prod/app/*" {
  capabilities = ["read", "list"]
}
```

Apply it:

```bash
vault policy write eso-prod-app eso-prod-app.hcl
```

---

## 15. Enable Vault Kubernetes Auth

Enable Kubernetes auth in Vault:

```bash
vault auth enable kubernetes
```

Configure Kubernetes auth:

```bash
vault write auth/kubernetes/config \
  kubernetes_host="https://KUBERNETES_API_SERVER" \
  kubernetes_ca_cert=@ca.crt \
  token_reviewer_jwt="TOKEN_REVIEWER_JWT"
```

Exact configuration depends on how Vault is deployed:

- Vault outside the cluster
- Vault inside the cluster
- Managed Vault
- HCP Vault
- Kubernetes version and service account token behavior

---

## 16. Vault Role for ESO

Create a Vault role bound to the ESO service account:

```bash
vault write auth/kubernetes/role/eso-prod-app \
  bound_service_account_names=external-secrets \
  bound_service_account_namespaces=external-secrets \
  policies=eso-prod-app \
  ttl=1h
```

This allows the ESO controller service account to authenticate to Vault and receive a Vault token with the `eso-prod-app` policy.

---

## 17. Vault ClusterSecretStore with Kubernetes Auth

Create a Vault-backed `ClusterSecretStore`:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: vault-kv
spec:
  provider:
    vault:
      server: "https://vault.example.com:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "eso-prod-app"
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

Apply it:

```bash
kubectl apply -f vault-clustersecretstore.yaml
```

Verify:

```bash
kubectl get clustersecretstore vault-kv
kubectl describe clustersecretstore vault-kv
```

---

## 18. Vault ExternalSecret Example

Create an `ExternalSecret` that maps Vault fields into a Kubernetes Secret:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app-database-secret-vault
  namespace: app
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-kv
    kind: ClusterSecretStore
  target:
    name: app-database-secret-vault
    creationPolicy: Owner
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: prod/app/database
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/app/database
        property: password
    - secretKey: DB_HOST
      remoteRef:
        key: prod/app/database
        property: host
    - secretKey: DB_PORT
      remoteRef:
        key: prod/app/database
        property: port
```

Apply it:

```bash
kubectl apply -f vault-externalsecret.yaml
```

Verify:

```bash
kubectl get externalsecret -n app
kubectl describe externalsecret app-database-secret-vault -n app
kubectl get secret app-database-secret-vault -n app
```

---

## 19. Using the Generated Secret in a Deployment

Example deployment consuming the generated Kubernetes Secret:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
        - name: app
          image: example/app:latest
          env:
            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: app-database-secret
                  key: DB_USERNAME
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-database-secret
                  key: DB_PASSWORD
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: app-database-secret
                  key: DB_HOST
            - name: DB_PORT
              valueFrom:
                secretKeyRef:
                  name: app-database-secret
                  key: DB_PORT
```

For Vault, change the secret name to:

```yaml
name: app-database-secret-vault
```

---

## 20. Refresh and Rotation Behavior

`refreshInterval` controls how often ESO checks the remote backend and reconciles the Kubernetes Secret.

Example:

```yaml
refreshInterval: 1h
```

When the value changes in AWS Secrets Manager or Vault, ESO updates the Kubernetes Secret during reconciliation.

Important application behavior:

- Environment variables are not automatically refreshed inside running containers.
- Secret volume mounts can update on disk, but the application must reload the values.
- For env-var-based secrets, restart the pod or use a rollout/reloader mechanism.

---

## 21. SecretStore vs ClusterSecretStore Recommendation

Use `SecretStore` when:

- Teams manage their own namespace-specific backend access
- Provider credentials differ by namespace
- Strong namespace isolation is required

Use `ClusterSecretStore` when:

- Platform engineering manages backend access centrally
- Many namespaces use the same provider configuration
- You want a reusable provider configuration

Production recommendation:

- Use `ClusterSecretStore` for centrally managed cloud/provider access.
- Use namespace-level RBAC to control who can create `ExternalSecret` resources.
- Restrict backend IAM/Vault policies to approved secret paths.

---

## 22. Security Best Practices

### 22.1 Least Privilege

Grant ESO only the permissions it needs.

AWS:

- Restrict IAM policy resources by ARN and prefix.
- Avoid `Resource: "*"` for Secrets Manager.
- Prefer one role per environment or trust boundary.

Vault:

- Use policies limited to specific paths.
- Avoid root tokens.
- Prefer Kubernetes auth with short token TTLs.

### 22.2 Avoid Static Credentials

Prefer workload identity:

- AWS IRSA / EKS Pod Identity where available
- Vault Kubernetes auth

Use static credentials only when no identity-based mechanism is available.

### 22.3 Restrict Kubernetes Access

Users who can create or modify `ExternalSecret` resources may be able to cause secrets to be created in namespaces they control.

Protect:

- `ExternalSecret`
- `SecretStore`
- `ClusterSecretStore`
- Generated Kubernetes `Secret` objects

Use Kubernetes RBAC carefully.

### 22.4 Namespace Boundaries

Avoid giving all namespaces access to a broad `ClusterSecretStore` unless backend policies also restrict what can be read.

A secure pattern is:

- One `ClusterSecretStore` per environment or trust boundary
- Backend policy restricted by path
- Namespace-level RBAC controlling who can create `ExternalSecret`

### 22.5 Audit Access

Enable audit logs where available:

- AWS CloudTrail for Secrets Manager access
- Vault audit devices for secret reads and authentication events
- Kubernetes audit logs for ESO resource changes

---

## 23. Troubleshooting

### 23.1 ExternalSecret Not Ready

Check status:

```bash
kubectl describe externalsecret <name> -n <namespace>
```

Look for:

- Authentication failure
- Permission denied
- Secret not found
- Invalid property name
- Provider connection error

### 23.2 Check ESO Controller Logs

```bash
kubectl logs -n external-secrets deploy/external-secrets
```

If the deployment name differs, list deployments first:

```bash
kubectl get deploy -n external-secrets
```

### 23.3 AWS Common Issues

Common causes:

- Wrong AWS region
- IAM role not attached or not trusted correctly
- IRSA service account annotation missing
- Secret ARN not covered by IAM policy
- Remote secret key or JSON property is wrong

Useful checks:

```bash
kubectl describe clustersecretstore aws-secretsmanager
kubectl describe externalsecret app-database-secret -n app
kubectl get serviceaccount external-secrets -n external-secrets -o yaml
```

### 23.4 Vault Common Issues

Common causes:

- Wrong Vault server URL
- Wrong KV version
- Wrong mount path
- Vault policy path mismatch
- Kubernetes auth role bound to the wrong service account or namespace
- Vault CA certificate or TLS issue

Useful checks:

```bash
kubectl describe clustersecretstore vault-kv
kubectl describe externalsecret app-database-secret-vault -n app
kubectl logs -n external-secrets deploy/external-secrets
```

For KV v2, remember that Vault policy paths usually include `data` and `metadata`, but ESO remote references generally use the logical secret path without `data`.

---

## 24. Recommended Production Layout

Example production structure:

```text
external-secrets namespace
├── ESO controller
├── ESO service account
├── AWS IAM role binding / Vault Kubernetes auth identity

app namespace
├── ExternalSecret
├── Generated Kubernetes Secret
├── Application Deployment

AWS Secrets Manager or Vault
├── prod/app/database
├── prod/app/api
└── prod/app/third-party
```

Recommended conventions:

- Use clear secret paths, for example `prod/app/database`.
- Separate environments, for example `dev/`, `staging/`, and `prod/`.
- Keep provider access scoped by environment.
- Do not share production stores with development namespaces.
- Use GitOps for ESO manifests, but never commit secret values.

---

## 25. Minimal End-to-End Checklist

### AWS Secrets Manager

1. Install ESO.
2. Create AWS secret in Secrets Manager.
3. Create IAM policy with `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret`.
4. Configure IRSA or another supported identity method.
5. Create `ClusterSecretStore` for AWS Secrets Manager.
6. Create `ExternalSecret` in the application namespace.
7. Verify generated Kubernetes Secret.
8. Mount or inject the Secret into the workload.

### HashiCorp Vault

1. Install ESO.
2. Enable Vault KV secrets engine.
3. Store application secret in Vault.
4. Create Vault read policy.
5. Enable and configure Vault Kubernetes auth.
6. Create Vault role bound to ESO service account.
7. Create `ClusterSecretStore` for Vault.
8. Create `ExternalSecret` in the application namespace.
9. Verify generated Kubernetes Secret.
10. Mount or inject the Secret into the workload.

---

## 26. Summary

External Secrets Operator provides a clean way to bridge external secret managers and Kubernetes-native Secrets.

For AWS Secrets Manager:

- Use IAM-based authentication.
- Prefer IRSA or workload identity.
- Scope access to specific secret ARNs.

For HashiCorp Vault:

- Use Kubernetes auth.
- Use least-privilege Vault policies.
- Match KV version and mount path carefully.

In both cases, keep secret values outside Git and let ESO reconcile them into Kubernetes at runtime.

