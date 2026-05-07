# Kubernetes Metrics Server & AWS Load Balancer Controller

> A comprehensive guide covering architecture, Terraform provisioning, Helm configuration, syntax, and production best practices.

---

## Table of Contents

1. [Metrics Server](#1-metrics-server)
   - [Architecture](#11-architecture)
   - [Installation (Helm)](#12-installation-helm)
   - [Configuration & Syntax](#13-configuration--syntax)
   - [Usage & kubectl Commands](#14-usage--kubectl-commands)
   - [HPA Integration](#15-hpa-integration)
   - [VPA Integration](#16-vpa-integration)
2. [AWS Load Balancer Controller](#2-aws-load-balancer-controller)
   - [Architecture](#21-architecture)
   - [Terraform: IAM & Prerequisites](#22-terraform-iam--prerequisites)
   - [Installation (Helm)](#23-installation-helm)
   - [Ingress (ALB) — Syntax & Annotations](#24-ingress-alb--syntax--annotations)
   - [Service (NLB) — Syntax & Annotations](#25-service-nlb--syntax--annotations)
   - [TargetGroupBinding](#26-targetgroupbinding)
   - [IngressClass & IngressClassParams](#27-ingressclass--ingressclassparams)
3. [Best Practices](#3-best-practices)
4. [Troubleshooting](#4-troubleshooting)
5. [Quick Reference](#5-quick-reference)

---

## 1. Metrics Server

### 1.1 Architecture

```
┌───────────────────────────────────────────────────┐
│                  kube-apiserver                   │
│         (aggregation layer / API extension)       │
└──────────┬──────────────┬─────────────────────────┘
           │              │
           │ /apis/metrics.k8s.io/v1beta1
           ▼              ▼
  ┌────────────────┐   HPA / VPA
  │ Metrics Server │   kubectl top
  │                │
  │  Scrapes every │
  │  15s (default) │
  └───────┬────────┘
          │  kubelet /metrics/resource (Summary API)
          ▼
  ┌────────────────────────────────────────┐
  │   kubelet (on every node)              │
  │   cAdvisor (embedded in kubelet)       │
  └────────────────────────────────────────┘
```

**Key facts:**
- Metrics Server is **not** a full monitoring solution — it is a short-term, in-memory store of CPU/memory metrics only.
- It does **not** replace Prometheus/Grafana. HPA and `kubectl top` are its primary consumers.
- It communicates with the kube-apiserver via the **aggregation layer** (`APIService` resource).
- Data is retained in memory only — no persistence.

### 1.2 Installation (Helm)

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update

helm upgrade --install metrics-server metrics-server/metrics-server \
  --namespace kube-system \
  --set replicas=2 \
  --set args[0]="--kubelet-preferred-address-types=InternalIP" \
  --set args[1]="--kubelet-use-node-status-port" \
  --set args[2]="--metric-resolution=15s"
```

### 1.3 Configuration & Syntax

**Full Helm values:**

```yaml
# metrics-server-values.yaml
replicaCount: 2   # HA mode — use 2+ in production

image:
  repository: registry.k8s.io/metrics-server/metrics-server
  tag: ""       # Defaults to chart appVersion
  pullPolicy: IfNotPresent

args:
  # How often to scrape kubelet metrics
  - --metric-resolution=15s

  # Address types to try when connecting to kubelet (in order)
  # Use InternalIP to avoid DNS issues in some cluster setups
  - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname

  # Use the node status port (10255) — works when 10250 is firewalled
  # Remove this if your cluster uses mTLS on the kubelet API
  - --kubelet-use-node-status-port

  # Skip TLS verification for kubelet (needed in some on-prem setups)
  # NOT recommended for production; use proper certs instead
  # - --kubelet-insecure-tls

resources:
  requests:
    cpu: 100m
    memory: 200Mi
  limits:
    cpu: 100m
    memory: 200Mi

# Pod anti-affinity to spread across nodes
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: metrics-server
          topologyKey: kubernetes.io/hostname

# PodDisruptionBudget for HA
podDisruptionBudget:
  enabled: true
  minAvailable: 1

# Ensure Metrics Server survives node pressure
priorityClassName: system-cluster-critical

# APIService registration (auto-managed by chart)
apiService:
  create: true
  insecureSkipTLSVerify: true   # Set false if using proper TLS certs
  annotations: {}

# ServiceMonitor for Prometheus scraping
metrics:
  enabled: true

serviceMonitor:
  enabled: false   # Set true if using kube-prometheus-stack
  additionalLabels:
    release: prometheus
```

**APIService (created automatically by Helm, shown for reference):**

```yaml
apiVersion: apiregistration.k8s.io/v1
kind: APIService
metadata:
  name: v1beta1.metrics.k8s.io
spec:
  service:
    name: metrics-server
    namespace: kube-system
    port: 443
  group: metrics.k8s.io
  version: v1beta1
  insecureSkipTLSVerify: true
  groupPriorityMinimum: 100
  versionPriority: 100
```

### 1.4 Usage & kubectl Commands

```bash
# Node resource usage
kubectl top nodes

# Pod resource usage (all namespaces)
kubectl top pods -A

# Pod resource usage — sort by CPU
kubectl top pods -A --sort-by=cpu

# Pod resource usage — sort by memory
kubectl top pods -A --sort-by=memory

# Pod resource usage for a specific namespace
kubectl top pods -n production

# Container-level breakdown
kubectl top pods -n production --containers

# Check Metrics Server API availability
kubectl get apiservice v1beta1.metrics.k8s.io

# Get raw metrics for a node
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes/<node-name> | jq .

# Get raw metrics for all pods in a namespace
kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/production/pods | jq .

# Check Metrics Server health
kubectl get deployment metrics-server -n kube-system
kubectl logs -n kube-system -l app.kubernetes.io/name=metrics-server --tail=50
```

### 1.5 HPA Integration

HPA (HorizontalPodAutoscaler) is the primary consumer of Metrics Server data.

**CPU-based HPA (v2 API):**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app

  minReplicas: 2
  maxReplicas: 20

  metrics:
    # Scale on CPU utilization
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # Target 70% of requests.cpu

    # Scale on Memory utilization
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60    # Wait 60s before scaling up again
      policies:
        - type: Pods
          value: 4                       # Add at most 4 pods at once
          periodSeconds: 60
        - type: Percent
          value: 100                     # Or double the replicas
          periodSeconds: 60
      selectPolicy: Max                  # Use the more aggressive policy

    scaleDown:
      stabilizationWindowSeconds: 300   # Wait 5min before scaling down
      policies:
        - type: Pods
          value: 1                       # Remove at most 1 pod per minute
          periodSeconds: 60
      selectPolicy: Min                  # Use the more conservative policy
```

**Multi-metric HPA with custom metrics:**

```yaml
metrics:
  # Built-in: CPU from Metrics Server
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70

  # External: RPS from Prometheus Adapter
  - type: External
    external:
      metric:
        name: requests_per_second
        selector:
          matchLabels:
            service: my-app
      target:
        type: AverageValue
        averageValue: "1000"

  # Pods: custom per-pod metric
  - type: Pods
    pods:
      metric:
        name: queue_depth
      target:
        type: AverageValue
        averageValue: "30"
```

### 1.6 VPA Integration

VPA (VerticalPodAutoscaler) also uses Metrics Server for recommendations.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app

  updatePolicy:
    # Off: only provides recommendations, no automatic changes
    # Initial: sets requests on pod creation only
    # Auto: evicts and restarts pods with new requests (default behavior)
    updateMode: "Off"   # Start with Off to observe recommendations

  resourcePolicy:
    containerPolicies:
      - containerName: "*"   # Apply to all containers
        minAllowed:
          cpu: 50m
          memory: 64Mi
        maxAllowed:
          cpu: 4
          memory: 4Gi
        controlledResources: ["cpu", "memory"]
        controlledValues: RequestsAndLimits
```

```bash
# View VPA recommendations
kubectl describe vpa my-app-vpa
# Look for: Status > Recommendation > Container Recommendations
```

---

## 2. AWS Load Balancer Controller

### 2.1 Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                          Internet                                │
└──────────┬──────────────────────────────────────┬───────────────┘
           │                                      │
     ┌─────▼──────┐                        ┌──────▼─────┐
     │    ALB     │  ← Ingress resource    │    NLB     │  ← Service type=LoadBalancer
     │ (Layer 7)  │                        │ (Layer 4)  │
     └─────┬──────┘                        └──────┬─────┘
           │                                      │
     ┌─────▼──────────────────────────────────────▼─────┐
     │               Target Groups                      │
     │   Instance mode: routes to NodePort              │
     │   IP mode: routes directly to Pod IP             │
     └──────────────────────────┬────────────────────────┘
                                │
                  ┌─────────────▼────────────┐
                  │     EKS Worker Nodes     │
                  │  ┌────────┐ ┌────────┐  │
                  │  │  Pod   │ │  Pod   │  │
                  │  └────────┘ └────────┘  │
                  └──────────────────────────┘

  AWS LB Controller
  (runs in cluster, watches Ingress/Service resources)
  → calls AWS ELB API to provision/configure ALB/NLB
```

**Target group modes:**

| Mode | How it works | Use case |
|---|---|---|
| **instance** | LB → NodePort → kube-proxy → Pod | Default; works without VPC CNI |
| **ip** | LB → Pod IP directly | Lower latency; requires VPC CNI (AWS CNI) |

### 2.2 Terraform: IAM & Prerequisites

#### IAM Policy

```hcl
# iam.tf

# Download the official IAM policy document
data "http" "aws_lb_controller_policy" {
  url = "https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.8.0/docs/install/iam_policy.json"
}

resource "aws_iam_policy" "aws_lb_controller" {
  name        = "AWSLoadBalancerControllerIAMPolicy"
  description = "IAM policy for AWS Load Balancer Controller"
  policy      = data.http.aws_lb_controller_policy.response_body
}
```

#### IRSA (IAM Roles for Service Accounts)

```hcl
# irsa.tf

data "aws_eks_cluster" "cluster" {
  name = var.cluster_name
}

data "aws_iam_openid_connect_provider" "cluster" {
  url = data.aws_eks_cluster.cluster.identity[0].oidc[0].issuer
}

data "aws_iam_policy_document" "aws_lb_controller_assume" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    effect  = "Allow"

    principals {
      type        = "Federated"
      identifiers = [data.aws_iam_openid_connect_provider.cluster.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(data.aws_iam_openid_connect_provider.cluster.url, "https://", "")}:sub"
      values   = ["system:serviceaccount:kube-system:aws-load-balancer-controller"]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(data.aws_iam_openid_connect_provider.cluster.url, "https://", "")}:aud"
      values   = ["sts.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "aws_lb_controller" {
  name               = "AWSLoadBalancerControllerRole-${var.cluster_name}"
  assume_role_policy = data.aws_iam_policy_document.aws_lb_controller_assume.json

  tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

resource "aws_iam_role_policy_attachment" "aws_lb_controller" {
  role       = aws_iam_role.aws_lb_controller.name
  policy_arn = aws_iam_policy.aws_lb_controller.arn
}
```

#### Subnet Tags (required for ALB/NLB discovery)

```hcl
# subnets.tf

# Public subnets — for internet-facing ALB/NLB
resource "aws_subnet" "public" {
  for_each = var.public_subnets

  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az

  map_public_ip_on_launch = true

  tags = {
    Name                                        = "public-${each.value.az}"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
    "kubernetes.io/role/elb"                    = "1"   # ← Required for internet-facing LBs
  }
}

# Private subnets — for internal ALB/NLB
resource "aws_subnet" "private" {
  for_each = var.private_subnets

  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az

  tags = {
    Name                                        = "private-${each.value.az}"
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
    "kubernetes.io/role/internal-elb"           = "1"   # ← Required for internal LBs
  }
}
```

#### Helm Release via Terraform

```hcl
# helm.tf

resource "helm_release" "aws_lb_controller" {
  name       = "aws-load-balancer-controller"
  repository = "https://aws.github.io/eks-charts"
  chart      = "aws-load-balancer-controller"
  namespace  = "kube-system"
  version    = "1.8.0"   # Pin chart version

  set {
    name  = "clusterName"
    value = var.cluster_name
  }

  set {
    name  = "serviceAccount.create"
    value = "true"
  }

  set {
    name  = "serviceAccount.name"
    value = "aws-load-balancer-controller"
  }

  set {
    name  = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"
    value = aws_iam_role.aws_lb_controller.arn
  }

  set {
    name  = "replicaCount"
    value = "2"
  }

  set {
    name  = "region"
    value = var.aws_region
  }

  set {
    name  = "vpcId"
    value = aws_vpc.main.id
  }

  # Enable shield and WAF integration (optional)
  set {
    name  = "enableShield"
    value = "false"
  }

  set {
    name  = "enableWaf"
    value = "false"
  }

  set {
    name  = "enableWafv2"
    value = "false"
  }

  depends_on = [
    aws_iam_role_policy_attachment.aws_lb_controller,
    aws_eks_node_group.main,
  ]
}
```

#### Variables

```hcl
# variables.tf

variable "cluster_name" {
  description = "EKS cluster name"
  type        = string
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
}
```

#### Outputs

```hcl
# outputs.tf

output "aws_lb_controller_role_arn" {
  description = "IAM role ARN for the AWS LB Controller"
  value       = aws_iam_role.aws_lb_controller.arn
}
```

### 2.3 Installation (Helm)

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --namespace kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=arn:aws:iam::ACCOUNT_ID:role/AWSLoadBalancerControllerRole-my-cluster" \
  --set replicaCount=2 \
  --set region=us-east-1 \
  --set vpcId=vpc-xxxxxxxxxxxxxxxxx
```

**Full Helm values:**

```yaml
# aws-lb-controller-values.yaml
replicaCount: 2

clusterName: my-cluster
region: us-east-1
vpcId: vpc-xxxxxxxxxxxxxxxxx

serviceAccount:
  create: true
  name: aws-load-balancer-controller
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT_ID:role/AWSLoadBalancerControllerRole

image:
  repository: 602401143452.dkr.ecr.us-east-1.amazonaws.com/amazon/aws-load-balancer-controller
  # Use regional ECR for faster pulls and no egress costs

resources:
  limits:
    cpu: 200m
    memory: 500Mi
  requests:
    cpu: 100m
    memory: 200Mi

# HA configuration
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: aws-load-balancer-controller
          topologyKey: kubernetes.io/hostname

podDisruptionBudget:
  maxUnavailable: 1

priorityClassName: system-cluster-critical

# Default tags applied to all AWS resources created by the controller
defaultTags:
  Environment: production
  ManagedBy: aws-load-balancer-controller

# Enable Pod Readiness Gate injection
# Ensures pod is only marked Ready after it is healthy in the target group
enablePodReadinessGateInject: true

# Webhook configuration
webhookNamespaceSelectors:
  - key: elbv2.k8s.aws/pod-readiness-gate-inject
    operator: In
    values:
      - enabled
```

### 2.4 Ingress (ALB) — Syntax & Annotations

The AWS LB Controller creates an ALB for every `Ingress` resource with the correct `ingressClassName`.

**Minimal Ingress:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing   # or internal
    alb.ingress.kubernetes.io/target-type: ip           # or instance
spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

**Production Ingress with full annotation set:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    # ─── Core ────────────────────────────────────────────────────────────────
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip             # Requires VPC CNI

    # ─── Listeners & HTTPS ───────────────────────────────────────────────────
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"         # Redirect HTTP → HTTPS
    alb.ingress.kubernetes.io/certificate-arn: >
      arn:aws:acm:us-east-1:ACCOUNT_ID:certificate/CERT_ID
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06

    # ─── Subnets & AZs ───────────────────────────────────────────────────────
    # Auto-discovery uses kubernetes.io/role/elb tag (set in Terraform)
    # Or specify explicitly:
    # alb.ingress.kubernetes.io/subnets: subnet-aaa,subnet-bbb,subnet-ccc

    # ─── Security Groups ─────────────────────────────────────────────────────
    alb.ingress.kubernetes.io/security-groups: sg-xxxxxxxxxxxxxxxxx
    # Or let the controller manage them:
    # alb.ingress.kubernetes.io/manage-backend-security-group-rules: "true"
    alb.ingress.kubernetes.io/inbound-cidrs: 0.0.0.0/0   # Restrict in production

    # ─── Target Group Health Check ───────────────────────────────────────────
    alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-port: traffic-port
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "30"
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "5"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"
    alb.ingress.kubernetes.io/success-codes: "200-299"

    # ─── Load Balancer Attributes ────────────────────────────────────────────
    alb.ingress.kubernetes.io/load-balancer-attributes: >
      idle_timeout.timeout_seconds=60,
      routing.http2.enabled=true,
      deletion_protection.enabled=true,
      access_logs.s3.enabled=true,
      access_logs.s3.bucket=my-alb-logs,
      access_logs.s3.prefix=my-app

    # ─── Target Group Attributes ─────────────────────────────────────────────
    alb.ingress.kubernetes.io/target-group-attributes: >
      deregistration_delay.timeout_seconds=30,
      slow_start.duration_seconds=30,
      load_balancing.algorithm.type=least_outstanding_requests

    # ─── WAF ─────────────────────────────────────────────────────────────────
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:us-east-1:ACCOUNT_ID:regional/webacl/my-acl/ID

    # ─── Tags ────────────────────────────────────────────────────────────────
    alb.ingress.kubernetes.io/tags: Environment=production,Team=backend

    # ─── Group (share ALB across Ingresses) ──────────────────────────────────
    alb.ingress.kubernetes.io/group.name: production-shared
    alb.ingress.kubernetes.io/group.order: "10"    # Lower = higher priority rule

spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: api-v1
                port:
                  number: 8080
          - path: /v2
            pathType: Prefix
            backend:
              service:
                name: api-v2
                port:
                  number: 8080
    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-app
                port:
                  number: 3000
```

**Ingress with actions (weighted routing / redirects):**

```yaml
metadata:
  annotations:
    # Custom action: weighted routing (blue/green)
    alb.ingress.kubernetes.io/actions.weighted-routing: |
      {
        "type": "forward",
        "forwardConfig": {
          "targetGroups": [
            {"serviceName": "my-app-blue", "servicePort": 80, "weight": 90},
            {"serviceName": "my-app-green", "servicePort": 80, "weight": 10}
          ]
        }
      }

    # Custom action: redirect
    alb.ingress.kubernetes.io/actions.redirect-to-https: |
      {
        "type": "redirect",
        "redirectConfig": {
          "protocol": "HTTPS",
          "port": "443",
          "statusCode": "HTTP_301"
        }
      }

    # Custom action: fixed response
    alb.ingress.kubernetes.io/actions.maintenance: |
      {
        "type": "fixed-response",
        "fixedResponseConfig": {
          "contentType": "text/plain",
          "statusCode": "503",
          "messageBody": "Service temporarily unavailable"
        }
      }

spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: weighted-routing   # references action name
                port:
                  name: use-annotation
```

### 2.5 Service (NLB) — Syntax & Annotations

The controller creates an NLB when a `Service` of type `LoadBalancer` has the right annotations.

**Minimal NLB Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nlb
  namespace: production
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```

**Production NLB Service with full annotation set:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nlb
  namespace: production
  annotations:
    # ─── Core ────────────────────────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-type: external
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing  # or internal

    # ─── TLS ─────────────────────────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-ssl-cert: >
      arn:aws:acm:us-east-1:ACCOUNT_ID:certificate/CERT_ID
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"
    service.beta.kubernetes.io/aws-load-balancer-ssl-negotiation-policy: >
      ELBSecurityPolicy-TLS13-1-2-2021-06

    # ─── Health Check ────────────────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-protocol: TCP
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-port: traffic-port
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "10"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-timeout: "6"
    service.beta.kubernetes.io/aws-load-balancer-healthy-threshold: "2"
    service.beta.kubernetes.io/aws-load-balancer-unhealthy-threshold: "2"

    # ─── Client IP Preservation ──────────────────────────────────────────────
    # With ip target type, client IP is preserved automatically
    # For instance mode, use:
    # service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"

    # ─── Cross-zone load balancing ───────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-attributes: >
      load_balancing.cross_zone.enabled=true

    # ─── Target Group Attributes ─────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-target-group-attributes: >
      preserve_client_ip.enabled=true,
      deregistration_delay.timeout_seconds=30,
      deregistration_delay.connection_termination.enabled=true

    # ─── Subnets ─────────────────────────────────────────────────────────────
    # Auto-discovered via subnet tags. Or specify:
    # service.beta.kubernetes.io/aws-load-balancer-subnets: subnet-aaa,subnet-bbb

    # ─── Security Groups ─────────────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-security-groups: sg-xxxxxxxxxxxxxxxxx
    service.beta.kubernetes.io/aws-load-balancer-manage-backend-security-group-rules: "true"

    # ─── Tags ────────────────────────────────────────────────────────────────
    service.beta.kubernetes.io/aws-load-balancer-additional-resource-tags: >
      Environment=production,Team=backend

spec:
  type: LoadBalancer
  loadBalancerClass: service.k8s.aws/nlb   # Explicitly claim NLB class
  externalTrafficPolicy: Local             # Preserve client IP, avoid double-hop
  selector:
    app: my-app
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
    - name: https
      port: 443
      targetPort: 8443
      protocol: TCP
```

### 2.6 TargetGroupBinding

`TargetGroupBinding` lets you attach pods to an **existing** AWS Target Group (e.g., managed outside Kubernetes via Terraform).

```yaml
apiVersion: elbv2.k8s.aws/v1beta1
kind: TargetGroupBinding
metadata:
  name: my-app-tgb
  namespace: production
spec:
  serviceRef:
    name: my-app       # Kubernetes Service name
    port: 8080

  targetGroupARN: arn:aws:elasticloadbalancing:us-east-1:ACCOUNT_ID:targetgroup/my-tg/xxx

  targetType: ip       # ip or instance

  # Optional: networking rules for the target group
  networking:
    ingress:
      - from:
          - securityGroup:
              groupID: sg-xxxxxxxxxxxxxxxxx   # ALB security group
        ports:
          - port: 8080
            protocol: TCP
```

### 2.7 IngressClass & IngressClassParams

```yaml
# IngressClass — defines the controller that handles this class
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb
  annotations:
    ingressclass.kubernetes.io/is-default-class: "false"  # Set true to make default
spec:
  controller: ingress.k8s.aws/alb
  parameters:
    apiGroup: elbv2.k8s.aws
    kind: IngressClassParams
    name: alb-params

---
# IngressClassParams — cluster-level defaults for all Ingresses using this class
apiVersion: elbv2.k8s.aws/v1beta1
kind: IngressClassParams
metadata:
  name: alb-params
spec:
  scheme: internet-facing

  # Restrict which namespaces can use this IngressClass
  namespaceSelector:
    matchLabels:
      environment: production

  # Default tags applied to all ALBs using this class
  tags:
    - key: ManagedBy
      value: aws-load-balancer-controller
    - key: Environment
      value: production

  # Group — all Ingresses using this class share one ALB
  group:
    name: production-shared

  # IP address type
  ipAddressType: ipv4   # or dualstack
```

---

## 3. Best Practices

### Metrics Server

**Always set resource requests on all containers.**
Without `requests.cpu` and `requests.memory`, HPA cannot compute utilization percentages and Metrics Server data is useless for autoscaling decisions.

**Run 2 replicas with a PDB.**
A single Metrics Server pod going down causes `kubectl top` and HPA to stop working. Use `replicaCount: 2` and `podDisruptionBudget.minAvailable: 1`.

**Use `system-cluster-critical` priority class.**
Ensures Metrics Server pods are not evicted under node pressure:
```yaml
priorityClassName: system-cluster-critical
```

**Set the `stabilizationWindowSeconds` on HPA scale-down.**
Prevents thrashing. A 5-minute (300s) window is a safe default for most workloads.

**Tune `--metric-resolution` based on workload.**
Default is 15s. For high-throughput services with spiky traffic, reduce to `10s`. For stable background services, `30s` is fine.

**Don't mix VPA `Auto` mode with HPA CPU scaling.**
They conflict. Use one of these combinations:
- HPA (CPU) + VPA (Off/Recommender only) for recommendations
- VPA (Auto) on CPU only if you don't use HPA
- HPA on custom metrics + VPA (Auto) on CPU — safe combination

---

### AWS Load Balancer Controller

**Use `target-type: ip` with VPC CNI.**
IP mode routes traffic directly to pod IPs — no kube-proxy double-hop, lower latency, faster target group updates, and proper client IP preservation.

**Enable Pod Readiness Gates.**
Prevents traffic from hitting pods that are registered in the target group but not yet fully initialized:
```bash
# Label the namespace
kubectl label namespace production elbv2.k8s.aws/pod-readiness-gate-inject=enabled
```

**Use Ingress Groups to share ALBs.**
Each Ingress creates a new ALB by default (~$20+/month each). Share one ALB across multiple Ingresses using the group annotation:
```yaml
alb.ingress.kubernetes.io/group.name: production-shared
```

**Set `deregistration_delay.timeout_seconds` to match your app's drain time.**
Default is 300s. For most apps 30–60s is sufficient and speeds up deployments significantly:
```yaml
alb.ingress.kubernetes.io/target-group-attributes: deregistration_delay.timeout_seconds=30
```

**Set `externalTrafficPolicy: Local` on NLB Services.**
Avoids the extra hop through kube-proxy and preserves the original client IP:
```yaml
spec:
  externalTrafficPolicy: Local
```
Note: ensure pods are spread across nodes to avoid traffic black holes.

**Enable deletion protection on production load balancers.**
```yaml
alb.ingress.kubernetes.io/load-balancer-attributes: deletion_protection.enabled=true
```

**Use ACM certificates with auto-renewal.**
Never manage TLS certificates manually on the ALB. Let ACM handle renewal automatically:
```yaml
alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
alb.ingress.kubernetes.io/ssl-redirect: "443"
```

**Restrict security groups on ALBs.**
Don't open `0.0.0.0/0` without reason. Use `alb.ingress.kubernetes.io/inbound-cidrs` to restrict source IPs, or attach a WAF ACL for public-facing services.

**Tag subnets correctly in Terraform.**
This is the most common installation failure. Both public and private subnets must have the correct `kubernetes.io/role/elb` or `kubernetes.io/role/internal-elb` tags. See the Terraform section above.

**Pin chart and image versions.**
Avoid `latest` or floating tags for the controller. Pin to a specific chart version and use SHA digest image pinning in production.

---

## 4. Troubleshooting

### Metrics Server

```bash
# Check if APIService is available
kubectl get apiservice v1beta1.metrics.k8s.io
# Should show: AVAILABLE=True

# If AVAILABLE=False, check events
kubectl describe apiservice v1beta1.metrics.k8s.io

# Check Metrics Server logs
kubectl logs -n kube-system -l app.kubernetes.io/name=metrics-server

# Common errors and fixes:
# "Failed to scrape node" — add --kubelet-insecure-tls or fix certs
# "context deadline exceeded" — network policy blocking kubelet port 10250/10255
# "unable to fully scrape metrics" — resource pressure on the node

# Verify HPA is getting metrics
kubectl describe hpa my-app-hpa
# Look for: "current metrics" and "AbleToScale" condition

# HPA showing <unknown> for metrics
# → Metrics Server not running
# → Pod has no resource requests set
# → HPA is using wrong metric name
```

### AWS Load Balancer Controller

```bash
# Check controller logs
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller --tail=100 -f

# Check Ingress events
kubectl describe ingress my-app-ingress -n production
# Look for events at the bottom — errors appear here

# Check Service events for NLB
kubectl describe service my-app-nlb -n production

# Get all TargetGroupBindings
kubectl get targetgroupbinding -A

# Verify webhook is working
kubectl get mutatingwebhookconfiguration | grep aws-load-balancer

# Verify IRSA is working
kubectl exec -n kube-system \
  $(kubectl get pod -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller -o name | head -1) \
  -- aws sts get-caller-identity
```

**Common issues:**

| Symptom | Root Cause | Fix |
|---|---|---|
| ALB not created | Missing `ingressClassName: alb` | Add `ingressClassName` to Ingress spec |
| Subnet not found | Missing subnet tags | Add `kubernetes.io/role/elb: "1"` tag to subnets |
| Access Denied in logs | IRSA misconfigured | Check OIDC provider ARN, namespace/SA in trust policy |
| Pods unreachable via ALB | Wrong security group rules | Ensure ALB SG can reach worker node SG on pod port |
| 504 Gateway Timeout | Pods not ready in target group | Check pod readiness gates, healthcheck path |
| `<unknown>` external IP | Controller not running | Check controller logs and IAM permissions |
| Duplicate ALB per Ingress | No group annotation | Add `alb.ingress.kubernetes.io/group.name` |

---

## 5. Quick Reference

### Metrics Server quick commands

```bash
kubectl top nodes                                      # Node CPU/mem
kubectl top pods -A --sort-by=cpu                      # All pods by CPU
kubectl top pods -A --sort-by=memory                   # All pods by memory
kubectl top pods -n <ns> --containers                  # Container-level
kubectl get apiservice v1beta1.metrics.k8s.io          # Health check
kubectl get hpa -A                                     # List all HPAs
kubectl describe hpa <name> -n <ns>                    # HPA detail + events
```

### AWS LB Controller quick commands

```bash
kubectl get ingress -A                                  # List all Ingresses
kubectl describe ingress <name> -n <ns>                 # ALB events + config
kubectl get service -A --field-selector spec.type=LoadBalancer  # All NLBs
kubectl get targetgroupbinding -A                       # All TGBs
kubectl logs -n kube-system \
  -l app.kubernetes.io/name=aws-load-balancer-controller \
  --tail=100 -f                                         # Controller logs
```

### Key annotation cheat sheet

| Annotation | Scope | Common Values |
|---|---|---|
| `alb.ingress.kubernetes.io/scheme` | Ingress | `internet-facing`, `internal` |
| `alb.ingress.kubernetes.io/target-type` | Ingress | `ip`, `instance` |
| `alb.ingress.kubernetes.io/group.name` | Ingress | any string — shares ALB |
| `alb.ingress.kubernetes.io/ssl-redirect` | Ingress | `"443"` |
| `alb.ingress.kubernetes.io/certificate-arn` | Ingress | ACM cert ARN |
| `alb.ingress.kubernetes.io/wafv2-acl-arn` | Ingress | WAFv2 ACL ARN |
| `service.beta.kubernetes.io/aws-load-balancer-type` | Service | `external` |
| `service.beta.kubernetes.io/aws-load-balancer-nlb-target-type` | Service | `ip`, `instance` |
| `service.beta.kubernetes.io/aws-load-balancer-scheme` | Service | `internet-facing`, `internal` |
| `karpenter.sh/do-not-disrupt` | Pod/Node | `"true"` |
| `cluster-autoscaler.kubernetes.io/safe-to-evict` | Pod | `"false"` |

### Subnet tag requirements

| Load Balancer Type | Required Subnet Tag |
|---|---|
| Internet-facing ALB / NLB | `kubernetes.io/role/elb = 1` |
| Internal ALB / NLB | `kubernetes.io/role/internal-elb = 1` |
| Either (cluster membership) | `kubernetes.io/cluster/<cluster-name> = shared` |

---

*Generated for Kubernetes v1.29+ / AWS LB Controller v2.8+ / Metrics Server v0.7+*
