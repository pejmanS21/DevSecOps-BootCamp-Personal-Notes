# AWS Secrets Manager and Terraform Integration Guide

## 1. Overview

AWS Secrets Manager is a managed AWS service for storing, retrieving, rotating, and auditing secrets. It is commonly used for database credentials, API tokens, OAuth client secrets, application credentials, TLS materials, and service-to-service authentication data.

Terraform can manage AWS Secrets Manager infrastructure, including:

- Secret metadata
- Secret values
- KMS encryption keys
- IAM access policies
- Resource-based secret policies
- Rotation configuration
- Cross-region replicas
- Integration with ECS, Lambda, EKS, and Kubernetes External Secrets Operator

The main Terraform resources are:

```hcl
aws_secretsmanager_secret
aws_secretsmanager_secret_version
aws_secretsmanager_secret_policy
aws_secretsmanager_secret_rotation
```

---

## 2. Why Use AWS Secrets Manager?

### 2.1 Problems It Solves

Without a secrets manager, secrets are often stored in unsafe locations such as:

- `.env` files
- Git repositories
- CI/CD variables with weak access control
- Kubernetes Secrets without encryption at rest
- EC2 user data
- Application configuration files
- Terraform variables or state files

AWS Secrets Manager helps solve these problems by providing:

- Centralized secret storage
- Encryption at rest using AWS KMS
- IAM-based access control
- Secret versioning
- Automatic rotation
- CloudTrail auditing
- Native AWS service integration

---

## 3. Core Concepts

### 3.1 Secret

A secret is the logical container that stores metadata and references one or more versions of a secret value.

Example secret name:

```text
prod/database/postgres/app
```

A good naming convention usually includes:

```text
<environment>/<service>/<component>/<purpose>
```

Examples:

```text
dev/api/stripe/webhook-secret
prod/database/postgres/app-user
prod/auth/jwt/signing-key
```

---

### 3.2 Secret Value

The actual sensitive payload is stored as a secret version.

A secret value can be:

- Plain string
- JSON string
- Binary data

Recommended JSON format:

```json
{
  "username": "app_user",
  "password": "example-password",
  "host": "postgres.example.internal",
  "port": 5432,
  "dbname": "app"
}
```

JSON is useful because applications and rotation Lambdas can read individual fields.

---

### 3.3 Versions and Staging Labels

AWS Secrets Manager stores versions of a secret. Common staging labels include:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | Current active secret value |
| `AWSPREVIOUS` | Previous secret value |
| `AWSPENDING` | Pending rotated value |

Applications should usually request `AWSCURRENT`.

---

### 3.4 Encryption

Secrets Manager encrypts secrets using AWS KMS.

You can use:

- AWS-managed KMS key
- Customer-managed KMS key

For production systems, a customer-managed KMS key is usually preferred because it allows stricter policies, key rotation, tagging, and auditing.

---

## 4. Terraform Provider Setup

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "eu-central-1"
}
```

---

## 5. Basic Secret Creation with Terraform

### 5.1 Create Secret Metadata

```hcl
resource "aws_secretsmanager_secret" "db" {
  name        = "prod/database/postgres/app"
  description = "PostgreSQL credentials for the production app service"

  recovery_window_in_days = 30

  tags = {
    Environment = "prod"
    Service     = "app"
    ManagedBy   = "terraform"
  }
}
```

This creates the secret container but does not set the secret value.

---

### 5.2 Create Secret Value

```hcl
resource "aws_secretsmanager_secret_version" "db" {
  secret_id = aws_secretsmanager_secret.db.id

  secret_string = jsonencode({
    username = "app_user"
    password = var.db_password
    host     = "postgres.prod.internal"
    port     = 5432
    dbname   = "app"
  })
}
```

Variable definition:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

Example input:

```bash
terraform apply -var='db_password=change-me-securely'
```

Important: even when variables are marked as `sensitive`, Terraform still stores secret values in the Terraform state file. Protect remote state with encryption, access controls, and state locking.

---

## 6. Safer Pattern: Create Metadata Only with Terraform

For high-security environments, avoid placing secret values in Terraform entirely.

Use Terraform to create the secret container:

```hcl
resource "aws_secretsmanager_secret" "api_key" {
  name        = "prod/payments/stripe/api-key"
  description = "Stripe API key for production payments service"

  recovery_window_in_days = 30

  tags = {
    Environment = "prod"
    Service     = "payments"
  }
}
```

Then set the value outside Terraform:

```bash
aws secretsmanager put-secret-value \
  --secret-id prod/payments/stripe/api-key \
  --secret-string '{"api_key":"sk_live_example"}'
```

This avoids storing the secret value in Terraform state.

---

## 7. KMS Integration

### 7.1 Create a Customer-Managed KMS Key

```hcl
resource "aws_kms_key" "secrets" {
  description             = "KMS key for AWS Secrets Manager secrets"
  deletion_window_in_days = 30
  enable_key_rotation     = true

  tags = {
    Environment = "prod"
    Purpose     = "secrets-manager"
  }
}

resource "aws_kms_alias" "secrets" {
  name          = "alias/prod-secrets-manager"
  target_key_id = aws_kms_key.secrets.key_id
}
```

---

### 7.2 Attach KMS Key to Secret

```hcl
resource "aws_secretsmanager_secret" "db" {
  name        = "prod/database/postgres/app"
  description = "PostgreSQL credentials for app"

  kms_key_id = aws_kms_key.secrets.arn

  recovery_window_in_days = 30
}
```

---

## 8. IAM Access Control

### 8.1 Least-Privilege Read Policy

```hcl
data "aws_iam_policy_document" "read_db_secret" {
  statement {
    effect = "Allow"

    actions = [
      "secretsmanager:GetSecretValue",
      "secretsmanager:DescribeSecret"
    ]

    resources = [
      aws_secretsmanager_secret.db.arn
    ]
  }

  statement {
    effect = "Allow"

    actions = [
      "kms:Decrypt"
    ]

    resources = [
      aws_kms_key.secrets.arn
    ]
  }
}

resource "aws_iam_policy" "read_db_secret" {
  name   = "prod-app-read-db-secret"
  policy = data.aws_iam_policy_document.read_db_secret.json
}
```

Attach the policy to an application IAM role:

```hcl
resource "aws_iam_role_policy_attachment" "app_secret_access" {
  role       = aws_iam_role.app.name
  policy_arn = aws_iam_policy.read_db_secret.arn
}
```

---

### 8.2 Avoid Broad Secret Access

Avoid this:

```hcl
resources = ["*"]
```

Avoid this:

```hcl
actions = ["secretsmanager:*"]
```

Prefer explicit secret ARNs and only required actions.

---

## 9. Secret Resource Policies

Secrets Manager supports resource-based policies. These are useful for cross-account access or additional guardrails.

Example: allow a specific IAM role to read one secret.

```hcl
data "aws_iam_policy_document" "secret_resource_policy" {
  statement {
    sid    = "AllowSpecificRoleReadSecret"
    effect = "Allow"

    principals {
      type        = "AWS"
      identifiers = [aws_iam_role.app.arn]
    }

    actions = [
      "secretsmanager:GetSecretValue",
      "secretsmanager:DescribeSecret"
    ]

    resources = ["*"]
  }
}

resource "aws_secretsmanager_secret_policy" "db" {
  secret_arn = aws_secretsmanager_secret.db.arn
  policy     = data.aws_iam_policy_document.secret_resource_policy.json

  block_public_policy = true
}
```

`block_public_policy = true` helps prevent broad or public access policies.

---

## 10. Reading Secrets in Applications

### 10.1 Python Example with boto3

```python
import json
import boto3

client = boto3.client("secretsmanager", region_name="eu-central-1")

response = client.get_secret_value(
    SecretId="prod/database/postgres/app"
)

secret = json.loads(response["SecretString"])

username = secret["username"]
password = secret["password"]
host = secret["host"]
port = secret["port"]
dbname = secret["dbname"]
```

Best practice:

- Fetch secrets at startup or through a local cache
- Avoid logging secret values
- Avoid exposing secrets through exception traces
- Use IAM roles instead of static AWS credentials

---

### 10.2 FastAPI Example

```python
import json
from functools import lru_cache

import boto3
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class DatabaseSecret(BaseModel):
    username: str
    password: str
    host: str
    port: int
    dbname: str

@lru_cache
def get_database_secret() -> DatabaseSecret:
    client = boto3.client("secretsmanager", region_name="eu-central-1")
    response = client.get_secret_value(SecretId="prod/database/postgres/app")
    return DatabaseSecret.model_validate_json(response["SecretString"])

@app.get("/health")
def health():
    secret = get_database_secret()
    return {
        "status": "ok",
        "database_host": secret.host
    }
```

Do not return passwords, tokens, or raw secret objects from APIs.

---

## 11. Rotation with Terraform

### 11.1 Rotation Concepts

Secrets Manager rotation usually uses an AWS Lambda function.

The rotation Lambda performs four logical steps:

1. Create a new secret value
2. Set the new credential in the target system
3. Test the new credential
4. Mark the new secret version as current

Rotation is especially useful for:

- RDS database credentials
- Redshift credentials
- DocumentDB credentials
- Custom API credentials

---

### 11.2 Rotation Terraform Resource

```hcl
resource "aws_secretsmanager_secret_rotation" "db" {
  secret_id           = aws_secretsmanager_secret.db.id
  rotation_lambda_arn = aws_lambda_function.rotate_db_secret.arn

  rotation_rules {
    automatically_after_days = 30
  }
}
```

Important: enabling rotation can trigger an immediate rotation. Ensure applications already retrieve credentials from Secrets Manager before enabling it.

---

### 11.3 Lambda Permission for Secrets Manager

```hcl
resource "aws_lambda_permission" "allow_secretsmanager" {
  statement_id  = "AllowExecutionFromSecretsManager"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.rotate_db_secret.function_name
  principal     = "secretsmanager.amazonaws.com"
}
```

---

### 11.4 Example Rotation Lambda Skeleton

```python
import boto3

secretsmanager = boto3.client("secretsmanager")


def lambda_handler(event, context):
    arn = event["SecretId"]
    token = event["ClientRequestToken"]
    step = event["Step"]

    if step == "createSecret":
        create_secret(arn, token)
    elif step == "setSecret":
        set_secret(arn, token)
    elif step == "testSecret":
        test_secret(arn, token)
    elif step == "finishSecret":
        finish_secret(arn, token)
    else:
        raise ValueError(f"Invalid step: {step}")


def create_secret(arn: str, token: str):
    # Generate a new password and store it as AWSPENDING
    pass


def set_secret(arn: str, token: str):
    # Update the database or external service with the pending credential
    pass


def test_secret(arn: str, token: str):
    # Verify the pending credential works
    pass


def finish_secret(arn: str, token: str):
    # Promote AWSPENDING to AWSCURRENT
    pass
```

For RDS, prefer AWS-provided rotation templates or managed integrations where possible.

---

## 12. Cross-Region Replication

Secrets Manager supports replicas in other AWS regions.

```hcl
resource "aws_secretsmanager_secret" "db" {
  name        = "prod/database/postgres/app"
  description = "Replicated production DB secret"

  replica {
    region = "eu-west-1"
  }

  replica {
    region = "us-east-1"
  }
}
```

Use this for:

- Multi-region applications
- Disaster recovery
- Latency-sensitive workloads

---

## 13. ECS Integration

ECS can inject secrets into container environment variables from Secrets Manager.

```hcl
resource "aws_ecs_task_definition" "app" {
  family                   = "app"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.app.arn

  container_definitions = jsonencode([
    {
      name  = "app"
      image = "123456789012.dkr.ecr.eu-central-1.amazonaws.com/app:latest"

      secrets = [
        {
          name      = "DB_PASSWORD"
          valueFrom = "${aws_secretsmanager_secret.db.arn}:password::"
        }
      ]
    }
  ])
}
```

The ECS task execution role needs permission to read the secret and decrypt the KMS key.

---

## 14. EKS and Kubernetes Integration

There are two common patterns:

1. Application reads directly from AWS Secrets Manager using AWS SDK
2. External Secrets Operator syncs AWS Secrets Manager values into Kubernetes Secrets

Direct SDK access avoids copying secrets into Kubernetes. External Secrets Operator is convenient for workloads that expect Kubernetes Secrets.

---

### 14.1 External Secrets Operator SecretStore

```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: app
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-central-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
```

---

### 14.2 ExternalSecret Example

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-db-secret
  namespace: app
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: app-db-secret
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: prod/database/postgres/app
        property: username
    - secretKey: password
      remoteRef:
        key: prod/database/postgres/app
        property: password
```

Resulting Kubernetes Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-db-secret
  namespace: app
type: Opaque
data:
  username: <base64>
  password: <base64>
```

---

## 15. EKS IRSA IAM Policy Example

For EKS, use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity instead of static AWS credentials.

```hcl
data "aws_iam_policy_document" "external_secrets_read" {
  statement {
    effect = "Allow"

    actions = [
      "secretsmanager:GetSecretValue",
      "secretsmanager:DescribeSecret"
    ]

    resources = [
      aws_secretsmanager_secret.db.arn
    ]
  }

  statement {
    effect = "Allow"

    actions = ["kms:Decrypt"]

    resources = [
      aws_kms_key.secrets.arn
    ]
  }
}

resource "aws_iam_policy" "external_secrets_read" {
  name   = "external-secrets-read-prod-db"
  policy = data.aws_iam_policy_document.external_secrets_read.json
}
```

Attach this policy to the IAM role used by the Kubernetes service account running External Secrets Operator.

---

## 16. Complete Terraform Module Example

```hcl
variable "name" {
  type = string
}

variable "description" {
  type    = string
  default = null
}

variable "kms_key_id" {
  type    = string
  default = null
}

variable "recovery_window_in_days" {
  type    = number
  default = 30
}

variable "secret_string" {
  type      = string
  default   = null
  sensitive = true
}

variable "tags" {
  type    = map(string)
  default = {}
}

resource "aws_secretsmanager_secret" "this" {
  name                    = var.name
  description             = var.description
  kms_key_id              = var.kms_key_id
  recovery_window_in_days = var.recovery_window_in_days

  tags = var.tags
}

resource "aws_secretsmanager_secret_version" "this" {
  count = var.secret_string == null ? 0 : 1

  secret_id     = aws_secretsmanager_secret.this.id
  secret_string = var.secret_string
}

output "secret_arn" {
  value = aws_secretsmanager_secret.this.arn
}

output "secret_name" {
  value = aws_secretsmanager_secret.this.name
}
```

Usage:

```hcl
module "db_secret" {
  source = "./modules/secrets-manager-secret"

  name        = "prod/database/postgres/app"
  description = "Production app database credentials"
  kms_key_id  = aws_kms_key.secrets.arn

  secret_string = jsonencode({
    username = "app_user"
    password = var.db_password
    host     = "postgres.prod.internal"
    port     = 5432
    dbname   = "app"
  })

  tags = {
    Environment = "prod"
    Service     = "app"
  }
}
```

---

## 17. Terraform State Security

This is one of the most important Terraform considerations.

If you manage secret values using `aws_secretsmanager_secret_version`, the secret value is stored in Terraform state.

Recommended controls:

- Use remote backend such as S3
- Enable S3 bucket encryption
- Enable S3 bucket versioning
- Restrict IAM access to the state bucket
- Use DynamoDB or equivalent state locking
- Do not commit local `terraform.tfstate`
- Avoid outputting secret values
- Prefer metadata-only Terraform management for highly sensitive secrets

Example S3 backend:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state"
    key            = "prod/secrets-manager/terraform.tfstate"
    region         = "eu-central-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

---

## 18. CI/CD Considerations

### 18.1 Do Not Pass Secrets in Plain Logs

Avoid:

```bash
terraform apply -var="db_password=my-password"
```

Prefer CI/CD secret variables, OIDC, or manual secret insertion outside Terraform.

---

### 18.2 Use AWS OIDC Federation

For GitHub Actions, GitLab CI, or other CI/CD systems, prefer OIDC federation over long-lived AWS access keys.

The CI role should have only the permissions required to create/update the secret metadata.

---

## 19. Best Practices

### 19.1 Naming

Use clear hierarchical names:

```text
prod/database/postgres/app
prod/api/github/oauth-client
staging/payments/stripe/webhook-secret
```

---

### 19.2 Access Control

Use least privilege:

- Grant access to specific secret ARNs
- Avoid wildcard access
- Separate read, write, rotate, and admin roles
- Use KMS permissions carefully

---

### 19.3 Rotation

Use rotation for credentials that support it:

- Database users
- Service users
- API keys where provider supports regeneration

Not all secrets are easy to rotate automatically. Some third-party API keys may require manual rotation.

---

### 19.4 Application Design

Applications should:

- Retrieve secrets at startup or through a cache
- Avoid logging secrets
- Handle secret rotation gracefully
- Reconnect if database credentials change
- Avoid storing secrets in application config files

---

### 19.5 Terraform Design

Prefer this pattern:

- Terraform manages secret metadata, IAM, KMS, and rotation config
- Secret values are inserted manually or through a secure pipeline
- Applications read secrets at runtime

Avoid this pattern:

- Hardcoding secret values in Terraform files
- Outputting secret values
- Sharing Terraform state broadly

---

## 20. Common Mistakes

### Mistake 1: Storing Secrets in Terraform Code

Bad:

```hcl
secret_string = "supersecretpassword"
```

Use variables or external secret injection, but remember state still stores the value.

---

### Mistake 2: Giving All Services Access to All Secrets

Bad:

```hcl
resources = ["*"]
```

Use per-service policies.

---

### Mistake 3: Ignoring KMS Permissions

If using a customer-managed KMS key, the application needs both:

```text
secretsmanager:GetSecretValue
kms:Decrypt
```

---

### Mistake 4: Assuming Rotation Is Automatic Without Configuration

Secrets Manager supports automatic rotation, but you must configure the rotation Lambda or supported managed rotation integration.

---

### Mistake 5: Syncing Secrets to Kubernetes Without Understanding the Risk

External Secrets Operator is useful, but once synced, the secret exists as a Kubernetes Secret. Kubernetes RBAC, etcd encryption, and namespace boundaries still matter.

---

## 21. Recommended Production Architecture

For AWS-native workloads:

```text
Application IAM Role
        |
        | secretsmanager:GetSecretValue
        v
AWS Secrets Manager
        |
        | kms:Decrypt
        v
AWS KMS Customer-Managed Key
```

For EKS workloads:

```text
Pod ServiceAccount
        |
        | IRSA / EKS Pod Identity
        v
IAM Role
        |
        | secretsmanager:GetSecretValue + kms:Decrypt
        v
AWS Secrets Manager
```

For Kubernetes workloads requiring Kubernetes Secrets:

```text
External Secrets Operator
        |
        | IAM Role
        v
AWS Secrets Manager
        |
        v
Kubernetes Secret
        |
        v
Application Pod
```

---

## 22. Summary

AWS Secrets Manager provides centralized secret storage, encryption, IAM-based access control, versioning, auditability, and rotation capabilities. Terraform is well suited for managing the surrounding infrastructure: secret containers, IAM permissions, KMS keys, resource policies, and rotation configuration.

The safest Terraform approach is usually to manage secret metadata and access policies with Terraform while keeping actual secret values out of Terraform state whenever possible.

