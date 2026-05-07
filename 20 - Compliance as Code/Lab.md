
# Compliance as Code Mini‑Lab

## 1. Lab Architecture

Project structure:

```
compliance-as-code-lab/
│
├─ terraform/
│   ├─ main.tf
│   └─ variables.tf
│
├─ .github/
│   └─ workflows/
│       └─ compliance.yml
│
└─ README.md
```

Workflow:

```
Developer Commit
      │
      ▼
GitHub Actions Pipeline
      │
      ▼
Checkov Compliance Scan
      │
 ┌────┴────┐
 │         │
Fail     Pass
 │         │
Fix code  Continue
```

---

# 2. Step 1 — Create Terraform Infrastructure

Create:

```
terraform/main.tf
```

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "bad_bucket" {
  bucket = "devops-compliance-lab-public-bucket"

  tags = {
    Name = "BadBucket"
  }
}

resource "aws_s3_bucket_public_access_block" "bad_example" {
  bucket = aws_s3_bucket.bad_bucket.id

  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}
```

Important:  
This configuration **intentionally violates compliance**.

It allows public access.

---

# 3. Step 2 — Install Checkov Locally

Checkov is a compliance scanner for IaC.

Install:

```
pip install checkov
```

Verify:

```
checkov --version
```

---

# 4. Step 3 — Run Compliance Scan Locally

Run:

```
checkov -d terraform/
```

Expected output (simplified):

```
Check: CKV_AWS_21: Ensure S3 bucket does not allow public READ access
FAILED for resource: aws_s3_bucket.bad_bucket
```

Checkov maps checks to **security and compliance frameworks** such as:

- CIS Benchmarks
- AWS Security Best Practices
- PCI-like controls

This is **Compliance as Code in action**.

Infrastructure is automatically evaluated against compliance rules.

---

# 5. Step 4 — Fix the Compliance Violation

Modify Terraform:

```
terraform/main.tf
```

Secure version:

```hcl
resource "aws_s3_bucket_public_access_block" "secure_example" {
  bucket = aws_s3_bucket.bad_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Run again:

```
checkov -d terraform/
```

Now result should be:

```
PASSED
```

Pipeline would pass.

---

# 6. Step 5 — Add CI Pipeline (GitHub Actions)

Create:

```
.github/workflows/compliance.yml
```

```yaml
name: Compliance Scan

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  compliance-check:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repo
        uses: actions/checkout@v4

      - name: Install Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install Checkov
        run: |
          pip install checkov

      - name: Run Compliance Scan
        run: |
          checkov -d terraform/
```

Now every push or PR will automatically run compliance checks.

If someone commits insecure infrastructure:

Pipeline fails.

---

# 7. Step 6 — Simulate a Developer Mistake

Developer adds:

```
acl = "public-read"
```

Example:

```hcl
resource "aws_s3_bucket" "bad_bucket" {
  bucket = "devops-compliance-lab-public-bucket"
  acl    = "public-read"
}
```

Push to GitHub.

Pipeline output:

```
FAILED: CKV_AWS_20
FAILED: CKV_AWS_21
```

Pull request blocked.

Compliance rule enforced.

---

# 8. Step 7 — Generate Compliance Reports

Checkov can export reports:

```
checkov -d terraform/ -o json
```

or

```
checkov -d terraform/ -o cli -o junitxml
```

Reports can be used as **audit evidence**.

Auditors may ask:

> "Show proof infrastructure is checked for security compliance."

You provide:

- CI logs
- Checkov reports
- Git history

---

# 9. Step 8 — Advanced Extension (Real DevOps Level)

Add **OPA + Conftest** for custom rules.

Example rule:

```
policy/s3.rego
```

```rego
package terraform.s3

deny[msg] {
  input.resource_type == "aws_s3_bucket"
  input.config.acl == "public-read"

  msg := "S3 bucket must not be public"
}
```

Run:

```
conftest test terraform/
```

Now your **organization defines its own compliance policies**.

---