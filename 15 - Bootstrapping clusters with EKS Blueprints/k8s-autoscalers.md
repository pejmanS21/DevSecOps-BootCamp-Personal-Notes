# Kubernetes Autoscalers: Karpenter & Cluster Autoscaler

> A comprehensive guide covering architecture, syntax, and production best practices.

---

## Table of Contents

1. [Overview & Comparison](#1-overview--comparison)
2. [Cluster Autoscaler](#2-cluster-autoscaler)
   - [Architecture](#21-architecture)
   - [Installation](#22-installation)
   - [Configuration & Syntax](#23-configuration--syntax)
   - [Annotations & Pod Affinity](#24-annotations--pod-affinity)
3. [Karpenter](#3-karpenter)
   - [Architecture](#31-architecture)
   - [Installation](#32-installation)
   - [NodePool (v1 API)](#33-nodepool-v1-api)
   - [EC2NodeClass (AWS)](#34-ec2nodeclass-aws)
   - [NodeClaim](#35-nodeclaim)
4. [Scaling Behaviors](#4-scaling-behaviors)
5. [Best Practices](#5-best-practices)
6. [Troubleshooting](#6-troubleshooting)
7. [Migration: CA → Karpenter](#7-migration-ca--karpenter)

---

## 1. Overview & Comparison

Both tools scale the **node count** of a cluster in response to pending pods. They are complementary to HPA/VPA (which scale pod replicas/resources), not replacements.

| Feature | Cluster Autoscaler | Karpenter |
|---|---|---|
| **Maturity** | Stable, CNCF project | Stable (v1.0+ on AWS) |
| **Provisioning model** | Pre-defined Node Groups / ASGs | Dynamic, any instance type |
| **Scale-up latency** | 2–5 min (ASG launch + bootstrap) | ~60s (direct EC2 launch) |
| **Bin packing** | Limited (ASG-constrained) | Advanced (first-fit, best-fit) |
| **Spot handling** | Manual per-ASG config | Native interruption handling |
| **Cloud support** | AWS, GCP, Azure, and 20+ others | AWS (GA), Azure (beta), others |
| **Consolidation** | Basic empty-node removal | Sophisticated multi-node consolidation |
| **API version** | Helm values / Deployment flags | CRDs: `NodePool`, `EC2NodeClass` |

**Rule of thumb:**
- Use **Cluster Autoscaler** on GCP GKE, Azure AKS, or if you need broad cloud support and tight Node Group control.
- Use **Karpenter** on AWS EKS for maximum speed, flexibility, and cost optimization.

---

## 2. Cluster Autoscaler

### 2.1 Architecture

```
┌──────────────────────────────────────────────────┐
│                  kube-apiserver                  │
└────────────────────┬─────────────────────────────┘
                     │  Watch: Unschedulable pods
                     ▼
         ┌───────────────────────┐
         │   Cluster Autoscaler  │
         │  - Simulate scheduling│
         │  - Pick best ASG      │
         │  - Scale ASG up/down  │
         └───────────┬───────────┘
                     │
          ┌──────────▼──────────┐
          │   AWS Auto Scaling  │
          │      Groups (ASG)   │
          └─────────────────────┘
```

CA runs as a **Deployment** inside the cluster and calls the cloud provider API to resize pre-defined node groups.

### 2.2 Installation

```bash
# Using Helm (recommended)
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm repo update

helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=my-cluster \
  --set awsRegion=us-east-1 \
  --set rbac.serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::ACCOUNT_ID:role/ClusterAutoscalerRole
```

**Required IAM permissions (AWS):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeAutoScalingInstances",
        "autoscaling:DescribeLaunchConfigurations",
        "autoscaling:DescribeScalingActivities",
        "autoscaling:DescribeTags",
        "autoscaling:SetDesiredCapacity",
        "autoscaling:TerminateInstanceInAutoScalingGroup",
        "ec2:DescribeImages",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeLaunchTemplateVersions",
        "ec2:GetInstanceTypesFromInstanceRequirements",
        "eks:DescribeNodegroup"
      ],
      "Resource": ["*"]
    }
  ]
}
```

### 2.3 Configuration & Syntax

**Full Helm values example:**

```yaml
# values.yaml
autoDiscovery:
  clusterName: my-cluster
  # CA discovers ASGs tagged with:
  # k8s.io/cluster-autoscaler/enabled: "true"
  # k8s.io/cluster-autoscaler/<cluster-name>: "owned"

awsRegion: us-east-1

replicaCount: 2  # HA mode

extraArgs:
  # Core timing
  scan-interval: 10s                        # How often CA checks for scale events
  scale-down-delay-after-add: 10m           # Wait after scale-up before scale-down
  scale-down-unneeded-time: 10m             # Node must be unneeded this long
  scale-down-utilization-threshold: 0.5     # CPU/mem utilization threshold
  scale-down-gpu-utilization-threshold: 0.5

  # Safety
  max-graceful-termination-sec: 600
  skip-nodes-with-local-storage: false      # Allow draining nodes with emptyDir
  skip-nodes-with-system-pods: true         # Protect nodes with kube-system pods
  balance-similar-node-groups: true         # Balance replicas across ASGs
  expander: least-waste                     # Scale-up strategy (see below)

  # Node group limits
  max-node-provision-time: 15m
  node-deletion-delay-timeout: 2m

  # Logging
  v: 4

resources:
  requests:
    cpu: 100m
    memory: 600Mi
  limits:
    cpu: 100m
    memory: 600Mi

podDisruptionBudget:
  maxUnavailable: 1

# Priority class to ensure CA survives node pressure
priorityClassName: system-cluster-critical
```

**Expander strategies:**

| Expander | Behavior |
|---|---|
| `random` | Randomly picks a node group |
| `most-pods` | Maximizes pods scheduled in single scale-up |
| `least-waste` | Minimizes unused CPU/memory after scale-up (**recommended**) |
| `price` | Cheapest option (cloud-provider specific) |
| `priority` | Uses a ConfigMap to rank node groups |

**Priority expander ConfigMap:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-priority-expander
  namespace: kube-system
data:
  priorities: |
    10:
      - .*spot.*
    20:
      - .*on-demand.*
```

### 2.4 Annotations & Pod Affinity

**Pod-level annotations:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    metadata:
      annotations:
        # Prevent CA from scaling down nodes running this pod
        cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
    spec:
      containers:
        - name: app
          image: my-app:latest
          resources:
            requests:
              cpu: 500m       # MUST set requests for CA to work correctly
              memory: 512Mi
```

**Node group auto-discovery tags (on ASG):**

```
k8s.io/cluster-autoscaler/enabled = true
k8s.io/cluster-autoscaler/my-cluster = owned
```

**Node group min/max via ASG tags:**

```
k8s.io/cluster-autoscaler/node-template/label/node-type = spot
k8s.io/cluster-autoscaler/node-template/resources/ephemeral-storage = 100G
```

---

## 3. Karpenter

### 3.1 Architecture

```
┌────────────────────────────────────────────────────────┐
│                    kube-apiserver                      │
└────────────────┬───────────────────────────────────────┘
                 │  Watch: Pending pods
                 ▼
     ┌───────────────────────┐
     │      Karpenter        │
     │  ┌─────────────────┐  │
     │  │  Provisioner    │  │  ← Reads NodePool CRD
     │  │  (scheduling    │  │
     │  │   simulation)   │  │
     │  └────────┬────────┘  │
     │           │            │
     │  ┌────────▼────────┐  │
     │  │  CloudProvider  │  │  ← Reads EC2NodeClass CRD
     │  │  (AWS EC2 API)  │  │
     │  └─────────────────┘  │
     └───────────┬───────────┘
                 │  Direct EC2 RunInstances
                 ▼
         ┌──────────────┐
         │  EC2 Instance│  (no ASG involved)
         └──────────────┘
```

Karpenter directly calls `ec2:RunInstances` — no ASG in the path. Nodes register themselves via the EKS bootstrap script or Bottlerocket.

### 3.2 Installation

```bash
# Set env vars
export CLUSTER_NAME=my-cluster
export AWS_DEFAULT_REGION=us-east-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Install CRDs and controller via Helm
helm repo add oci://public.ecr.aws/karpenter
helm repo update

helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version 1.0.0 \
  --namespace kube-system \
  --set "settings.clusterName=${CLUSTER_NAME}" \
  --set "settings.interruptionQueue=${CLUSTER_NAME}" \
  --set controller.resources.requests.cpu=1 \
  --set controller.resources.requests.memory=1Gi \
  --set controller.resources.limits.cpu=1 \
  --set controller.resources.limits.memory=1Gi \
  --wait
```

**Required IAM role for Karpenter controller** (via IRSA or Pod Identity):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowScopedEC2InstanceActions",
      "Effect": "Allow",
      "Resource": ["arn:aws:ec2:*::image/*", "arn:aws:ec2:*::snapshot/*", "arn:aws:ec2:*:*:spot-instances-request/*", "arn:aws:ec2:*:*:security-group/*", "arn:aws:ec2:*:*:subnet/*", "arn:aws:ec2:*:*:launch-template/*"],
      "Action": ["ec2:RunInstances", "ec2:CreateFleet"]
    },
    {
      "Sid": "AllowScopedEC2InstanceActionsWithTags",
      "Effect": "Allow",
      "Resource": ["arn:aws:ec2:*:*:fleet/*", "arn:aws:ec2:*:*:instance/*", "arn:aws:ec2:*:*:volume/*", "arn:aws:ec2:*:*:network-interface/*"],
      "Action": ["ec2:RunInstances", "ec2:CreateFleet", "ec2:CreateLaunchTemplate"]
    },
    {
      "Sid": "AllowScopedDeletion",
      "Effect": "Allow",
      "Resource": ["arn:aws:ec2:*:*:instance/*", "arn:aws:ec2:*:*:launch-template/*"],
      "Action": ["ec2:TerminateInstances", "ec2:DeleteLaunchTemplate"]
    },
    {
      "Sid": "AllowRegionalReadActions",
      "Effect": "Allow",
      "Resource": "*",
      "Action": [
        "ec2:DescribeAvailabilityZones", "ec2:DescribeImages", "ec2:DescribeInstances",
        "ec2:DescribeInstanceTypeOfferings", "ec2:DescribeInstanceTypes", "ec2:DescribeLaunchTemplates",
        "ec2:DescribeSecurityGroups", "ec2:DescribeSpotPriceHistory", "ec2:DescribeSubnets",
        "pricing:GetProducts", "ssm:GetParameter", "sqs:DeleteMessage", "sqs:GetQueueAttributes",
        "sqs:ReceiveMessage", "iam:PassRole", "eks:DescribeCluster"
      ]
    }
  ]
}
```

### 3.3 NodePool (v1 API)

The `NodePool` CRD is the primary configuration object in Karpenter v1.x:

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  # ─── Template: defines what nodes look like ───────────────────────────────
  template:
    metadata:
      labels:
        billing-team: backend
      annotations:
        custom-annotation: value

    spec:
      # Link to cloud provider config
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default

      # Requirements applied to nodes in this pool
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]

        - key: kubernetes.io/os
          operator: In
          values: ["linux"]

        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]  # Prefer spot, fall back to on-demand

        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]        # Compute, Memory, RAM families

        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["2"]                  # Only modern instance generations

        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: ["nano", "micro", "small", "xlarge", "2xlarge"]

        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            - m5.large
            - m5.xlarge
            - m6i.large
            - m6i.xlarge
            - c5.large

      # Taints on provisioned nodes (pods must tolerate)
      taints:
        - key: dedicated
          value: backend
          effect: NoSchedule

      # StartupTaints are removed once node is ready
      startupTaints:
        - key: node.cloudprovider.kubernetes.io/uninitialized
          effect: NoSchedule

      # Node expiry: forces node rotation for AMI/config updates
      expireAfter: 720h   # 30 days

  # ─── Disruption: controls scale-down and consolidation ──────────────────
  disruption:
    # consolidationPolicy options:
    #   WhenEmpty       - Remove nodes with no workload pods
    #   WhenEmptyOrUnderutilized - Also consolidate underutilized nodes (default)
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m    # How long a node must be empty/underutilized

    # Budgets limit how many nodes can be disrupted at once
    budgets:
      - nodes: "10%"                          # Never disrupt >10% of nodes at once
      - nodes: "0"                             # Block all disruption on weekdays 8am-5pm
        schedule: "0 8 * * mon-fri"
        duration: 9h
        reasons:
          - Underutilized

  # ─── Limits: cap the total resources this NodePool can provision ─────────
  limits:
    cpu: "1000"
    memory: 1000Gi

  # ─── Weight: when multiple NodePools match, higher weight wins ──────────
  weight: 10
```

**Key requirement operators:**

| Operator | Example | Meaning |
|---|---|---|
| `In` | `values: [a, b]` | Must match one of the values |
| `NotIn` | `values: [nano]` | Must not match any value |
| `Exists` | (no values) | Label key must exist |
| `DoesNotExist` | (no values) | Label key must not exist |
| `Gt` | `values: ["3"]` | Greater than (for numeric labels) |
| `Lt` | `values: ["8"]` | Less than |

### 3.4 EC2NodeClass (AWS)

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  # ─── AMI selection ────────────────────────────────────────────────────────
  # Option A: Use EKS-optimized AMIs via alias (recommended)
  amiSelectorTerms:
    - alias: al2023@latest    # Amazon Linux 2023 (latest patched)
    # - alias: al2@latest     # Amazon Linux 2 (legacy)
    # - alias: bottlerocket@latest

  # Option B: Select by tag
  # amiSelectorTerms:
  #   - tags:
  #       karpenter.sh/discovery: my-cluster
  #       environment: production

  # Option C: Select by SSM Parameter
  # amiSelectorTerms:
  #   - ssm: /aws/service/eks/optimized-ami/1.30/amazon-linux-2/recommended/image_id

  # ─── Network ──────────────────────────────────────────────────────────────
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster   # Tag your private subnets with this

  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster

  # ─── IAM ──────────────────────────────────────────────────────────────────
  # The IAM role nodes will assume (must exist)
  role: KarpenterNodeRole-my-cluster

  # ─── Storage ──────────────────────────────────────────────────────────────
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 100Gi
        volumeType: gp3
        iops: 3000
        throughput: 125
        encrypted: true
        deleteOnTermination: true

  # ─── Instance metadata ────────────────────────────────────────────────────
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 1    # Disable IMDSv1 for security
    httpTokens: required          # Enforce IMDSv2

  # ─── UserData for custom bootstrap ───────────────────────────────────────
  # For AL2023 (NodeConfig format):
  userData: |
    apiVersion: node.eks.aws/v1alpha1
    kind: NodeConfig
    spec:
      kubelet:
        config:
          maxPods: 110
          systemReserved:
            cpu: 100m
            memory: 100Mi
        flags:
          - --node-labels=custom-label=value

  # ─── Tags applied to all EC2 resources ───────────────────────────────────
  tags:
    Environment: production
    Team: platform
    ManagedBy: karpenter
```

### 3.5 NodeClaim

`NodeClaim` is an internal Karpenter resource — you don't create these directly. Karpenter creates a `NodeClaim` for each node it provisions. Useful for debugging:

```bash
# List all NodeClaims
kubectl get nodeclaims

# Describe a specific NodeClaim
kubectl describe nodeclaim <name>

# Check why a node was not provisioned
kubectl get nodeclaims -o wide
```

---

## 4. Scaling Behaviors

### Scale-Up Flow (both tools)

```
Scheduler → Pod is Pending (Unschedulable)
         → CA/Karpenter detects pending pod
         → Simulate scheduling against available/future nodes
         → CA: call ASG SetDesiredCapacity
           Karpenter: call ec2:RunInstances directly
         → Node joins cluster
         → kubelet registers node
         → Pod scheduled onto new node
```

### Scale-Down / Consolidation

**Cluster Autoscaler:**
- Periodically checks if any node has been underutilized (`< scale-down-utilization-threshold`) for `scale-down-unneeded-time`
- Checks if all pods on the node can be safely evicted and rescheduled elsewhere
- Drains and terminates the node

**Karpenter consolidation:**
- Continuously evaluates if nodes can be bin-packed onto fewer/cheaper instances
- Respects `PodDisruptionBudgets` and `do-not-disrupt` annotations
- Uses the disruption budget in `NodePool.spec.disruption.budgets`

**Prevent node disruption (Karpenter):**

```yaml
# On a Pod — block disruption for specific pods
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"

# On a Node — block all disruption on the node
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"
```

---

## 5. Best Practices

### General (applies to both)

#### Always set resource requests

```yaml
resources:
  requests:
    cpu: 250m       # ← Autoscalers use this to simulate scheduling
    memory: 256Mi   # ← Without requests, autoscalers cannot make decisions
  limits:
    cpu: 500m
    memory: 512Mi
```

#### Use PodDisruptionBudgets

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2       # or use maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```

#### Use topology spread for resilience

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: my-app
```

---

### Karpenter Best Practices

#### Use multiple NodePools for different workload types

```yaml
# nodepool-spot.yaml — for tolerant batch jobs
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-workers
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
          values: ["spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m"]
      taints:
        - key: workload-type
          value: spot
          effect: NoSchedule
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
  limits:
    cpu: "500"
```

```yaml
# nodepool-ondemand.yaml — for critical workloads
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: critical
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
          values: ["on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["m", "r"]
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 5m
    budgets:
      - nodes: "5%"
  limits:
    cpu: "200"
  weight: 100   # Higher weight = preferred
```

#### Pod configuration for Spot workloads

```yaml
spec:
  tolerations:
    - key: karpenter.sh/capacity-type
      value: spot
      operator: Equal
      effect: NoSchedule
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 1
          preference:
            matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["spot"]
  # Always use graceful termination for spot
  terminationGracePeriodSeconds: 30
```

#### Handle Spot interruptions

Karpenter automatically handles interruption via SQS (configure `settings.interruptionQueue`):
- Receives interruption warnings 2 minutes before termination
- Cordons and drains the node proactively

```bash
# Create the SQS queue for interruption handling
aws sqs create-queue --queue-name "${CLUSTER_NAME}" --attributes '{
  "MessageRetentionPeriod": "300"
}'

# Add EventBridge rules for spot interruption, rebalance, etc.
aws events put-rule --name "KarpenterInterruptionRule" \
  --event-pattern '{"source": ["aws.ec2"], "detail-type": ["EC2 Spot Instance Interruption Warning"]}'
```

#### Drift detection & node rotation

```yaml
# Enable drift in NodePool — nodes auto-replace when AMI or NodeClass changes
spec:
  template:
    spec:
      expireAfter: 720h   # Force node rotation every 30 days
```

```bash
# Manually trigger drift for a node pool (e.g., after AMI update)
kubectl annotate nodepool default \
  karpenter.sh/do-not-disrupt-  # remove protection if set

# Force immediate node replacement
kubectl delete nodeclaim <nodeclaim-name>
```

---

### Cluster Autoscaler Best Practices

#### Use `balance-similar-node-groups: true`

Ensures replicas spread across AZs. Essential for HA.

#### Set meaningful ASG min/max

```hcl
# Terraform example
resource "aws_autoscaling_group" "workers" {
  min_size         = 2     # Never go below 2 (one per AZ minimum)
  max_size         = 50
  desired_capacity = 3

  tag {
    key                 = "k8s.io/cluster-autoscaler/enabled"
    value               = "true"
    propagate_at_launch = true
  }
  tag {
    key                 = "k8s.io/cluster-autoscaler/my-cluster"
    value               = "owned"
    propagate_at_launch = true
  }
}
```

#### Prevent premature scale-down

```yaml
# For stateful pods or critical jobs
metadata:
  annotations:
    cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
```

#### Use `--skip-nodes-with-system-pods=false` carefully

Setting to `false` allows CA to scale down nodes running DaemonSet pods. Usually safe, but verify your DaemonSets are non-critical or can tolerate disruption.

---

## 6. Troubleshooting

### Common issues — Cluster Autoscaler

```bash
# Check CA logs
kubectl logs -n kube-system -l app=cluster-autoscaler --tail=100 -f

# Check CA events
kubectl get events -n kube-system | grep cluster-autoscaler

# Check why a pod is unschedulable
kubectl describe pod <pending-pod>

# Check CA status ConfigMap
kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml
```

**Common root causes:**
- Pod has `safe-to-evict: "false"` blocking scale-down
- Node group at `max_size` — increase ASG max
- Pod requests exceed any available instance type
- `PodDisruptionBudget` blocking drain
- `topologySpreadConstraints` preventing scheduling on available nodes

---

### Common issues — Karpenter

```bash
# Check Karpenter controller logs
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter --tail=200 -f

# Get all NodeClaims and their status
kubectl get nodeclaims -o wide

# Check NodePool status
kubectl get nodepool
kubectl describe nodepool default

# Check why pods are not being scheduled
kubectl get pods --field-selector=status.phase=Pending
kubectl describe pod <pending-pod>

# Check Karpenter events
kubectl get events --field-selector=source.component=karpenter -A

# Force a NodePool to re-evaluate
kubectl annotate nodepool default karpenter.sh/do-not-disrupt-
```

**Common root causes:**
- `EC2NodeClass` not found or misconfigured (`nodeClassRef` mismatch)
- IAM role lacks required permissions (`ec2:RunInstances`, etc.)
- No subnets match `subnetSelectorTerms` tags
- `limits.cpu` or `limits.memory` reached on NodePool
- `do-not-disrupt` annotation blocking consolidation
- Pod requires a node selector or taint that no NodePool provides

---

## 7. Migration: CA → Karpenter

Follow this phased approach to migrate without downtime:

### Phase 1 — Install Karpenter alongside CA

```bash
# Install Karpenter but don't create NodePools yet
helm install karpenter ...

# Keep CA running, both coexist safely
```

### Phase 2 — Create Karpenter NodePools

```yaml
# Create NodePools that DON'T overlap with existing CA node groups
# Use different labels/taints to isolate
```

### Phase 3 — Migrate workloads gradually

```yaml
# Label new deployments to prefer Karpenter-managed nodes
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          preference:
            matchExpressions:
              - key: karpenter.sh/nodepool
                operator: Exists
```

### Phase 4 — Disable CA for migrated node groups

```bash
# Set CA node group to 0 max, or remove tags
# Then uninstall CA
helm uninstall cluster-autoscaler -n kube-system
```

### Phase 5 — Remove old ASGs

Ensure all Karpenter NodePools are healthy before removing legacy ASGs.

---

## Quick Reference

### Useful kubectl commands

```bash
# Watch pending pods (trigger for autoscaling)
kubectl get pods -A --field-selector=status.phase=Pending -w

# Node resource utilization
kubectl top nodes

# Node capacity vs allocatable
kubectl get nodes -o custom-columns=\
"NAME:.metadata.name,CPU:.status.capacity.cpu,MEM:.status.capacity.memory,\
ALLOC_CPU:.status.allocatable.cpu,ALLOC_MEM:.status.allocatable.memory"

# Karpenter: list nodes by NodePool
kubectl get nodes -l karpenter.sh/nodepool=default

# Karpenter: show node provisioner details
kubectl get nodeclaims -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.providerID}{"\t"}{.status.conditions[-1].type}{"\n"}{end}'
```

### Important labels & annotations cheat sheet

| Key | Tool | Usage |
|---|---|---|
| `cluster-autoscaler.kubernetes.io/safe-to-evict` | CA | Pod annotation: `"false"` prevents eviction |
| `karpenter.sh/do-not-disrupt` | Karpenter | Pod/Node annotation: blocks disruption |
| `karpenter.sh/nodepool` | Karpenter | Node label: identifies owning NodePool |
| `karpenter.sh/capacity-type` | Karpenter | Node label: `spot` or `on-demand` |
| `karpenter.k8s.aws/instance-category` | Karpenter | Node label: `c`, `m`, `r`, `g`, etc. |
| `topology.kubernetes.io/zone` | Both | Node label: AZ-aware scheduling |
| `node.kubernetes.io/instance-type` | Both | Node label: exact instance type |

---

*Generated for Kubernetes v1.29+ / Karpenter v1.0+ / Cluster Autoscaler v1.29+*
