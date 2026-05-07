# Trainee Lab: Secure IaC Pipeline for EKS Provisioning

## Lab Goals

By completing this lab you will learn how to:

- Provision an **Amazon EKS cluster using Terraform**
- Structure an **IaC repository for multiple environments**
- Implement a **secure Terraform CI pipeline**
- Run **linting and security scans**
- Use **remote Terraform state**
- Deploy a basic **Kubernetes workload to EKS**

---

# Lab Architecture

You will build the following flow:

```
Developer
   │
   │ push code
   ▼
Git Repository
   │
   ▼
CI Pipeline
   ├── Terraform fmt / validate
   ├── TFLint
   ├── tfsec security scan
   ├── terraform plan
   └── terraform apply
           │
           ▼
AWS
 ├── VPC
 ├── EKS Cluster
 └── Managed Node Group
```

After provisioning:

```
kubectl → EKS → Deploy Nginx
```

---

# Lab Prerequisites

Pejman, assume the trainee machine is Linux/macOS.

Install tools:

### Terraform

```
https://developer.hashicorp.com/terraform/downloads
```

Verify:

```
terraform version
```

---

### AWS CLI

```
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
```

Configure:

```
aws configure
```

Test:

```
aws sts get-caller-identity
```

---

### kubectl

```
https://kubernetes.io/docs/tasks/tools/
```

Verify:

```
kubectl version --client
```

---

### eksctl (optional but useful)

```
https://eksctl.io/
```

---

### tflint

```
brew install tflint
```

or

```
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash
```

---

### tfsec

```
brew install tfsec
```

or

```
go install github.com/aquasecurity/tfsec/cmd/tfsec@latest
```

---

# Step 1 — Create Repository Structure

Create the project:

```
mkdir eks-secure-iac-lab
cd eks-secure-iac-lab
```

Structure:

```
eks-secure-iac-lab
│
├── modules
│   └── eks
│
├── envs
│   └── dev
│
└── ci
```

Create directories:

```
mkdir -p modules/eks
mkdir -p envs/dev
mkdir -p ci
```

---

# Step 2 — Configure Terraform Backend

We will store state in **S3 + DynamoDB**.

Create bucket:

```
aws s3api create-bucket \
  --bucket pejman-terraform-state-lab \
  --region us-east-1
```

Create lock table:

```
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

---

# Step 3 — Dev Environment Terraform

File:

```
envs/dev/backend.tf
```

```
terraform {
  backend "s3" {
    bucket         = "pejman-terraform-state-lab"
    key            = "eks/dev/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

---

# Step 4 — EKS Terraform Module

File:

```
modules/eks/main.tf
```

Example minimal EKS setup using the **official Terraform EKS module**.

```
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = var.cluster_name
  cluster_version = "1.29"

  vpc_id  = var.vpc_id
  subnet_ids = var.subnets

  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      min_size       = 2
      max_size       = 3
      desired_size   = 2
    }
  }
}
```

---

### Variables

File:

```
modules/eks/variables.tf
```

```
variable "cluster_name" {}
variable "vpc_id" {}
variable "subnets" {
  type = list(string)
}
```

---

# Step 5 — Dev Environment Configuration

File:

```
envs/dev/main.tf
```

```
provider "aws" {
  region = "us-east-1"
}

module "eks" {
  source = "../../modules/eks"

  cluster_name = "eks-dev-lab"

  vpc_id  = "YOUR_VPC_ID"
  subnets = [
    "YOUR_SUBNET_1",
    "YOUR_SUBNET_2"
  ]
}
```

For the lab you can quickly get values:

```
aws ec2 describe-vpcs
aws ec2 describe-subnets
```

---

# Step 6 — Initialize Terraform

Inside the environment folder:

```
cd envs/dev
```

Initialize:

```
terraform init
```

Check formatting:

```
terraform fmt
```

Validate:

```
terraform validate
```

---

# Step 7 — Linting (TFLint)

Run:

```
tflint
```

This will detect:

- deprecated arguments
- AWS best practice violations
- invalid configurations

---

# Step 8 — Security Scan (tfsec)

Run:

```
tfsec .
```

Example findings may include:

- cluster logging not enabled
- encryption not configured
- open security groups

In real pipelines **high severity fails the pipeline**.

---

# Step 9 — Terraform Plan

Run:

```
terraform plan
```

Terraform will show:

```
+ aws_eks_cluster
+ aws_eks_node_group
+ security groups
+ IAM roles
```

This preview is critical because **the pipeline reviewers inspect this**.

---

# Step 10 — Apply Infrastructure

Run:

```
terraform apply
```

Provisioning time:

```
~10–15 minutes
```

Resources created:

- EKS cluster
- node group
- security groups
- IAM roles

---

# Step 11 — Configure kubectl

Update kubeconfig:

```
aws eks update-kubeconfig \
  --region us-east-1 \
  --name eks-dev-lab
```

Verify:

```
kubectl get nodes
```

You should see something like:

```
ip-10-0-1-23   Ready
ip-10-0-2-45   Ready
```

---

# Step 12 — Deploy a Test Application

Deploy nginx:

```
kubectl create deployment nginx --image=nginx
```

Expose service:

```
kubectl expose deployment nginx --port=80 --type=LoadBalancer
```

Check:

```
kubectl get svc
```

AWS will create an **ELB** automatically.

---

# Step 13 — Simulate a Pipeline Change

Edit Terraform:

```
modules/eks/main.tf
```

Change node count:

```
desired_size = 3
```

Run again:

```
terraform plan
```

Output:

```
~ update node group
```

Apply:

```
terraform apply
```

Now verify:

```
kubectl get nodes
```

---

# Step 14 — Destroy Lab (Important)

To avoid AWS charges:

```
terraform destroy
```

---

# What the Trainee Should Understand

After this lab the trainee should clearly understand:

### IaC Concepts

- Terraform modules
- environment separation
- remote state

### CI Pipeline Concepts

Pipeline should run:

```
terraform fmt
terraform validate
tflint
tfsec
terraform plan
terraform apply
```

### EKS Architecture

- Control plane
- Node groups
- IAM roles
- Networking

### Security

- security scanning
- secrets management
- least privilege

---