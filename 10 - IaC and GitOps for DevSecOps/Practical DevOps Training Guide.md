
# Infrastructure as Code and GitOps for DevSecOps  
Practical DevOps Training Guide

Source Material: *IaC and GitOps for DevSecOps*

Audience:  
DevOps Engineers, Platform Engineers, and DevSecOps Trainees

---

# 1. Why Modern Infrastructure Requires Automation

Traditional infrastructure management relied heavily on manual operations:

- Engineers SSH into servers
- Configure services manually
- Update firewall rules by hand
- Maintain infrastructure documentation separately

This approach worked when infrastructure was small, but it becomes extremely fragile at scale.

Modern systems typically involve:

- dozens or hundreds of microservices
- multiple cloud environments
- container orchestration
- continuous deployment

Under these conditions, manual infrastructure management becomes slow, inconsistent, and insecure.

To address these challenges, modern DevOps practices rely on two fundamental concepts:

Infrastructure as Code (IaC)  
GitOps

Together, they enable automated, secure, and reproducible infrastructure management.

---

# 2. Infrastructure as Code (IaC)

Infrastructure as Code is the practice of defining and managing infrastructure through **machine-readable configuration files** instead of manual processes.

Rather than creating servers manually, engineers define infrastructure in code.

Example (Terraform):

```
resource "aws_instance" "web_server" {
  ami           = "ami-123456"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

This file describes the infrastructure. When executed, the infrastructure is automatically created.

---

# 3. Problems Without Infrastructure as Code

Before IaC became common, infrastructure management had several major limitations.

## 3.1 Slow Manual Provisioning

Manual setup requires repeated tasks:

- installing dependencies
- configuring services
- setting network rules
- provisioning servers

Provisioning a new environment might take hours or days.

IaC reduces this to minutes.

---

## 3.2 Human Error

Manual infrastructure configuration often leads to mistakes such as:

- incorrect firewall rules
- misconfigured IAM permissions
- open public access
- missing encryption settings

These misconfigurations are among the most common causes of cloud security incidents.

---

## 3.3 Environment Drift

Different environments gradually diverge when changes are applied manually.

Example:

Development environment:

- service version 1.4
- port 8080 open

Production environment:

- service version 1.2
- port 8080 closed

This leads to the classic problem:

"It worked in staging."

IaC prevents this drift by enforcing a single configuration definition.

---

## 3.4 Documentation Becomes Outdated

Manual infrastructure requires documentation describing how systems were configured.

The problem is that documentation often becomes outdated quickly.

The actual infrastructure state rarely matches the written documentation.

IaC solves this by making the **code itself the source of truth**.

---

# 4. Benefits of Infrastructure as Code

Infrastructure as Code provides several operational and security benefits.

---

## 4.1 Speed and Efficiency

Infrastructure can be deployed with a single command or pipeline.

Example:

```
terraform apply
```

This command might create:

- networks
- servers
- load balancers
- databases
- firewall rules

Entire environments can be created automatically.

---

## 4.2 Consistency and Reproducibility

Because infrastructure is defined in code, the same configuration can be applied everywhere.

This ensures identical environments across:

- development
- staging
- production

If an environment fails, it can be rebuilt quickly from the same configuration.

---

## 4.3 Infrastructure as Documentation

IaC provides transparency because infrastructure configuration is explicitly defined.

Example:

```
resource "aws_security_group" "web" {
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

This clearly shows:

- which ports are open
- which protocols are used
- which networks have access

There is no need to guess system configuration.

---

## 4.4 Automated Security Scanning

IaC code can be analyzed before deployment.

Common IaC security scanners include:

| Tool      | Purpose                                   |
| --------- | ----------------------------------------- |
| Checkov   | IaC security scanning                     |
| tfsec     | Terraform security scanning               |
| Terrascan | Policy enforcement                        |
| KICS      | Infrastructure misconfiguration detection |


These tools detect issues such as:

- public S3 buckets
- overly permissive IAM roles
- exposed databases
- missing encryption

Security checks can run automatically in CI pipelines.

---

## 4.5 Code Review and Version Control

Infrastructure changes follow the same workflow as application development.

Example workflow:

1. Engineer modifies Terraform code.
2. Changes are committed to Git.
3. A pull request is created.
4. Team members review the changes.
5. Changes are merged after approval.

This ensures infrastructure changes are reviewed before deployment.

---

# 5. What is GitOps?

GitOps extends IaC by using Git as the **central control system for infrastructure operations**.

GitOps applies development practices to infrastructure management:

- version control
- pull requests
- automated pipelines
- continuous deployment

In GitOps, the Git repository defines the **desired state of the system**.

Automation ensures the running infrastructure matches that state.

---

# 6. Core Principles of GitOps

## 6.1 Git as the Single Source of Truth

All infrastructure configuration must exist in Git.

Direct manual changes to production systems are discouraged.

Instead:

- engineers modify configuration files
- changes are committed to Git
- automation applies the change

Benefits include:

- complete change history
- auditability
- reproducibility

---

## 6.2 Declarative Infrastructure

GitOps relies on **declarative configuration**.

Declarative configuration describes the desired end state.

Example:

```
replicas: 3
```

This means the system should always run three instances.

The system automatically corrects deviations.

---

## 6.3 Automated Reconciliation

GitOps systems continuously compare:

Desired state (Git repository)  
Actual state (running infrastructure)

If differences appear, automation corrects them.

This process is called **reconciliation**.

---

## 6.4 Continuous Deployment

Once a change is merged into the main branch, deployment occurs automatically.

Example workflow:

Developer commits change  
↓  
CI pipeline validates configuration  
↓  
Security scanning runs  
↓  
GitOps controller deploys change

---

# 7. GitOps Architecture

Typical GitOps architecture includes several components.

```
Developer
   │
   │ commit
   ▼
Git Repository
   │
   │ triggers
   ▼
CI Pipeline
   │
   │ validates
   ▼
GitOps Controller
   │
   │ deploys
   ▼
Kubernetes / Cloud Infrastructure
```

The GitOps controller ensures the system always matches the repository configuration.

---

# 8. Popular GitOps Tools

Several tools implement GitOps workflows.

## ArgoCD

One of the most popular GitOps tools for Kubernetes.

Features:

- automatic deployment
- UI dashboard
- rollback capabilities
- application health monitoring

Used widely in Kubernetes environments.

---

## FluxCD

Another GitOps operator for Kubernetes.

Features:

- lightweight design
- Git-driven deployment
- automated reconciliation
- integration with Helm and Kustomize

---

## Jenkins / GitHub Actions / GitLab CI

These CI systems often work alongside GitOps.

They perform:

- IaC validation
- security scanning
- artifact building
- test execution

---

# 9. IaC + GitOps in DevSecOps

DevSecOps integrates security directly into DevOps pipelines.

IaC and GitOps provide ideal integration points for security automation.

Example pipeline:

```
Developer commits Terraform code
        │
        ▼
CI Pipeline
  - Terraform lint
  - Security scan
  - Policy checks
        │
        ▼
Pull Request Review
        │
        ▼
Merge to main
        │
        ▼
GitOps Deployment
```

Security checks occur before infrastructure changes reach production.

---

# 10. Example DevSecOps Pipeline

A typical pipeline might include the following stages.

### Stage 1 — Code Validation

Tools:

- terraform fmt
- terraform validate

---

### Stage 2 — Security Scanning

Tools:

- tfsec
- Checkov

Detects:

- open security groups
- public databases
- missing encryption

---

### Stage 3 — Policy Enforcement

Tools:

- Open Policy Agent
- Sentinel

Ensures compliance rules such as:

- encryption required
- no public storage
- restricted ports

---

### Stage 4 — Deployment

Deployment tools:

- Terraform
- ArgoCD
- Helm

---

# 11. Real Example: Terraform + GitOps Workflow

Repository structure example:

```
infra-repo
│
├── terraform
│   ├── networking
│   ├── compute
│   └── security
│
├── environments
│   ├── dev
│   ├── staging
│   └── prod
│
└── ci
    └── pipeline.yml
```

Workflow:

1. Engineer modifies infrastructure code.
2. Creates pull request.
3. CI pipeline runs validation and security scans.
4. Reviewers approve changes.
5. Merge triggers deployment pipeline.
6. Infrastructure updates automatically.

---

# 12. Security Advantages of IaC and GitOps

These approaches provide several security improvements.

Auditability  
All infrastructure changes are logged in Git.

Traceability  
Every change has an author and timestamp.

Policy Enforcement  
Security rules can be enforced automatically.

Reduced Misconfiguration  
Automated validation detects risky configurations.

Disaster Recovery  
Infrastructure can be recreated quickly from code.

---

# 13. Key Lessons for DevOps Engineers

Important takeaways:

Infrastructure should never be configured manually in modern systems.

Infrastructure definitions must be stored in version control.

Changes should go through code review.

Security checks should be automated in CI pipelines.

Git should be treated as the authoritative source of infrastructure configuration.

Automation should reconcile system state with repository configuration.