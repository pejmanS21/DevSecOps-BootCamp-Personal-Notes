# AWS Systems Manager (SSM)
> A comprehensive reference guide covering SSM features, session management, Parameter Store, Patch Manager, and more.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Core Concepts](#2-core-concepts)
3. [SSM Agent](#3-ssm-agent)
4. [Session Manager](#4-session-manager)
5. [Parameter Store](#5-parameter-store)
6. [Secrets Manager vs Parameter Store](#6-secrets-manager-vs-parameter-store)
7. [Run Command](#7-run-command)
8. [Patch Manager](#8-patch-manager)
9. [State Manager](#9-state-manager)
10. [Automation](#10-automation)
11. [Inventory](#11-inventory)
12. [IAM & Permissions](#12-iam--permissions)
13. [SSM with EKS / Kubernetes](#13-ssm-with-eks--kubernetes)
14. [Best Practices](#14-best-practices)
15. [CLI Cheatsheet](#15-cli-cheatsheet)

---

## 1. Overview

AWS Systems Manager (SSM) is a management service that gives you visibility and control over your AWS infrastructure. It enables operational tasks at scale — without requiring direct SSH/RDP access, open inbound ports, or bastion hosts.

```
┌──────────────────────────────────────────────────────────────────────┐
│                       AWS Systems Manager                            │
│                                                                      │
│  ┌─────────────┐  ┌────────────────┐  ┌──────────────────────────┐  │
│  │   Session   │  │  Parameter     │  │   Run Command /          │  │
│  │   Manager   │  │  Store         │  │   Automation             │  │
│  └─────────────┘  └────────────────┘  └──────────────────────────┘  │
│  ┌─────────────┐  ┌────────────────┐  ┌──────────────────────────┐  │
│  │   Patch     │  │  State         │  │   Inventory              │  │
│  │   Manager   │  │  Manager       │  │                          │  │
│  └─────────────┘  └────────────────┘  └──────────────────────────┘  │
│                                                                      │
│              All communicate via SSM Agent on managed nodes          │
└──────────────────────────────────────────────────────────────────────┘
```

### Key Benefits

| Benefit | Description |
|---|---|
| **No open ports** | No SSH (22) or RDP (3389) needed |
| **No bastion hosts** | Eliminates jump servers entirely |
| **Audit trail** | All sessions and commands logged to CloudWatch / S3 |
| **Cross-platform** | Works on EC2, on-premises, ECS, and hybrid environments |
| **IAM-integrated** | Access controlled via IAM policies, not SSH keys |
| **Free tier** | Most core features are free (Parameter Store Advanced has cost) |

---

## 2. Core Concepts

### Managed Nodes

Any compute resource registered with SSM. Can be:

- **EC2 instances** — most common
- **On-premises servers** — via hybrid activations
- **Edge devices** — IoT/edge via SSM Agent
- **VMs** — VMware, Hyper-V, etc.

For a node to be managed by SSM, it must:

1. Have the **SSM Agent** installed and running
2. Have an **IAM instance profile** with SSM permissions
3. Have **network connectivity** to SSM endpoints (via internet or VPC endpoint)

### SSM Endpoints (VPC)

For private subnets without internet access, create these VPC Interface Endpoints:

```
com.amazonaws.<region>.ssm
com.amazonaws.<region>.ssmmessages
com.amazonaws.<region>.ec2messages
```

---

## 3. SSM Agent

The SSM Agent is the software installed on managed nodes that processes SSM requests.

### Installation Status by Platform

| Platform | Pre-installed? | Notes |
|---|---|---|
| Amazon Linux 2 / AL2023 | ✅ Yes | Enabled by default |
| Ubuntu 18.04+ | ✅ Yes | On AWS-provided AMIs |
| Windows Server 2016+ | ✅ Yes | On AWS-provided AMIs |
| Custom AMIs | ❌ No | Must install manually |
| On-premises | ❌ No | Requires hybrid activation |

### Install SSM Agent (Linux)

```bash
# Amazon Linux / RHEL / CentOS
sudo yum install -y amazon-ssm-agent
sudo systemctl enable amazon-ssm-agent
sudo systemctl start amazon-ssm-agent

# Ubuntu / Debian
sudo snap install amazon-ssm-agent --classic
sudo systemctl enable snap.amazon-ssm-agent.amazon-ssm-agent
sudo systemctl start snap.amazon-ssm-agent.amazon-ssm-agent
```

### Check Agent Status

```bash
sudo systemctl status amazon-ssm-agent

# Verify connectivity to SSM
aws ssm describe-instance-information --query "InstanceInformationList[*].[InstanceId,PingStatus]"
```

### On-premises Hybrid Activation

```bash
# 1. Create a hybrid activation
aws ssm create-activation \
  --description "On-prem servers" \
  --default-instance-name "onprem-node" \
  --iam-role service-role/AmazonEC2RunCommandRoleForManagedInstances \
  --registration-limit 10

# Returns: ActivationId + ActivationCode

# 2. Register the on-premises server
sudo amazon-ssm-agent -register \
  -code "<ActivationCode>" \
  -id "<ActivationId>" \
  -region us-east-1
```

---

## 4. Session Manager

Session Manager provides interactive shell access to managed nodes through the AWS Console or CLI — **without opening any inbound ports** or managing SSH keys.

### Architecture

```
Developer / Operator
        │
        │  (HTTPS / WSS)
        ▼
  AWS Console / CLI
        │
        ▼
  SSM Service (control plane)
        │
        │  (SSM Agent outbound connection)
        ▼
  SSM Agent on EC2 / Server
        │
        ▼
  Interactive Shell
```

> The EC2 instance only needs **outbound** internet access (or VPC endpoints).  
> No inbound rules, no SSH keys, no bastion.

### Start a Session (CLI)

```bash
# Install session manager plugin first
# https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html

# Start interactive session
aws ssm start-session --target i-0123456789abcdef0

# SSH-style port forwarding (tunnel)
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["5432"],"localPortNumber":["15432"]}'

# Port forward to a remote host (RDS, ElastiCache, etc.)
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.cluster.us-east-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

### Session Logging

Configure session logging in the SSM console under **Session Manager → Preferences**:

```json
{
  "s3BucketName": "my-ssm-session-logs",
  "s3KeyPrefix": "session-logs/",
  "cloudWatchLogGroupName": "/aws/ssm/sessions",
  "cloudWatchEncryptionEnabled": true,
  "kmsKeyId": "arn:aws:kms:us-east-1:123456789:key/..."
}
```

### Use SSH Config with SSM (ProxyCommand)

Add to `~/.ssh/config` to use regular `ssh` through SSM:

```
Host i-* mi-*
  ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"
  User ec2-user
  IdentityFile ~/.ssh/my-key.pem
```

Then just:

```bash
ssh i-0123456789abcdef0
```

---

## 5. Parameter Store

Parameter Store is a secure, hierarchical key-value store for configuration data and secrets. It integrates natively with other AWS services.

### Parameter Types

| Type | Description | Max Size | Encryption |
|---|---|---|---|
| `String` | Plain text value | 4 KB (Standard) / 8 KB (Advanced) | ❌ No |
| `StringList` | Comma-separated values | 4 KB / 8 KB | ❌ No |
| `SecureString` | Encrypted with KMS | 4 KB / 8 KB | ✅ Yes (KMS) |

### Standard vs Advanced Parameters

| Feature | Standard | Advanced |
|---|---|---|
| Max size | 4 KB | 8 KB |
| Parameter policies | ❌ No | ✅ Yes (TTL, notifications) |
| Cost | Free | $0.05 per parameter/month |
| Throughput | 40 TPS | 1,000 TPS |

### Hierarchical Naming (Recommended)

Organize parameters using a path structure:

```
/myapp/production/database/host
/myapp/production/database/port
/myapp/production/database/password    ← SecureString
/myapp/staging/database/host
/myapp/staging/database/password

/shared/certificates/wildcard-cert
/shared/api-keys/stripe
```

### CLI Examples

```bash
# Create a plain string parameter
aws ssm put-parameter \
  --name "/myapp/production/database/host" \
  --value "mydb.cluster.us-east-1.rds.amazonaws.com" \
  --type String

# Create a SecureString (encrypted with default SSM KMS key)
aws ssm put-parameter \
  --name "/myapp/production/database/password" \
  --value "sup3rs3cr3t!" \
  --type SecureString

# Create with a custom KMS key
aws ssm put-parameter \
  --name "/myapp/production/api-key" \
  --value "sk_live_abc123" \
  --type SecureString \
  --key-id "arn:aws:kms:us-east-1:123456789:key/my-key-id"

# Get a parameter (auto-decrypts SecureString)
aws ssm get-parameter \
  --name "/myapp/production/database/password" \
  --with-decryption \
  --query "Parameter.Value" \
  --output text

# Get all parameters in a path
aws ssm get-parameters-by-path \
  --path "/myapp/production/" \
  --recursive \
  --with-decryption

# Update a parameter
aws ssm put-parameter \
  --name "/myapp/production/database/password" \
  --value "newpassword" \
  --type SecureString \
  --overwrite

# Delete a parameter
aws ssm delete-parameter --name "/myapp/production/old-key"

# List parameters by path
aws ssm describe-parameters \
  --parameter-filters "Key=Path,Option=Recursive,Values=/myapp/"
```

### Parameter Versioning

Every `put-parameter` with `--overwrite` creates a new version. You can reference specific versions:

```bash
# Get version 3 of a parameter
aws ssm get-parameter --name "/myapp/production/database/password:3" --with-decryption

# Get latest (default)
aws ssm get-parameter --name "/myapp/production/database/password" --with-decryption
```

### Parameter Policies (Advanced Only)

Set a TTL (expiration) on a parameter with automatic notification via EventBridge:

```bash
aws ssm put-parameter \
  --name "/myapp/production/temp-token" \
  --value "abc123" \
  --type SecureString \
  --tier Advanced \
  --policies '[
    {
      "Type": "Expiration",
      "Version": "1.0",
      "Attributes": {
        "Timestamp": "2024-12-31T23:59:59.000Z"
      }
    },
    {
      "Type": "ExpirationNotification",
      "Version": "1.0",
      "Attributes": {
        "Before": "7",
        "Unit": "Days"
      }
    }
  ]'
```

### Using Parameter Store in Code

**Python (boto3):**

```python
import boto3

ssm = boto3.client('ssm', region_name='us-east-1')

def get_parameter(name: str, decrypt: bool = True) -> str:
    response = ssm.get_parameter(Name=name, WithDecryption=decrypt)
    return response['Parameter']['Value']

def get_parameters_by_path(path: str) -> dict:
    response = ssm.get_parameters_by_path(
        Path=path,
        Recursive=True,
        WithDecryption=True
    )
    return {p['Name']: p['Value'] for p in response['Parameters']}

# Usage
db_host = get_parameter('/myapp/production/database/host')
db_pass = get_parameter('/myapp/production/database/password')
all_config = get_parameters_by_path('/myapp/production/')
```

**Node.js:**

```javascript
import { SSMClient, GetParameterCommand, GetParametersByPathCommand } from "@aws-sdk/client-ssm";

const client = new SSMClient({ region: "us-east-1" });

async function getParameter(name) {
  const cmd = new GetParameterCommand({ Name: name, WithDecryption: true });
  const res = await client.send(cmd);
  return res.Parameter.Value;
}

async function getParametersByPath(path) {
  const cmd = new GetParametersByPathCommand({ Path: path, Recursive: true, WithDecryption: true });
  const res = await client.send(cmd);
  return Object.fromEntries(res.Parameters.map(p => [p.Name, p.Value]));
}
```

**In CloudFormation / CDK:**

```yaml
# CloudFormation — reference a parameter dynamically
MyDatabasePassword:
  Type: AWS::RDS::DBInstance
  Properties:
    MasterUserPassword: !Sub "{{resolve:ssm-secure:/myapp/production/database/password}}"
```

---

## 6. Secrets Manager vs Parameter Store

A common question — here's when to use each:

| Feature | Parameter Store | Secrets Manager |
|---|---|---|
| **Primary use** | Configuration + secrets | Secrets only |
| **Cost** | Free (Standard) | $0.40/secret/month |
| **Auto-rotation** | ❌ No (manual via Lambda) | ✅ Built-in (RDS, Redshift, etc.) |
| **Cross-account** | ❌ Limited | ✅ Yes (resource policies) |
| **Versioning** | ✅ Yes | ✅ Yes (with staging labels) |
| **KMS encryption** | ✅ Yes (SecureString) | ✅ Yes (always) |
| **Max size** | 8 KB (Advanced) | 64 KB |
| **Replication** | ❌ No | ✅ Multi-region |
| **JSON support** | ❌ String only | ✅ Structured JSON |

### Decision Guide

```
Need automatic rotation for RDS/Redshift?
  → Secrets Manager

Need cross-account secret sharing?
  → Secrets Manager

Just storing app config (non-secret)?
  → Parameter Store (String, free)

Storing secrets, cost-sensitive, no rotation needed?
  → Parameter Store (SecureString)

Large secrets (>8 KB) or JSON blobs?
  → Secrets Manager
```

---

## 7. Run Command

Run Command lets you remotely execute shell scripts or PowerShell on managed nodes without SSH access.

### Common SSM Documents

| Document | Description |
|---|---|
| `AWS-RunShellScript` | Run bash scripts on Linux |
| `AWS-RunPowerShellScript` | Run PowerShell on Windows |
| `AWS-RunAnsiblePlaybook` | Run Ansible playbooks |
| `AWS-ApplyChefRecipes` | Apply Chef recipes |
| `AWS-UpdateSSMAgent` | Update the SSM Agent |
| `AWS-ConfigureAWSPackage` | Install/uninstall software packages |

### CLI Examples

```bash
# Run a shell script on a single instance
aws ssm send-command \
  --instance-ids "i-0123456789abcdef0" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["df -h", "free -m", "uptime"]' \
  --output-s3-bucket-name "my-ssm-output" \
  --output-s3-key-prefix "run-command-output/"

# Run on all instances with a specific tag
aws ssm send-command \
  --targets "Key=tag:Environment,Values=production" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["sudo apt update && sudo apt upgrade -y"]'

# Check command status
aws ssm list-command-invocations \
  --command-id "abc12345-..." \
  --details

# Get command output
aws ssm get-command-invocation \
  --command-id "abc12345-..." \
  --instance-id "i-0123456789abcdef0"
```

### Rate Control (Safe Rollout)

```bash
aws ssm send-command \
  --targets "Key=tag:Environment,Values=production" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["sudo systemctl restart myapp"]' \
  --max-concurrency "20%"  \  # run on 20% of targets at a time
  --max-errors "5%"            # stop if >5% of targets fail
```

---

## 8. Patch Manager

Patch Manager automates the patching of managed nodes for OS and application updates.

### Key Concepts

```
Patch Baseline
  └── Defines which patches are approved/rejected
      (OS, severity, classification, age threshold)

Patch Group
  └── Tag-based grouping: tag key "Patch Group", value = group name
      e.g. "production-linux", "staging-windows"

Maintenance Window
  └── Defines when patching runs
      (cron schedule, duration, targets, tasks)
```

### Create a Patch Baseline

```bash
aws ssm create-patch-baseline \
  --name "ProductionLinuxBaseline" \
  --operating-system "AMAZON_LINUX_2" \
  --approval-rules '{
    "PatchRules": [
      {
        "PatchFilterGroup": {
          "PatchFilters": [
            {"Key": "SEVERITY", "Values": ["Critical","High"]},
            {"Key": "CLASSIFICATION", "Values": ["SecurityUpdates"]}
          ]
        },
        "ApproveAfterDays": 7,
        "EnableNonSecurity": false
      }
    ]
  }' \
  --description "Approve critical/high security patches after 7 days"
```

### Maintenance Window

```bash
# Create a maintenance window (Sunday 2 AM UTC, 4 hours)
aws ssm create-maintenance-window \
  --name "ProductionPatchWindow" \
  --schedule "cron(0 2 ? * SUN *)" \
  --duration 4 \
  --cutoff 1 \
  --allow-unassociated-targets false

# Register targets (by tag)
aws ssm register-target-with-maintenance-window \
  --window-id "mw-0abc123..." \
  --resource-type "INSTANCE" \
  --targets "Key=tag:PatchGroup,Values=production-linux"

# Register patching task
aws ssm register-task-with-maintenance-window \
  --window-id "mw-0abc123..." \
  --task-arn "AWS-RunPatchBaseline" \
  --service-role-arn "arn:aws:iam::123456789:role/MaintenanceWindowRole" \
  --task-type "RUN_COMMAND" \
  --targets "Key=WindowTargetIds,Values=<target-id>" \
  --task-invocation-parameters '{
    "RunCommand": {
      "Parameters": {"Operation": ["Install"]}
    }
  }'
```

### Scan Without Patching

```bash
# Scan only — report compliance without installing anything
aws ssm send-command \
  --targets "Key=tag:Environment,Values=production" \
  --document-name "AWS-RunPatchBaseline" \
  --parameters '{"Operation": ["Scan"]}'
```

---

## 9. State Manager

State Manager ensures managed nodes stay in a defined state by applying configurations on a schedule or at startup.

### Common Use Cases

- Ensure CloudWatch agent is always installed and running
- Enforce specific security configurations (CIS benchmark)
- Keep SSM Agent up to date
- Configure time sync (chrony/NTP)

### Create an Association

```bash
# Keep SSM Agent updated (runs every 14 days)
aws ssm create-association \
  --name "AWS-UpdateSSMAgent" \
  --targets "Key=instanceids,Values=*" \
  --schedule-expression "rate(14 days)" \
  --association-name "keep-ssm-agent-updated"

# Install CloudWatch Agent on all production instances
aws ssm create-association \
  --name "AWS-ConfigureAWSPackage" \
  --targets "Key=tag:Environment,Values=production" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}' \
  --schedule-expression "rate(30 days)" \
  --association-name "install-cloudwatch-agent"
```

---

## 10. Automation

SSM Automation enables runbooks — multi-step automated workflows for common operational tasks like AMI creation, instance remediation, and security patching.

### Common Built-in Runbooks

| Runbook | Description |
|---|---|
| `AWS-CreateImage` | Create an AMI from an EC2 instance |
| `AWS-RestartEC2Instance` | Restart with pre/post-checks |
| `AWS-StopEC2Instance` | Stop with snapshot option |
| `AWS-PatchInstanceWithRollback` | Patch with automatic rollback on failure |
| `AWS-SetupManagedInstance` | Configure an instance for SSM management |

### Execute an Automation Runbook

```bash
# Create an AMI from a running instance
aws ssm start-automation-execution \
  --document-name "AWS-CreateImage" \
  --parameters "InstanceId=i-0123456789abcdef0,ImageName=my-backup-$(date +%Y%m%d)"

# Check execution status
aws ssm get-automation-execution \
  --automation-execution-id "abc12345-..."
```

### Custom Runbook Example

```yaml
# custom-runbook.yaml
description: Stop instance, take snapshot, start instance
schemaVersion: "0.3"
assumeRole: "{{ AutomationAssumeRole }}"
parameters:
  InstanceId:
    type: String
    description: The EC2 instance ID

mainSteps:
  - name: StopInstance
    action: aws:changeInstanceState
    inputs:
      InstanceIds:
        - "{{ InstanceId }}"
      DesiredState: stopped

  - name: CreateSnapshot
    action: aws:executeAwsApi
    inputs:
      Service: ec2
      Api: CreateSnapshot
      VolumeId: "{{ getVolumeId.VolumeId }}"

  - name: StartInstance
    action: aws:changeInstanceState
    inputs:
      InstanceIds:
        - "{{ InstanceId }}"
      DesiredState: running
```

---

## 11. Inventory

SSM Inventory collects metadata about your managed nodes — software installed, network config, OS details, running services, etc.

```bash
# View inventory for an instance
aws ssm list-inventory-entries \
  --instance-id "i-0123456789abcdef0" \
  --type-name "AWS:Application"

# Query across all instances with Resource Data Sync → S3 → Athena
```

Inventory data can be synced to S3 and queried with Athena for fleet-wide visibility.

---

## 12. IAM & Permissions

### EC2 Instance Profile (Minimum for SSM)

Attach the AWS managed policy **`AmazonSSMManagedInstanceCore`** to the instance role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:DescribeAssociation",
        "ssm:GetDeployablePatchSnapshotForInstance",
        "ssm:GetDocument",
        "ssm:GetManifest",
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:ListAssociations",
        "ssm:ListInstanceAssociations",
        "ssm:PutInventory",
        "ssm:PutComplianceItems",
        "ssm:PutConfigurePackageResult",
        "ssm:UpdateAssociationStatus",
        "ssm:UpdateInstanceAssociationStatus",
        "ssm:UpdateInstanceInformation",
        "ssmmessages:CreateControlChannel",
        "ssmmessages:CreateDataChannel",
        "ssmmessages:OpenControlChannel",
        "ssmmessages:OpenDataChannel",
        "ec2messages:AcknowledgeMessage",
        "ec2messages:DeleteMessage",
        "ec2messages:FailMessage",
        "ec2messages:GetEndpoint",
        "ec2messages:GetMessages",
        "ec2messages:SendReply"
      ],
      "Resource": "*"
    }
  ]
}
```

### Parameter Store Access Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": "arn:aws:ssm:us-east-1:123456789:parameter/myapp/production/*"
    },
    {
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "arn:aws:kms:us-east-1:123456789:key/my-key-id"
    }
  ]
}
```

### Session Manager Access for Operators

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:StartSession",
        "ssm:TerminateSession",
        "ssm:ResumeSession",
        "ssm:DescribeSessions",
        "ssm:GetConnectionStatus"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": "ssm:StartSession",
      "Resource": "*",
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": ["203.0.113.0/24"]
        }
      }
    }
  ]
}
```

### Tag-Based Session Access (Least Privilege)

```json
{
  "Effect": "Allow",
  "Action": "ssm:StartSession",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringEquals": {
      "ssm:resourceTag/Environment": "${aws:PrincipalTag/AllowedEnv}"
    }
  }
}
```

---

## 13. SSM with EKS / Kubernetes

### Option 1 — Session Manager for Worker Node Access

Instead of SSHing into EKS worker nodes:

```bash
# Get worker node EC2 instance ID
kubectl get node ip-10-0-1-100.ec2.internal -o jsonpath='{.spec.providerID}' | cut -d'/' -f5

# Start SSM session to the node
aws ssm start-session --target i-0123456789abcdef0
```

### Option 2 — Parameter Store for Kubernetes Secrets (External Secrets Operator)

Use the **External Secrets Operator (ESO)** to sync SSM Parameter Store values into Kubernetes Secrets:

```yaml
# ExternalSecret resource
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: myapp-secrets
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-parameter-store
    kind: SecretStore
  target:
    name: myapp-secret           # name of the resulting k8s Secret
    creationPolicy: Owner
  data:
    - secretKey: DATABASE_URL    # key in k8s Secret
      remoteRef:
        key: /myapp/production/database/url   # SSM parameter name
    - secretKey: API_KEY
      remoteRef:
        key: /myapp/production/api-key
```

```yaml
# SecretStore (uses IRSA / Pod Identity for auth)
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-parameter-store
  namespace: production
spec:
  provider:
    aws:
      service: ParameterStore
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa   # SA with IRSA/Pod Identity
```

### Option 3 — Secrets Store CSI Driver

Mount SSM parameters directly as files into pods:

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: myapp-ssm-params
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "/myapp/production/database/password"
        objectType: "ssmparameter"
      - objectName: "/myapp/production/api-key"
        objectType: "ssmparameter"
```

```yaml
# Pod that mounts the secrets as files
volumes:
  - name: secrets-store
    csi:
      driver: secrets-store.csi.k8s.io
      readOnly: true
      volumeAttributes:
        secretProviderClass: myapp-ssm-params
```

---

## 14. Best Practices

### Parameter Store

- ✅ Use hierarchical naming: `/app/env/service/key`
- ✅ Use `SecureString` for any sensitive value
- ✅ Use a custom KMS CMK (not the default SSM key) for auditability
- ✅ Set up resource-based policies for cross-account access
- ✅ Enable CloudTrail to log all parameter access
- ❌ Don't store large blobs in Standard tier (4 KB limit)
- ❌ Don't put credentials in parameter names or descriptions

### Session Manager

- ✅ Enable session logging to S3 and CloudWatch
- ✅ Enable KMS encryption for session data
- ✅ Use tag-based IAM policies to restrict which instances users can access
- ✅ Set session idle timeout in preferences
- ❌ Don't disable SSH unless you've fully migrated — do it gradually
- ❌ Don't grant `ssm:StartSession` on `*` to all developers

### General Security

- ✅ Use the **principle of least privilege** for SSM IAM policies
- ✅ Apply `AmazonSSMManagedInstanceCore` as the baseline instance policy
- ✅ Use VPC endpoints for SSM in private subnets (no internet required)
- ✅ Enable AWS Config rule `ec2-instance-managed-by-systems-manager`
- ✅ Regularly audit managed nodes — remove stale registrations
- ✅ Tag everything: instance role, environment, patch group

---

## 15. CLI Cheatsheet

```bash
# ── Instances ─────────────────────────────────────────────────────────────
# List all managed instances
aws ssm describe-instance-information

# List online instances only
aws ssm describe-instance-information \
  --filters "Key=PingStatus,Values=Online"

# ── Sessions ──────────────────────────────────────────────────────────────
# Start a session
aws ssm start-session --target <instance-id>

# List active sessions
aws ssm describe-sessions --state Active

# Terminate a session
aws ssm terminate-session --session-id <session-id>

# Port forward (local 8080 → remote 80)
aws ssm start-session \
  --target <instance-id> \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["80"],"localPortNumber":["8080"]}'

# ── Parameter Store ───────────────────────────────────────────────────────
# Put a parameter
aws ssm put-parameter --name "/app/env/key" --value "value" --type SecureString

# Get a parameter
aws ssm get-parameter --name "/app/env/key" --with-decryption

# Get all under a path
aws ssm get-parameters-by-path --path "/app/env/" --recursive --with-decryption

# Delete a parameter
aws ssm delete-parameter --name "/app/env/key"

# ── Run Command ───────────────────────────────────────────────────────────
# Run a command on one instance
aws ssm send-command \
  --instance-ids "<instance-id>" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["echo hello"]'

# Get command output
aws ssm get-command-invocation \
  --command-id "<cmd-id>" \
  --instance-id "<instance-id>"

# ── Patch Manager ─────────────────────────────────────────────────────────
# Scan for missing patches
aws ssm send-command \
  --targets "Key=tag:Environment,Values=production" \
  --document-name "AWS-RunPatchBaseline" \
  --parameters '{"Operation":["Scan"]}'

# List patch compliance
aws ssm list-compliance-summaries --filters "Key=ComplianceType,Values=Patch"

# ── Automation ────────────────────────────────────────────────────────────
# Start an automation
aws ssm start-automation-execution \
  --document-name "AWS-RestartEC2Instance" \
  --parameters "InstanceId=<instance-id>"

# List automation executions
aws ssm describe-automation-executions \
  --filters "Key=DocumentNamePrefix,Values=AWS-"
```

---

*AWS Systems Manager documentation: https://docs.aws.amazon.com/systems-manager/*
