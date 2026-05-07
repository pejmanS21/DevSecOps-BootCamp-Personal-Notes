# HashiCorp Vault and Terraform Integration Guide

## 1. Overview

HashiCorp Vault is a centralized secrets management and data protection platform. It is used to store, generate, lease, revoke, rotate, and audit access to sensitive data.

Terraform can be used to manage Vault configuration as infrastructure-as-code, including:

- Auth methods
- Secrets engines
- Policies
- Static KV secrets
- Dynamic database secrets
- Kubernetes auth roles
- AppRole roles
- Audit devices
- Token roles
- Namespaces in Vault Enterprise

Vault and Terraform can also be used in the opposite direction: Terraform can retrieve short-lived credentials from Vault and use them to provision infrastructure.

Common use cases:

- Manage Vault configuration with Terraform
- Store application secrets in Vault
- Generate dynamic database credentials
- Authenticate Kubernetes workloads to Vault
- Inject Vault-managed secrets into Kubernetes workloads
- Use Vault-generated AWS credentials during Terraform runs

---

## 2. Important Terraform Warning

Terraform is useful for managing Vault infrastructure, but secret values must be handled carefully.

If you create secret values through Terraform, those values may appear in:

- Terraform state
- Terraform plan files
- Terraform logs
- CI/CD logs
- Remote backend history

For production environments, the safer pattern is usually:

```text
Terraform manages Vault configuration.
Applications and secure pipelines write/read secret values directly from Vault.
Terraform does not manage sensitive secret payloads unless explicitly required.
```

Use Terraform for:

- Policies
- Auth backends
- Secret engine mounts
- Roles
- Audit devices
- Access boundaries

Avoid Terraform for:

- Password values
- API tokens
- Private keys
- Long-lived credentials

---

## 3. Core Vault Concepts

### 3.1 Secrets Engine

A secrets engine stores, generates, or transforms secrets.

Examples:

| Secrets Engine | Purpose |
|---|---|
| `kv-v2` | Static key-value secrets with versioning |
| `database` | Dynamic database credentials |
| `aws` | Dynamic AWS credentials |
| `pki` | Certificate authority and TLS certificate issuance |
| `transit` | Encryption-as-a-service |
| `ssh` | SSH certificate signing or one-time passwords |

---

### 3.2 Auth Method

An auth method verifies an identity and returns a Vault token.

Examples:

| Auth Method | Common Use Case |
|---|---|
| `token` | Bootstrap/admin access |
| `approle` | Machine-to-machine auth |
| `kubernetes` | Kubernetes workloads |
| `jwt` / `oidc` | CI/CD and human SSO |
| `aws` | AWS IAM-based workload auth |
| `userpass` | Simple user/password auth, mostly non-production |

---

### 3.3 Policy

Vault policies define what a token can do.

Example policy:

```hcl
path "secret/data/app/*" {
  capabilities = ["read"]
}
```

Common capabilities:

| Capability | Meaning |
|---|---|
| `create` | Create new data |
| `read` | Read existing data |
| `update` | Modify existing data |
| `delete` | Delete data |
| `list` | List keys |
| `sudo` | Access privileged endpoints |

---

### 3.4 Lease and TTL

Vault can issue credentials with leases and TTLs.

Example:

```text
username: v-token-prod-app-abc123
password: temporary-password
lease_duration: 1h
renewable: true
```

When the lease expires, Vault can revoke the credential automatically.

---

## 4. Terraform Provider Setup

### 4.1 Basic Provider Configuration

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 5.0"
    }
  }
}

provider "vault" {
  address = var.vault_addr
  token   = var.vault_token
}

variable "vault_addr" {
  type = string
}

variable "vault_token" {
  type      = string
  sensitive = true
}
```

Example environment variables:

```bash
export VAULT_ADDR="https://vault.example.com"
export VAULT_TOKEN="hvs.example"
terraform plan
```

Provider configuration can often omit explicit values if environment variables are used.

---

### 4.2 Recommended Provider Token Policy

Do not run Terraform against Vault using the root token.

Create a limited Terraform administration policy.

Example:

```hcl
path "sys/mounts/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "sys/auth/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "auth/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "sys/policies/acl/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "secret/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}
```

This is still broad. For production, narrow the policy to specific mounts and paths.

---

## 5. Managing KV Secrets Engine with Terraform

### 5.1 Enable KV v2

```hcl
resource "vault_mount" "kv" {
  path        = "secret"
  type        = "kv-v2"
  description = "KV v2 secrets engine for application secrets"

  options = {
    version = "2"
  }
}
```

KV v2 supports:

- Versioned secrets
- Soft delete
- Metadata
- Check-and-set behavior

---

### 5.2 Create a Policy for Reading App Secrets

```hcl
resource "vault_policy" "app_read" {
  name = "app-read-secrets"

  policy = <<EOT
path "secret/data/app/*" {
  capabilities = ["read"]
}

path "secret/metadata/app/*" {
  capabilities = ["list"]
}
EOT
}
```

Important KV v2 path distinction:

```text
Logical secret path: secret/app/config
API data path:       secret/data/app/config
Metadata path:       secret/metadata/app/config
```

---

### 5.3 Store a KV Secret with Terraform

```hcl
resource "vault_kv_secret_v2" "app_config" {
  mount = vault_mount.kv.path
  name  = "app/config"

  data_json = jsonencode({
    username = "app_user"
    password = var.app_password
  })
}

variable "app_password" {
  type      = string
  sensitive = true
}
```

Warning: this stores the secret value in Terraform state. Use this only when the state backend is strongly protected and the risk is accepted.

---

### 5.4 Safer Pattern: Terraform Creates the Mount and Policy Only

Terraform:

```hcl
resource "vault_mount" "kv" {
  path = "secret"
  type = "kv-v2"
}

resource "vault_policy" "app_read" {
  name = "app-read-secrets"

  policy = <<EOT
path "secret/data/app/*" {
  capabilities = ["read"]
}
EOT
}
```

Secret value written outside Terraform:

```bash
vault kv put secret/app/config \
  username="app_user" \
  password="secure-password"
```

This avoids placing the secret payload in Terraform state.

---

## 6. AppRole Integration with Terraform

AppRole is commonly used for machine-to-machine authentication outside Kubernetes.

Typical use cases:

- CI/CD pipelines
- VM-based applications
- Batch jobs
- Automation scripts

---

### 6.1 Enable AppRole Auth

```hcl
resource "vault_auth_backend" "approle" {
  type        = "approle"
  path        = "approle"
  description = "AppRole auth for machine workloads"
}
```

---

### 6.2 Create an AppRole Role

```hcl
resource "vault_approle_auth_backend_role" "app" {
  backend        = vault_auth_backend.approle.path
  role_name      = "app-role"
  token_policies = [vault_policy.app_read.name]

  token_ttl     = 3600
  token_max_ttl = 7200

  secret_id_ttl      = 600
  secret_id_num_uses = 1
}
```

Security recommendations:

- Use short `secret_id_ttl`
- Use low `secret_id_num_uses`
- Restrict CIDR ranges where possible
- Do not commit Role ID or Secret ID
- Deliver Secret ID through a secure channel

---

### 6.3 Retrieve Role ID

```hcl
data "vault_approle_auth_backend_role_id" "app" {
  backend   = vault_auth_backend.approle.path
  role_name = vault_approle_auth_backend_role.app.role_name
}

output "app_role_id" {
  value     = data.vault_approle_auth_backend_role_id.app.role_id
  sensitive = true
}
```

In production, avoid outputting role IDs unless necessary.

---

## 7. Kubernetes Auth Integration with Terraform

Vault Kubernetes auth allows pods to authenticate with Vault using Kubernetes ServiceAccount tokens.

Flow:

```text
Pod ServiceAccount token
        |
        v
Vault Kubernetes auth method
        |
        v
Vault token with mapped policy
        |
        v
Read allowed secrets
```

---

### 7.1 Enable Kubernetes Auth

```hcl
resource "vault_auth_backend" "kubernetes" {
  type        = "kubernetes"
  path        = "kubernetes"
  description = "Kubernetes auth for EKS workloads"
}
```

---

### 7.2 Configure Kubernetes Auth Backend

```hcl
resource "vault_kubernetes_auth_backend_config" "eks" {
  backend = vault_auth_backend.kubernetes.path

  kubernetes_host    = var.kubernetes_host
  kubernetes_ca_cert = var.kubernetes_ca_cert

  token_reviewer_jwt = var.token_reviewer_jwt
}

variable "kubernetes_host" {
  type = string
}

variable "kubernetes_ca_cert" {
  type      = string
  sensitive = true
}

variable "token_reviewer_jwt" {
  type      = string
  sensitive = true
}
```

Warning: `token_reviewer_jwt` is sensitive and may be stored in Terraform state. Consider using a secure workflow and protected remote state.

---

### 7.3 Create Kubernetes Workload Policy

```hcl
resource "vault_policy" "k8s_app" {
  name = "k8s-app-read-secrets"

  policy = <<EOT
path "secret/data/apps/payment-api/*" {
  capabilities = ["read"]
}
EOT
}
```

---

### 7.4 Create Kubernetes Auth Role

```hcl
resource "vault_kubernetes_auth_backend_role" "payment_api" {
  backend  = vault_auth_backend.kubernetes.path
  role_name = "payment-api"

  bound_service_account_names      = ["payment-api"]
  bound_service_account_namespaces = ["payments"]

  token_policies = [vault_policy.k8s_app.name]
  token_ttl      = 3600
}
```

This means only pods using this Kubernetes identity can get a Vault token with the `k8s-app-read-secrets` policy:

```text
namespace: payments
serviceAccount: payment-api
```

---

### 7.5 Kubernetes ServiceAccount Example

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payment-api
  namespace: payments
```

---

### 7.6 Pod with Vault Agent Injector

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  namespace: payments
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "payment-api"
        vault.hashicorp.com/agent-inject-secret-config: "secret/data/apps/payment-api/config"
        vault.hashicorp.com/agent-inject-template-config: |
          {{- with secret "secret/data/apps/payment-api/config" -}}
          export DB_USERNAME="{{ .Data.data.username }}"
          export DB_PASSWORD="{{ .Data.data.password }}"
          {{- end }}
    spec:
      serviceAccountName: payment-api
      containers:
        - name: payment-api
          image: example/payment-api:latest
          command: ["/bin/sh"]
          args:
            - "-c"
            - ". /vault/secrets/config && ./app"
```

This pattern avoids storing secrets directly in Kubernetes manifests.

---

## 8. Database Dynamic Secrets with Terraform

The database secrets engine can generate short-lived database credentials on demand.

Benefits:

- No static database passwords in application config
- Automatic credential expiration
- Easy revocation
- Per-workload database users
- Better auditability

---

### 8.1 Enable Database Secrets Engine

```hcl
resource "vault_mount" "database" {
  path        = "database"
  type        = "database"
  description = "Dynamic database credentials"
}
```

---

### 8.2 Configure PostgreSQL Connection

```hcl
resource "vault_database_secret_backend_connection" "postgres" {
  backend       = vault_mount.database.path
  name          = "postgres-prod"
  allowed_roles = ["payment-api-readonly"]

  postgresql {
    connection_url = "postgresql://{{username}}:{{password}}@postgres.prod.internal:5432/postgres?sslmode=require"
    username       = var.postgres_admin_username
    password       = var.postgres_admin_password
  }
}

variable "postgres_admin_username" {
  type      = string
  sensitive = true
}

variable "postgres_admin_password" {
  type      = string
  sensitive = true
}
```

Warning: database admin credentials in this resource can be stored in Terraform state. A safer production approach is to configure the connection through a secure operational workflow or protect Terraform state heavily.

---

### 8.3 Create Database Role

```hcl
resource "vault_database_secret_backend_role" "payment_api_readonly" {
  backend = vault_mount.database.path
  name    = "payment-api-readonly"
  db_name = vault_database_secret_backend_connection.postgres.name

  default_ttl = 3600
  max_ttl     = 86400

  creation_statements = [
    <<EOT
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';
GRANT CONNECT ON DATABASE app TO "{{name}}";
GRANT USAGE ON SCHEMA public TO "{{name}}";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "{{name}}";
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO "{{name}}";
EOT
  ]

  revocation_statements = [
    <<EOT
REVOKE ALL PRIVILEGES ON ALL TABLES IN SCHEMA public FROM "{{name}}";
REVOKE ALL PRIVILEGES ON SCHEMA public FROM "{{name}}";
REVOKE ALL PRIVILEGES ON DATABASE app FROM "{{name}}";
DROP ROLE IF EXISTS "{{name}}";
EOT
  ]
}
```

---

### 8.4 Policy for Reading Dynamic Database Credentials

```hcl
resource "vault_policy" "payment_api_db_creds" {
  name = "payment-api-db-creds"

  policy = <<EOT
path "database/creds/payment-api-readonly" {
  capabilities = ["read"]
}
EOT
}
```

---

### 8.5 Read Dynamic Credentials

CLI example:

```bash
vault read database/creds/payment-api-readonly
```

Example output:

```text
Key                Value
---                -----
lease_id           database/creds/payment-api-readonly/abc123
lease_duration     1h
lease_renewable    true
password           generated-password
username           v-token-payment-api-readonly-abc123
```

Application behavior:

- Read credentials from Vault
- Connect to database
- Renew lease if needed
- Re-read credentials when expired
- Reconnect gracefully

---

## 9. AWS Dynamic Secrets with Terraform

Vault can generate short-lived AWS credentials using the AWS secrets engine.

Use cases:

- Terraform runs with temporary AWS credentials
- CI/CD jobs without long-lived AWS access keys
- Per-workload AWS credentials

---

### 9.1 Enable AWS Secrets Engine

```hcl
resource "vault_aws_secret_backend" "aws" {
  path        = "aws"
  description = "Dynamic AWS credentials"

  region = "eu-central-1"
}
```

Vault should authenticate to AWS using an IAM role where possible instead of static access keys.

---

### 9.2 Create AWS Secret Backend Role

```hcl
resource "vault_aws_secret_backend_role" "terraform_operator" {
  backend         = vault_aws_secret_backend.aws.path
  name            = "terraform-operator"
  credential_type = "assumed_role"

  role_arns = [
    "arn:aws:iam::123456789012:role/TerraformOperatorRole"
  ]

  default_sts_ttl = 3600
  max_sts_ttl     = 7200
}
```

---

### 9.3 Terraform Reads AWS Credentials from Vault

```hcl
provider "vault" {
  address = var.vault_addr
}

data "vault_aws_access_credentials" "terraform" {
  backend = "aws"
  role    = "terraform-operator"
  type    = "sts"
}

provider "aws" {
  region = "eu-central-1"

  access_key = data.vault_aws_access_credentials.terraform.access_key
  secret_key = data.vault_aws_access_credentials.terraform.secret_key
  token      = data.vault_aws_access_credentials.terraform.security_token
}
```

This allows Terraform to provision AWS resources using short-lived credentials generated by Vault.

Important: credentials may still be present in Terraform state depending on provider behavior and usage. Protect Terraform state.

---

## 10. Audit Devices with Terraform

Vault audit devices record requests and responses metadata. Production Vault should have audit logging enabled.

### 10.1 Enable File Audit Device

```hcl
resource "vault_audit" "file" {
  type = "file"

  options = {
    file_path = "/var/log/vault/audit.log"
  }
}
```

---

### 10.2 Enable Syslog Audit Device

```hcl
resource "vault_audit" "syslog" {
  type = "syslog"

  options = {
    facility = "AUTH"
    tag      = "vault"
  }
}
```

Recommendations:

- Enable at least one audit device before production use
- Forward audit logs to a centralized logging system
- Restrict access to audit logs
- Monitor denied requests and suspicious paths

---

## 11. Transit Secrets Engine with Terraform

The Transit engine provides encryption-as-a-service. Vault encrypts and decrypts data without storing the plaintext data itself.

Use cases:

- Application-level encryption
- Envelope encryption
- Signing and verification
- Tokenization workflows

---

### 11.1 Enable Transit

```hcl
resource "vault_mount" "transit" {
  path        = "transit"
  type        = "transit"
  description = "Encryption as a service"
}
```

---

### 11.2 Create Transit Key

```hcl
resource "vault_transit_secret_backend_key" "app" {
  backend = vault_mount.transit.path
  name    = "payment-api"

  type                = "aes256-gcm96"
  deletion_allowed    = false
  exportable          = false
  allow_plaintext_backup = false
}
```

---

### 11.3 Policy for Encryption and Decryption

```hcl
resource "vault_policy" "payment_api_transit" {
  name = "payment-api-transit"

  policy = <<EOT
path "transit/encrypt/payment-api" {
  capabilities = ["update"]
}

path "transit/decrypt/payment-api" {
  capabilities = ["update"]
}
EOT
}
```

Application encrypt example:

```bash
vault write transit/encrypt/payment-api plaintext=$(printf "hello" | base64)
```

Application decrypt example:

```bash
vault write transit/decrypt/payment-api ciphertext="vault:v1:..."
```

---

## 12. PKI Secrets Engine with Terraform

Vault PKI can issue internal TLS certificates.

Use cases:

- Internal service TLS
- mTLS
- Kubernetes workloads
- Internal ingress certificates

---

### 12.1 Enable PKI

```hcl
resource "vault_mount" "pki" {
  path                      = "pki"
  type                      = "pki"
  description               = "Internal PKI"
  default_lease_ttl_seconds = 86400
  max_lease_ttl_seconds     = 315360000
}
```

---

### 12.2 Generate Root CA

```hcl
resource "vault_pki_secret_backend_root_cert" "root" {
  backend = vault_mount.pki.path

  type        = "internal"
  common_name = "example.internal"
  ttl         = "87600h"
}
```

---

### 12.3 Create PKI Role

```hcl
resource "vault_pki_secret_backend_role" "service" {
  backend = vault_mount.pki.path
  name    = "service"

  allowed_domains    = ["example.internal"]
  allow_subdomains   = true
  allow_bare_domains = false

  max_ttl = "720h"
}
```

Issue certificate:

```bash
vault write pki/issue/service \
  common_name="api.example.internal" \
  ttl="24h"
```

---

## 13. Terraform Module Pattern

A reusable module can manage a KV mount, policy, and Kubernetes role.

### 13.1 Module Inputs

```hcl
variable "mount_path" {
  type = string
}

variable "app_name" {
  type = string
}

variable "namespace" {
  type = string
}

variable "service_account" {
  type = string
}

variable "secret_path" {
  type = string
}

variable "kubernetes_auth_backend" {
  type    = string
  default = "kubernetes"
}
```

---

### 13.2 Module Resources

```hcl
resource "vault_policy" "app" {
  name = "${var.app_name}-read-secrets"

  policy = <<EOT
path "${var.mount_path}/data/${var.secret_path}/*" {
  capabilities = ["read"]
}
EOT
}

resource "vault_kubernetes_auth_backend_role" "app" {
  backend  = var.kubernetes_auth_backend
  role_name = var.app_name

  bound_service_account_names      = [var.service_account]
  bound_service_account_namespaces = [var.namespace]

  token_policies = [vault_policy.app.name]
  token_ttl      = 3600
}
```

---

### 13.3 Module Usage

```hcl
module "payment_api_vault_access" {
  source = "./modules/vault-k8s-app-access"

  mount_path               = "secret"
  app_name                 = "payment-api"
  namespace                = "payments"
  service_account          = "payment-api"
  secret_path              = "apps/payment-api"
  kubernetes_auth_backend  = "kubernetes"
}
```

---

## 14. CI/CD Integration Patterns

### 14.1 GitHub Actions with Vault OIDC/JWT

Recommended pattern:

```text
GitHub Actions OIDC token
        |
        v
Vault JWT/OIDC auth method
        |
        v
Short-lived Vault token
        |
        v
Read secrets or generate cloud credentials
```

Terraform can manage the Vault JWT auth backend and roles, but bootstrapping requires initial admin access.

---

### 14.2 CI/CD Best Practices

- Avoid long-lived Vault tokens in CI/CD
- Prefer OIDC/JWT authentication
- Use short token TTLs
- Use narrowly scoped policies
- Do not print secrets in logs
- Protect Terraform plan and state artifacts
- Separate Vault admin Terraform from application Terraform

---

## 15. State Backend Security

Terraform state can contain sensitive Vault configuration and secret material.

Minimum protections:

- Use encrypted remote state
- Restrict backend access
- Enable state locking
- Avoid sharing plan files
- Avoid storing state locally
- Mark outputs as sensitive
- Do not use root Vault tokens
- Rotate Terraform operator tokens periodically

Example S3 backend:

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "vault/prod/terraform.tfstate"
    region         = "eu-central-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

---

## 16. Recommended Repository Structure

```text
terraform-vault/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── providers.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── prod/
├── modules/
│   ├── kv-engine/
│   ├── kubernetes-app-access/
│   ├── database-dynamic-secrets/
│   ├── approle-app-access/
│   └── transit-key/
└── policies/
    ├── payment-api.hcl
    ├── terraform-admin.hcl
    └── ci-readonly.hcl
```

---

## 17. Production Design Recommendations

### 17.1 Separate Bootstrap from Day-2 Management

Bootstrap phase:

- Initialize Vault
- Unseal or configure auto-unseal
- Enable audit logging
- Create Terraform operator policy
- Create Terraform operator token/auth method

Day-2 Terraform management:

- Auth backends
- Secrets engines
- Policies
- Roles
- Application access

---

### 17.2 Separate Admin and Application Workspaces

Use separate Terraform workspaces or repositories:

```text
vault-platform-admin
vault-application-access
application-infrastructure
```

This reduces blast radius.

---

### 17.3 Prefer Dynamic Secrets

Prefer this:

```text
Vault database engine -> short-lived DB credentials
```

Over this:

```text
KV secret -> static DB username/password
```

Dynamic credentials reduce long-term exposure and simplify revocation.

---

### 17.4 Avoid Terraform-Managed Secret Values

Prefer:

```text
Terraform creates mounts, policies, roles.
Secure runtime workflows write secret values.
Applications read secrets from Vault.
```

Avoid:

```text
Terraform writes all passwords into Vault.
Terraform state stores all passwords.
```

---

## 18. Common Mistakes

### Mistake 1: Using the Root Token with Terraform

Bad:

```bash
export VAULT_TOKEN=<root-token>
terraform apply
```

Use a limited Terraform operator token instead.

---

### Mistake 2: Overly Broad Policies

Bad:

```hcl
path "secret/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}
```

Better:

```hcl
path "secret/data/apps/payment-api/*" {
  capabilities = ["read"]
}
```

---

### Mistake 3: Storing Secrets in Terraform State

Bad:

```hcl
resource "vault_kv_secret_v2" "db" {
  mount = "secret"
  name  = "db"

  data_json = jsonencode({
    password = "hardcoded-password"
  })
}
```

Better:

```bash
vault kv put secret/db password="secure-password"
```

Terraform should manage the access model, not necessarily the payload.

---

### Mistake 4: Long-Lived Tokens

Avoid long-lived application tokens. Use auth methods that issue short-lived renewable tokens.

---

### Mistake 5: No Audit Device

A Vault cluster without audit logging is incomplete for production.

---

## 19. Complete Example: Kubernetes App Access to KV Secret

This example creates:

- KV v2 mount
- App read policy
- Kubernetes auth backend
- Kubernetes auth role

```hcl
terraform {
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 5.0"
    }
  }
}

provider "vault" {
  address = var.vault_addr
}

variable "vault_addr" {
  type = string
}

variable "kubernetes_host" {
  type = string
}

variable "kubernetes_ca_cert" {
  type      = string
  sensitive = true
}

variable "token_reviewer_jwt" {
  type      = string
  sensitive = true
}

resource "vault_mount" "kv" {
  path        = "secret"
  type        = "kv-v2"
  description = "Application secrets"
}

resource "vault_policy" "payment_api" {
  name = "payment-api-read-secrets"

  policy = <<EOT
path "secret/data/apps/payment-api/*" {
  capabilities = ["read"]
}
EOT
}

resource "vault_auth_backend" "kubernetes" {
  type = "kubernetes"
  path = "kubernetes"
}

resource "vault_kubernetes_auth_backend_config" "this" {
  backend = vault_auth_backend.kubernetes.path

  kubernetes_host    = var.kubernetes_host
  kubernetes_ca_cert = var.kubernetes_ca_cert
  token_reviewer_jwt = var.token_reviewer_jwt
}

resource "vault_kubernetes_auth_backend_role" "payment_api" {
  backend  = vault_auth_backend.kubernetes.path
  role_name = "payment-api"

  bound_service_account_names      = ["payment-api"]
  bound_service_account_namespaces = ["payments"]

  token_policies = [vault_policy.payment_api.name]
  token_ttl      = 3600
}
```

Write the secret outside Terraform:

```bash
vault kv put secret/apps/payment-api/config \
  username="payment_user" \
  password="secure-password"
```

---

## 20. Summary

Terraform is a strong tool for managing Vault as infrastructure-as-code. It is best used to define the access and security model: auth methods, policies, roles, mounts, audit devices, and dynamic secret engines.

For production systems, avoid putting sensitive secret payloads directly in Terraform configuration or state. Prefer dynamic secrets, short-lived credentials, least-privilege policies, protected remote state, and runtime secret retrieval through Vault-native authentication methods such as Kubernetes auth, AppRole, JWT/OIDC, or AWS IAM auth.

