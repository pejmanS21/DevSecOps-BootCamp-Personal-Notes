# Terraform EKS Blueprints
> A comprehensive reference guide covering the `terraform-aws-eks` module, EKS Blueprints addons, syntax patterns, module structure, and production best practices.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Repository Landscape](#2-repository-landscape)
3. [Prerequisites & Setup](#3-prerequisites--setup)
4. [Core Module Syntax — `terraform-aws-eks`](#4-core-module-syntax----terraform-aws-eks)
5. [Node Groups & Fargate](#5-node-groups--fargate)
6. [EKS Blueprints Addons](#6-eks-blueprints-addons)
7. [Networking — VPC Pattern](#7-networking----vpc-pattern)
8. [IAM & IRSA](#8-iam--irsa)
9. [GitOps with ArgoCD](#9-gitops-with-argocd)
10. [Full Production Blueprint Example](#10-full-production-blueprint-example)
11. [Module Structure & Layout](#11-module-structure--layout)
12. [State Management](#12-state-management)
13. [Workspaces & Multi-Environment Pattern](#13-workspaces--multi-environment-pattern)
14. [Best Practices](#14-best-practices)
15. [Common Pitfalls](#15-common-pitfalls)
16. [CLI & Workflow Cheatsheet](#16-cli--workflow-cheatsheet)

---

## 1. Overview

**EKS Blueprints** is an open-source framework by AWS built on top of the community `terraform-aws-eks` module. It provides opinionated, production-ready patterns for provisioning EKS clusters with all the essential addons, integrations, and configurations pre-wired.

```
terraform-aws-eks-blueprints
│
├── terraform-aws-eks            ← Community core EKS module (by Anton Babenko)
│   └── Cluster, node groups, IRSA, auth
│
├── terraform-aws-eks-blueprints-addons
│   └── ArgoCD, Karpenter, AWS LB Controller, ExternalDNS,
│       Metrics Server, Kube-Proxy, CoreDNS, VPC CNI, ...
│
└── terraform-aws-vpc            ← VPC / subnet / NAT setup
```

### Why Use EKS Blueprints?

| Without Blueprints | With Blueprints |
|---|---|
| Wire every addon manually | Addons pre-configured and integrated |
| Manage IRSA per addon | IRSA roles auto-created per addon |
| Figure out ordering/dependencies | Dependencies handled internally |
| Duplicate config across envs | Reusable module composition |
| Inconsistent tagging / naming | Standardized conventions |

---

## 2. Repository Landscape

```
GitHub Organization: aws-ia
│
├── terraform-aws-eks-blueprints          # Main blueprints patterns
│   github.com/aws-ia/terraform-aws-eks-blueprints
│
├── terraform-aws-eks-blueprints-addons   # Addons module
│   github.com/aws-ia/terraform-aws-eks-blueprints-addons
│
└── Community core modules (used as dependencies)
    ├── terraform-aws-eks                 # registry.terraform.io/modules/terraform-aws-modules/eks/aws
    └── terraform-aws-vpc                 # registry.terraform.io/modules/terraform-aws-modules/vpc/aws
```

> **Key distinction:**
> - `terraform-aws-modules/eks/aws` — the core EKS resource module (node groups, cluster, auth)
> - `aws-ia/eks-blueprints-addons/aws` — the addons layer (Helm charts, IRSA, CRDs)

---

## 3. Prerequisites & Setup

### Required Tools

```bash
# Terraform >= 1.3
brew install terraform
terraform -version

# AWS CLI v2
brew install awscli
aws --version

# kubectl
brew install kubectl

# Helm (for local validation)
brew install helm

# eksctl (optional but useful)
brew install eksctl
```

### Provider Configuration

```hcl
# versions.tf
terraform {
  required_version = ">= 1.3.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = ">= 2.20"
    }
    helm = {
      source  = "hashicorp/helm"
      version = ">= 2.9"
    }
    kubectl = {
      source  = "alekc/kubectl"
      version = ">= 2.0"
    }
  }
}
```

```hcl
# providers.tf
provider "aws" {
  region = var.region

  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "terraform"
      Project     = var.project_name
    }
  }
}

# Kubernetes provider — dynamically configured from EKS output
provider "kubernetes" {
  host                   = module.eks.cluster_endpoint
  cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)

  exec {
    api_version = "client.authentication.k8s.io/v1beta1"
    command     = "aws"
    args        = ["eks", "get-token", "--cluster-name", module.eks.cluster_name]
  }
}

provider "helm" {
  kubernetes {
    host                   = module.eks.cluster_endpoint
    cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)

    exec {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args        = ["eks", "get-token", "--cluster-name", module.eks.cluster_name]
    }
  }
}
```

---

## 4. Core Module Syntax — `terraform-aws-eks`

### Minimal Cluster

```hcl
# main.tf
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "${var.project_name}-${var.environment}"
  cluster_version = "1.30"

  # Networking
  vpc_id                   = module.vpc.vpc_id
  subnet_ids               = module.vpc.private_subnets
  control_plane_subnet_ids = module.vpc.intra_subnets  # optional, for control plane ENIs

  # Access
  cluster_endpoint_public_access  = true
  cluster_endpoint_private_access = true

  # Add current caller as cluster admin
  enable_cluster_creator_admin_permissions = true

  # OIDC Provider (required for IRSA)
  enable_irsa = true

  tags = local.tags
}
```

### Cluster Endpoint Access Options

```hcl
# Public + Private (recommended for most teams)
cluster_endpoint_public_access       = true
cluster_endpoint_private_access      = true
cluster_endpoint_public_access_cidrs = ["YOUR_OFFICE_IP/32", "CICD_IP/32"]  # restrict public

# Private only (maximum security — requires VPN/bastion or VPC endpoints)
cluster_endpoint_public_access  = false
cluster_endpoint_private_access = true

# Public only (dev/test only — never production)
cluster_endpoint_public_access  = true
cluster_endpoint_private_access = false
```

### Cluster Add-ons (EKS Managed)

```hcl
module "eks" {
  # ...

  cluster_addons = {
    coredns = {
      most_recent = true
      configuration_values = jsonencode({
        replicaCount = 3
        resources = {
          requests = { cpu = "100m", memory = "70Mi" }
          limits   = { cpu = "100m", memory = "170Mi" }
        }
      })
    }

    kube-proxy = {
      most_recent = true
    }

    vpc-cni = {
      most_recent              = true
      before_compute           = true   # must be installed before node groups
      service_account_role_arn = module.vpc_cni_irsa.iam_role_arn
      configuration_values = jsonencode({
        env = {
          ENABLE_PREFIX_DELEGATION = "true"     # more IPs per node
          WARM_PREFIX_TARGET       = "1"
        }
      })
    }

    aws-ebs-csi-driver = {
      most_recent              = true
      service_account_role_arn = module.ebs_csi_irsa.iam_role_arn
    }

    aws-efs-csi-driver = {
      most_recent              = true
      service_account_role_arn = module.efs_csi_irsa.iam_role_arn
    }

    eks-pod-identity-agent = {
      most_recent = true
    }
  }
}
```

### Access Entries (Modern Auth — replaces aws-auth ConfigMap)

```hcl
module "eks" {
  # ...

  access_entries = {
    # IAM Role → cluster-admin
    cluster_admin = {
      principal_arn = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/ClusterAdminRole"
      policy_associations = {
        cluster_admin = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
          access_scope = {
            type = "cluster"
          }
        }
      }
    }

    # IAM Role → namespace-scoped edit
    dev_team = {
      principal_arn = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/DevTeamRole"
      policy_associations = {
        edit = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy"
          access_scope = {
            type       = "namespace"
            namespaces = ["development", "staging"]
          }
        }
      }
    }

    # CI/CD pipeline role
    cicd = {
      principal_arn = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/CICDRole"
      policy_associations = {
        view = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy"
          access_scope = {
            type = "cluster"
          }
        }
      }
    }
  }
}
```

---

## 5. Node Groups & Fargate

### Managed Node Groups

```hcl
module "eks" {
  # ...

  eks_managed_node_groups = {

    # General purpose nodes
    general = {
      name            = "general"
      instance_types  = ["m5.xlarge", "m5a.xlarge", "m6i.xlarge"]  # multiple = fallback
      capacity_type   = "ON_DEMAND"

      min_size     = 2
      max_size     = 10
      desired_size = 3

      ami_type       = "AL2_x86_64"        # AL2_ARM_64 for Graviton
      disk_size      = 50                  # GB

      labels = {
        role        = "general"
        environment = var.environment
      }

      taints = []

      update_config = {
        max_unavailable_percentage = 33    # rolling update — max 33% unavailable
      }

      tags = local.tags
    }

    # Spot instances for batch / fault-tolerant workloads
    spot = {
      name           = "spot"
      instance_types = ["m5.2xlarge", "m5a.2xlarge", "m6i.2xlarge", "m5d.2xlarge"]
      capacity_type  = "SPOT"

      min_size     = 0
      max_size     = 20
      desired_size = 2

      labels = {
        role            = "spot"
        "spot-instance"  = "true"
      }

      taints = [
        {
          key    = "spot"
          value  = "true"
          effect = "NO_SCHEDULE"
        }
      ]

      tags = merge(local.tags, {
        "k8s.io/cluster-autoscaler/enabled"                       = "true"
        "k8s.io/cluster-autoscaler/${local.cluster_name}"         = "owned"
      })
    }

    # Graviton (ARM) for cost savings
    graviton = {
      name           = "graviton"
      instance_types = ["m6g.xlarge", "m6gd.xlarge"]
      capacity_type  = "ON_DEMAND"
      ami_type       = "AL2_ARM_64"

      min_size     = 0
      max_size     = 10
      desired_size = 2

      labels = {
        role = "graviton"
        arch = "arm64"
      }

      tags = local.tags
    }
  }
}
```

### Custom Launch Template

```hcl
eks_managed_node_groups = {
  custom = {
    instance_types = ["m5.xlarge"]
    min_size       = 2
    max_size       = 8
    desired_size   = 3

    # Custom user data (runs on top of EKS bootstrap)
    pre_bootstrap_user_data = <<-EOT
      #!/bin/bash
      # Mount ephemeral NVMe SSD
      mkfs.xfs /dev/nvme1n1
      mkdir -p /data
      mount /dev/nvme1n1 /data
      echo "/dev/nvme1n1 /data xfs defaults 0 0" >> /etc/fstab
    EOT

    # Override block device (root volume)
    block_device_mappings = {
      xvda = {
        device_name = "/dev/xvda"
        ebs = {
          volume_size           = 100
          volume_type           = "gp3"
          iops                  = 3000
          throughput            = 125
          encrypted             = true
          kms_key_id            = aws_kms_key.ebs.arn
          delete_on_termination = true
        }
      }
    }
  }
}
```

### Fargate Profiles

```hcl
module "eks" {
  # ...

  fargate_profiles = {
    # Run specific namespaces on Fargate
    kube_system = {
      name = "kube-system"
      selectors = [
        { namespace = "kube-system" }
      ]
      tags = local.tags
    }

    # Match by namespace + label
    app_serverless = {
      name = "app-serverless"
      selectors = [
        {
          namespace = "production"
          labels = {
            fargate = "true"
          }
        }
      ]
      tags = local.tags
    }
  }
}
```

---

## 6. EKS Blueprints Addons

The `terraform-aws-eks-blueprints-addons` module is the recommended way to install and manage cluster addons as Helm charts with IRSA pre-wired.

```hcl
module "eks_blueprints_addons" {
  source  = "aws-ia/eks-blueprints-addons/aws"
  version = "~> 1.0"

  cluster_name      = module.eks.cluster_name
  cluster_endpoint  = module.eks.cluster_endpoint
  cluster_version   = module.eks.cluster_version
  oidc_provider_arn = module.eks.oidc_provider_arn

  # ── AWS Load Balancer Controller ────────────────────────────────────────
  enable_aws_load_balancer_controller = true
  aws_load_balancer_controller = {
    chart_version = "1.8.1"
    set = [
      { name = "replicaCount", value = "2" },
      { name = "enableShield", value = "false" },
      { name = "enableWaf",    value = "false" },
    ]
  }

  # ── External DNS ─────────────────────────────────────────────────────────
  enable_external_dns = true
  external_dns = {
    chart_version = "1.14.4"
    set = [
      { name = "domainFilters[0]", value = "example.com" },
      { name = "policy",           value = "sync" },
    ]
  }
  external_dns_route53_zone_arns = [
    "arn:aws:route53:::hostedzone/XXXXXX"
  ]

  # ── External Secrets Operator ─────────────────────────────────────────
  enable_external_secrets = true
  external_secrets = {
    chart_version = "0.10.0"
  }

  # ── Karpenter (node autoscaling) ─────────────────────────────────────
  enable_karpenter = true
  karpenter = {
    chart_version = "0.37.0"
    set = [
      { name = "settings.clusterName",     value = module.eks.cluster_name },
      { name = "settings.interruptionQueue", value = module.karpenter.queue_name },
    ]
  }

  # ── Cluster Autoscaler (alternative to Karpenter) ────────────────────
  # enable_cluster_autoscaler = true

  # ── Metrics Server ────────────────────────────────────────────────────
  enable_metrics_server = true
  metrics_server = {
    chart_version = "3.12.1"
  }

  # ── Kube State Metrics ────────────────────────────────────────────────
  enable_kube_state_metrics = true

  # ── AWS Node Termination Handler (for Spot) ───────────────────────────
  enable_aws_node_termination_handler = true

  # ── Argo CD ───────────────────────────────────────────────────────────
  enable_argocd = true
  argocd = {
    chart_version = "7.3.11"
    values = [
      file("${path.module}/helm-values/argocd.yaml")
    ]
  }

  # ── Cert Manager ─────────────────────────────────────────────────────
  enable_cert_manager = true
  cert_manager = {
    chart_version = "v1.15.0"
    set = [
      { name = "installCRDs", value = "true" }
    ]
  }

  # ── Velero (backup) ───────────────────────────────────────────────────
  enable_velero = true
  velero = {
    chart_version = "7.1.4"
    s3_backup_location = "s3://my-cluster-velero-backups/cluster"
  }

  tags = local.tags
}
```

### Addon Helm Values via Files

Keep complex Helm values in separate YAML files for clarity:

```
terraform/
├── main.tf
├── addons.tf
└── helm-values/
    ├── argocd.yaml
    ├── karpenter.yaml
    └── aws-load-balancer-controller.yaml
```

```yaml
# helm-values/argocd.yaml
server:
  replicas: 2
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5

repoServer:
  replicas: 2

applicationSet:
  replicas: 2

configs:
  params:
    server.insecure: true   # terminate TLS at ALB
  cm:
    resource.customizations: |
      argoproj.io/Application:
        health.lua: |
          hs = {}
          hs.status = "Progressing"
          hs.message = ""
          if obj.status ~= nil then
            if obj.status.health ~= nil then
              hs.status = obj.status.health.status
              hs.message = obj.status.health.message
            end
          end
          return hs
```

---

## 7. Networking — VPC Pattern

Always provision the VPC separately from EKS so they can have independent lifecycles.

```hcl
# vpc.tf
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "${var.project_name}-${var.environment}"
  cidr = var.vpc_cidr   # e.g. "10.0.0.0/16"

  azs = slice(data.aws_availability_zones.available.names, 0, 3)

  # Private subnets — for worker nodes (no direct internet)
  private_subnets = [
    cidrsubnet(var.vpc_cidr, 4, 0),   # 10.0.0.0/20
    cidrsubnet(var.vpc_cidr, 4, 1),   # 10.0.16.0/20
    cidrsubnet(var.vpc_cidr, 4, 2),   # 10.0.32.0/20
  ]

  # Public subnets — for ALBs / NAT gateways
  public_subnets = [
    cidrsubnet(var.vpc_cidr, 8, 48),  # 10.0.48.0/24
    cidrsubnet(var.vpc_cidr, 8, 49),  # 10.0.49.0/24
    cidrsubnet(var.vpc_cidr, 8, 50),  # 10.0.50.0/24
  ]

  # Intra subnets — for control plane ENIs (no route to internet)
  intra_subnets = [
    cidrsubnet(var.vpc_cidr, 8, 52),  # 10.0.52.0/24
    cidrsubnet(var.vpc_cidr, 8, 53),  # 10.0.53.0/24
    cidrsubnet(var.vpc_cidr, 8, 54),  # 10.0.54.0/24
  ]

  enable_nat_gateway     = true
  single_nat_gateway     = var.environment != "production"  # HA NAT in prod
  enable_dns_hostnames   = true
  enable_dns_support     = true

  # Required tags for AWS Load Balancer Controller
  public_subnet_tags = {
    "kubernetes.io/role/elb"                    = "1"
    "kubernetes.io/cluster/${local.cluster_name}" = "shared"
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb"           = "1"
    "kubernetes.io/cluster/${local.cluster_name}" = "shared"
    "karpenter.sh/discovery"                    = local.cluster_name
  }

  tags = local.tags
}
```

### VPC Endpoints for Private Clusters

```hcl
# vpc-endpoints.tf
module "vpc_endpoints" {
  source  = "terraform-aws-modules/vpc/aws//modules/vpc-endpoints"
  version = "~> 5.0"

  vpc_id = module.vpc.vpc_id

  endpoints = {
    # SSM — no internet needed for Session Manager
    ssm = {
      service             = "ssm"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }
    ssmmessages = {
      service             = "ssmmessages"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }
    ec2messages = {
      service             = "ec2messages"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }

    # ECR — pull images without NAT
    ecr_api = {
      service             = "ecr.api"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }
    ecr_dkr = {
      service             = "ecr.dkr"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }

    # S3 — Gateway endpoint (free)
    s3 = {
      service         = "s3"
      service_type    = "Gateway"
      route_table_ids = module.vpc.private_route_table_ids
    }

    # STS — for IRSA token validation
    sts = {
      service             = "sts"
      subnet_ids          = module.vpc.private_subnets
      private_dns_enabled = true
      security_group_ids  = [aws_security_group.vpc_endpoints.id]
    }
  }

  tags = local.tags
}
```

---

## 8. IAM & IRSA

IRSA (IAM Roles for Service Accounts) lets pods assume IAM roles without node-level credentials. Every addon that calls AWS APIs needs its own IRSA role.

### IRSA Role Pattern

```hcl
# irsa.tf

# EBS CSI Driver
module "ebs_csi_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"

  role_name             = "${local.cluster_name}-ebs-csi"
  attach_ebs_csi_policy = true

  oidc_providers = {
    main = {
      provider_arn               = module.eks.oidc_provider_arn
      namespace_service_accounts = ["kube-system:ebs-csi-controller-sa"]
    }
  }

  tags = local.tags
}

# VPC CNI
module "vpc_cni_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"

  role_name              = "${local.cluster_name}-vpc-cni"
  attach_vpc_cni_policy  = true
  vpc_cni_enable_ipv4    = true

  oidc_providers = {
    main = {
      provider_arn               = module.eks.oidc_provider_arn
      namespace_service_accounts = ["kube-system:aws-node"]
    }
  }

  tags = local.tags
}

# Custom app role (read S3 + DynamoDB)
module "app_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"

  role_name = "${local.cluster_name}-myapp"

  role_policy_arns = {
    app_policy = aws_iam_policy.myapp.arn
  }

  oidc_providers = {
    main = {
      provider_arn               = module.eks.oidc_provider_arn
      namespace_service_accounts = ["production:myapp-sa"]
    }
  }

  tags = local.tags
}

resource "aws_iam_policy" "myapp" {
  name        = "${local.cluster_name}-myapp-policy"
  description = "Policy for myapp pods"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:PutObject"]
        Resource = "arn:aws:s3:::my-app-bucket/*"
      },
      {
        Effect   = "Allow"
        Action   = ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:Query"]
        Resource = aws_dynamodb_table.myapp.arn
      },
      {
        Effect   = "Allow"
        Action   = ["ssm:GetParameter", "ssm:GetParametersByPath"]
        Resource = "arn:aws:ssm:${var.region}:${data.aws_caller_identity.current.account_id}:parameter/myapp/${var.environment}/*"
      }
    ]
  })
}
```

### Annotating Service Accounts

```hcl
# k8s-serviceaccounts.tf
resource "kubernetes_service_account" "myapp" {
  metadata {
    name      = "myapp-sa"
    namespace = "production"
    annotations = {
      "eks.amazonaws.com/role-arn" = module.app_irsa.iam_role_arn
    }
    labels = {
      "app.kubernetes.io/managed-by" = "terraform"
    }
  }
}
```

---

## 9. GitOps with ArgoCD

EKS Blueprints has first-class ArgoCD support. The recommended pattern is to use ArgoCD to manage all post-cluster resources (namespaces, apps, other Helm charts) while Terraform only provisions the cluster and core addons.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Responsibility Split                          │
│                                                                 │
│  Terraform                        ArgoCD                        │
│  ─────────────────                ──────────────────────────    │
│  VPC & Networking                 Application deployments       │
│  EKS Cluster                      Namespace configs             │
│  Node Groups                      RBAC (k8s level)              │
│  Core Addons (LBC, Karpenter)     App-level Helm charts         │
│  IAM / IRSA roles                 ConfigMaps / Secrets          │
│  KMS Keys                         HPA / PDB / NetworkPolicy     │
│  Route53 Hosted Zones             ApplicationSets               │
└─────────────────────────────────────────────────────────────────┘
```

### Bootstrap ArgoCD via Terraform

```hcl
# argocd.tf
module "eks_blueprints_addons" {
  # ...

  enable_argocd = true
  argocd = {
    chart_version = "7.3.11"
    namespace     = "argocd"
    values = [templatefile("${path.module}/helm-values/argocd.yaml", {
      cluster_name = module.eks.cluster_name
      environment  = var.environment
    })]
  }
}

# Bootstrap App-of-Apps pattern
resource "kubectl_manifest" "argocd_app_of_apps" {
  depends_on = [module.eks_blueprints_addons]

  yaml_body = templatefile("${path.module}/argocd/app-of-apps.yaml", {
    repo_url        = var.gitops_repo_url
    target_revision = var.environment == "production" ? "main" : var.environment
    cluster_name    = module.eks.cluster_name
    environment     = var.environment
  })
}
```

```yaml
# argocd/app-of-apps.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-of-apps
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: ${repo_url}
    targetRevision: ${target_revision}
    path: clusters/${cluster_name}/apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## 10. Full Production Blueprint Example

A complete, production-grade EKS Blueprint structure:

```hcl
# locals.tf
locals {
  cluster_name = "${var.project_name}-${var.environment}"
  region       = var.region

  tags = {
    Environment = var.environment
    Project     = var.project_name
    ManagedBy   = "terraform"
    Owner       = "platform-team"
  }
}

# data.tf
data "aws_availability_zones" "available" {}
data "aws_caller_identity" "current" {}
data "aws_partition" "current" {}

# kms.tf — Envelope encryption for secrets and volumes
resource "aws_kms_key" "eks" {
  description             = "EKS Cluster encryption key — ${local.cluster_name}"
  deletion_window_in_days = 7
  enable_key_rotation     = true
  tags                    = local.tags
}

resource "aws_kms_alias" "eks" {
  name          = "alias/${local.cluster_name}"
  target_key_id = aws_kms_key.eks.key_id
}

# main.tf — EKS Cluster
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = local.cluster_name
  cluster_version = var.cluster_version

  vpc_id                   = module.vpc.vpc_id
  subnet_ids               = module.vpc.private_subnets
  control_plane_subnet_ids = module.vpc.intra_subnets

  # Encryption
  cluster_encryption_config = {
    resources        = ["secrets"]
    provider_key_arn = aws_kms_key.eks.arn
  }

  # Access
  cluster_endpoint_public_access       = true
  cluster_endpoint_public_access_cidrs = var.allowed_cidrs
  cluster_endpoint_private_access      = true
  enable_cluster_creator_admin_permissions = true

  # IRSA
  enable_irsa = true

  # EKS Managed Addons
  cluster_addons = {
    coredns                = { most_recent = true }
    kube-proxy             = { most_recent = true }
    vpc-cni                = {
      most_recent              = true
      before_compute           = true
      service_account_role_arn = module.vpc_cni_irsa.iam_role_arn
    }
    aws-ebs-csi-driver     = {
      most_recent              = true
      service_account_role_arn = module.ebs_csi_irsa.iam_role_arn
    }
    eks-pod-identity-agent = { most_recent = true }
  }

  # Node Groups
  eks_managed_node_groups = {
    system = {
      instance_types = ["m5.large"]
      capacity_type  = "ON_DEMAND"
      min_size       = 2
      max_size       = 4
      desired_size   = 2
      labels = { role = "system" }
      taints = [{
        key    = "CriticalAddonsOnly"
        value  = "true"
        effect = "NO_SCHEDULE"
      }]
      tags = merge(local.tags, { NodeGroup = "system" })
    }

    app = {
      instance_types = ["m5.xlarge", "m5a.xlarge", "m6i.xlarge"]
      capacity_type  = "ON_DEMAND"
      min_size       = 2
      max_size       = 20
      desired_size   = 3
      labels = { role = "app" }
      tags = merge(local.tags, {
        NodeGroup                                 = "app"
        "k8s.io/cluster-autoscaler/enabled"       = "true"
        "k8s.io/cluster-autoscaler/${local.cluster_name}" = "owned"
      })
    }

    spot = {
      instance_types = ["m5.2xlarge", "m5a.2xlarge", "m6i.2xlarge"]
      capacity_type  = "SPOT"
      min_size       = 0
      max_size       = 30
      desired_size   = 2
      labels = { role = "spot" }
      taints = [{ key = "spot", value = "true", effect = "NO_SCHEDULE" }]
      tags = merge(local.tags, { NodeGroup = "spot" })
    }
  }

  access_entries = {
    cluster_admin = {
      principal_arn = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/ClusterAdminRole"
      policy_associations = {
        admin = {
          policy_arn   = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
          access_scope = { type = "cluster" }
        }
      }
    }
  }

  tags = local.tags
}

# addons.tf
module "eks_blueprints_addons" {
  source  = "aws-ia/eks-blueprints-addons/aws"
  version = "~> 1.0"

  cluster_name      = module.eks.cluster_name
  cluster_endpoint  = module.eks.cluster_endpoint
  cluster_version   = module.eks.cluster_version
  oidc_provider_arn = module.eks.oidc_provider_arn

  enable_aws_load_balancer_controller = true
  enable_external_dns                 = true
  enable_external_secrets             = true
  enable_karpenter                    = true
  enable_metrics_server               = true
  enable_cert_manager                 = true
  enable_argocd                       = true

  external_dns_route53_zone_arns = [data.aws_route53_zone.main.arn]

  argocd = {
    chart_version = "7.3.11"
    values        = [file("${path.module}/helm-values/argocd.yaml")]
  }

  tags = local.tags
}
```

---

## 11. Module Structure & Layout

### Recommended Directory Structure

```
infrastructure/
│
├── modules/                          # Reusable internal modules
│   ├── eks-cluster/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   ├── eks-addons/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── networking/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── environments/
│   ├── production/
│   │   ├── main.tf                   # calls modules
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── terraform.tfvars          # env-specific values
│   │   ├── backend.tf                # S3 remote state
│   │   └── helm-values/
│   │       ├── argocd.yaml
│   │       └── karpenter.yaml
│   │
│   └── staging/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── backend.tf
│
└── shared/
    ├── route53.tf                    # Shared DNS zones
    ├── ecr.tf                        # Shared container registry
    └── iam-roles.tf                  # Cross-cluster IAM roles
```

### Standard Variables

```hcl
# variables.tf
variable "project_name" {
  description = "Project name used for resource naming"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  validation {
    condition     = contains(["development", "staging", "production"], var.environment)
    error_message = "Environment must be development, staging, or production."
  }
}

variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "cluster_version" {
  description = "Kubernetes version"
  type        = string
  default     = "1.30"
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "allowed_cidrs" {
  description = "CIDRs allowed to reach the public API endpoint"
  type        = list(string)
  default     = ["0.0.0.0/0"]
}

variable "gitops_repo_url" {
  description = "Git repository URL for ArgoCD App-of-Apps"
  type        = string
}
```

### Standard Outputs

```hcl
# outputs.tf
output "cluster_name" {
  description = "EKS cluster name"
  value       = module.eks.cluster_name
}

output "cluster_endpoint" {
  description = "EKS cluster endpoint"
  value       = module.eks.cluster_endpoint
  sensitive   = true
}

output "cluster_certificate_authority_data" {
  description = "Cluster CA data"
  value       = module.eks.cluster_certificate_authority_data
  sensitive   = true
}

output "oidc_provider_arn" {
  description = "OIDC provider ARN for IRSA"
  value       = module.eks.oidc_provider_arn
}

output "configure_kubectl" {
  description = "Command to configure kubectl"
  value       = "aws eks update-kubeconfig --region ${var.region} --name ${module.eks.cluster_name}"
}

output "vpc_id" {
  description = "VPC ID"
  value       = module.vpc.vpc_id
}
```

---

## 12. State Management

### S3 Remote State (Standard)

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state"
    key            = "eks/${var.environment}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:123456789:key/..."
    dynamodb_table = "terraform-state-lock"
  }
}
```

```hcl
# State locking DynamoDB table (provision once)
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = local.tags
}
```

### State Isolation Per Layer

Split state files to reduce blast radius and plan time:

```
state/
├── networking/terraform.tfstate        # VPC — rarely changes
├── eks-cluster/terraform.tfstate       # EKS control plane
├── eks-addons/terraform.tfstate        # Helm addons
└── apps/terraform.tfstate              # Application resources
```

Use `terraform_remote_state` to pass outputs between layers:

```hcl
# In eks-cluster layer, read VPC outputs
data "terraform_remote_state" "networking" {
  backend = "s3"
  config = {
    bucket = "my-company-terraform-state"
    key    = "networking/${var.environment}/terraform.tfstate"
    region = "us-east-1"
  }
}

module "eks" {
  # ...
  vpc_id     = data.terraform_remote_state.networking.outputs.vpc_id
  subnet_ids = data.terraform_remote_state.networking.outputs.private_subnets
}
```

---

## 13. Workspaces & Multi-Environment Pattern

### Option A — Directory-Per-Environment (Recommended)

```bash
environments/production/   → separate tfvars, separate state key
environments/staging/      → separate tfvars, separate state key
```

Clear separation, no risk of accidentally applying to wrong env.

### Option B — Terraform Workspaces

```bash
# Create workspaces
terraform workspace new staging
terraform workspace new production

# Switch
terraform workspace select production

# Use in code
locals {
  is_production = terraform.workspace == "production"

  node_group_sizes = {
    staging    = { min = 1, max = 5,  desired = 2 }
    production = { min = 3, max = 30, desired = 6 }
  }

  sizes = local.node_group_sizes[terraform.workspace]
}
```

### Tfvars Per Environment

```hcl
# environments/production/terraform.tfvars
project_name    = "myplatform"
environment     = "production"
region          = "us-east-1"
cluster_version = "1.30"
vpc_cidr        = "10.0.0.0/16"
allowed_cidrs   = ["203.0.113.0/24"]   # office only
gitops_repo_url = "git@github.com:myorg/gitops.git"

# environments/staging/terraform.tfvars
project_name    = "myplatform"
environment     = "staging"
region          = "us-east-1"
cluster_version = "1.30"
vpc_cidr        = "10.1.0.0/16"
allowed_cidrs   = ["0.0.0.0/0"]
gitops_repo_url = "git@github.com:myorg/gitops.git"
```

---

## 14. Best Practices

### Cluster Design

- ✅ **Separate node groups by role** — system (tainted), app, spot — never mix workloads on the same nodes as core addons
- ✅ **Use multiple instance types** per node group for better Spot availability
- ✅ **Enable prefix delegation** on VPC CNI to maximize pod density per node
- ✅ **Graviton / ARM nodes** for cost savings on stateless, containerized workloads
- ✅ **Pin Kubernetes version** in Terraform — never use `latest`; test upgrades in staging first
- ✅ **Use intra subnets** for control plane ENIs — isolated from application traffic

### Security

- ✅ **Enable KMS envelope encryption** for Kubernetes secrets
- ✅ **Restrict public API endpoint** to known CIDRs (VPN, office, CI/CD)
- ✅ **Use Access Entry API** instead of manually editing `aws-auth` ConfigMap
- ✅ **IRSA per addon** — never share IAM roles between components
- ✅ **Rotate KMS keys** — enable `enable_key_rotation = true`
- ✅ **Enable EKS control plane logs** — api, audit, authenticator, controllerManager, scheduler
- ❌ **Never use `cluster-admin`** for day-to-day access — use scoped policies

```hcl
# Enable all control plane logs
cluster_enabled_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]
```

### Addons

- ✅ **Use `most_recent = true`** for EKS managed addons in non-production; pin versions in production
- ✅ **`before_compute = true`** on vpc-cni so IP addressing is ready before nodes join
- ✅ **Prefer EKS managed addons** over self-managed Helm for CoreDNS, kube-proxy, vpc-cni, ebs-csi
- ✅ **Use Karpenter over Cluster Autoscaler** for new clusters — faster, more flexible
- ✅ **Deploy AWS LBC with 2+ replicas** — it's in the critical path for all ingress

### Terraform Hygiene

- ✅ **Split state by layer** — networking, cluster, addons, apps
- ✅ **Use `terraform plan -out=plan.tfplan`** and review before apply, especially for cluster upgrades
- ✅ **Lock provider versions** — use `~>` not `>=` for minor version ranges
- ✅ **Use `lifecycle { prevent_destroy = true }`** on the EKS cluster and VPC in production
- ✅ **Run `terraform fmt` and `terraform validate`** in CI before merge
- ✅ **Use Checkov or tfsec** for security scanning of Terraform code

```hcl
# Protect critical resources
resource "aws_kms_key" "eks" {
  # ...
  lifecycle {
    prevent_destroy = true
  }
}

module "eks" {
  # ...
}

# Add to a separate resource for the module output
resource "null_resource" "eks_protect" {
  lifecycle {
    prevent_destroy = true
  }
}
```

### Upgrade Strategy

```
1. Check AWS EKS version support calendar
2. Upgrade addons to latest compatible version first
3. Update cluster_version in staging → apply → validate
4. Run sonobuoy conformance tests in staging
5. Update production → apply with maintenance window
6. Node groups: update AMI via rolling update (max_unavailable = 1)
7. Drain and cordon nodes manually if needed before AMI update
```

---

## 15. Common Pitfalls

### Ordering Issues

```hcl
# ❌ Pitfall: VPC CNI not ready before nodes
cluster_addons = {
  vpc-cni = {
    most_recent = true
    # Missing: before_compute = true
  }
}

# ✅ Fix
cluster_addons = {
  vpc-cni = {
    most_recent    = true
    before_compute = true   # installs before any node group
  }
}
```

### Provider Deadlock

```hcl
# ❌ Pitfall: kubernetes/helm providers initialized before EKS exists
# This causes "no such host" on first apply

# ✅ Fix: Use -target on first apply
terraform apply -target=module.vpc
terraform apply -target=module.eks
terraform apply   # all addons
```

### aws-auth vs Access Entries

```hcl
# ❌ Don't mix both — pick one approach per cluster
# Using both causes conflicts

# ✅ Use Access Entry API (>= EKS 1.30, module >= 20.x)
access_entries = { ... }

# ✅ Or legacy aws-auth (for older clusters)
aws_auth_roles = [ ... ]
```

### Node Group Replacement

```hcl
# ❌ Changing these forces full node group replacement (disruption!)
# instance_types, ami_type, disk_size

# ✅ Use update_config for rolling updates
update_config = {
  max_unavailable_percentage = 25
}

# ✅ For breaking changes, create new node group first, drain old, delete old
```

### Security Group Rules

```hcl
# EKS module creates security groups automatically
# Adding additional rules via the module:
node_security_group_additional_rules = {
  ingress_self_all = {
    description = "Node to node all traffic"
    protocol    = "-1"
    from_port   = 0
    to_port     = 0
    type        = "ingress"
    self        = true
  }
  egress_all = {
    description      = "Node all egress"
    protocol         = "-1"
    from_port        = 0
    to_port          = 0
    type             = "egress"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }
}
```

---

## 16. CLI & Workflow Cheatsheet

```bash
# ── Setup ─────────────────────────────────────────────────────────────────
# Initialize (download providers + modules)
terraform init

# Initialize with backend reconfiguration
terraform init -reconfigure

# Upgrade providers/modules
terraform init -upgrade

# ── Plan & Apply ──────────────────────────────────────────────────────────
# Plan with output file
terraform plan -var-file=terraform.tfvars -out=plan.tfplan

# Apply saved plan
terraform apply plan.tfplan

# Target a specific resource (first-apply ordering)
terraform apply -target=module.vpc
terraform apply -target=module.eks

# Auto-approve (CI/CD only)
terraform apply -auto-approve -var-file=terraform.tfvars

# ── Inspect ───────────────────────────────────────────────────────────────
# Show all resources in state
terraform state list

# Show specific resource details
terraform state show module.eks.aws_eks_cluster.this[0]

# Output values
terraform output configure_kubectl
terraform output -json

# ── State Operations ──────────────────────────────────────────────────────
# Move a resource (after module refactor)
terraform state mv module.eks_old.aws_eks_cluster.this module.eks.aws_eks_cluster.this

# Remove from state (without destroying — dangerous!)
terraform state rm module.eks.aws_eks_cluster.this

# Import existing resource
terraform import module.eks.aws_eks_cluster.this[0] my-cluster-name

# ── Destroy ───────────────────────────────────────────────────────────────
# Destroy specific resource
terraform destroy -target=module.eks_blueprints_addons

# Full destroy (careful in production!)
terraform destroy -var-file=terraform.tfvars

# ── kubectl (after apply) ─────────────────────────────────────────────────
# Configure kubeconfig
aws eks update-kubeconfig --region us-east-1 --name myplatform-production

# Verify access
kubectl get nodes
kubectl get pods -A

# Check node group AMI / version
kubectl get nodes -o wide

# ── Karpenter ─────────────────────────────────────────────────────────────
# Create a NodePool after Karpenter is installed
kubectl apply -f - <<EOF
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand", "spot"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["m", "c", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["4"]
  limits:
    cpu: 1000
    memory: 1000Gi
  disruption:
    consolidationPolicy: WhenUnderutilized
EOF
```

---

## References

- [terraform-aws-eks module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
- [EKS Blueprints Addons](https://registry.terraform.io/modules/aws-ia/eks-blueprints-addons/aws/latest)
- [aws-ia/terraform-aws-eks-blueprints on GitHub](https://github.com/aws-ia/terraform-aws-eks-blueprints)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [Karpenter Documentation](https://karpenter.sh)
- [External Secrets Operator](https://external-secrets.io)
