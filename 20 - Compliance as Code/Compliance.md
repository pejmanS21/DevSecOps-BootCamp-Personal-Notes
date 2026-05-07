# Documentation: CIS, CIS Benchmark, AWS Config Compliance, and AWS Config Remediation with Systems Manager Change Manager

## 1. Purpose

This document explains how to use **CIS Benchmarks**, **AWS Config**, **AWS Config rules**, and **AWS Systems Manager Change Manager** to monitor, evaluate, and remediate security compliance issues in AWS environments.

The goal is to establish a repeatable process for:

1. Understanding CIS security standards.
    
2. Mapping CIS requirements to AWS security controls.
    
3. Using AWS Config to detect compliant and noncompliant AWS resources.
    
4. Reviewing AWS Config evaluation results.
    
5. Implementing remediation workflows.
    
6. Adding approval-based remediation through AWS Systems Manager Change Manager.
    

---

## 2. CIS

### 2.1 What is CIS?

**CIS** stands for **Center for Internet Security**. CIS is a nonprofit organization that publishes security best practices for operating systems, cloud platforms, network devices, applications, and other technology environments.

CIS guidance is widely used by security, compliance, DevOps, and cloud infrastructure teams to define baseline security controls.

### 2.2 Why CIS matters

CIS provides practical, implementation-focused security recommendations. These recommendations help organizations:

- Reduce misconfiguration risk.
    
- Standardize security baselines.
    
- Improve audit readiness.
    
- Align cloud infrastructure with recognized best practices.
    
- Detect insecure configurations before they become exploitable issues.
    

---

## 3. CIS Benchmark

### 3.1 What is a CIS Benchmark?

A **CIS Benchmark** is a set of security configuration recommendations for a specific technology platform.

For AWS, the relevant benchmark is the **CIS AWS Foundations Benchmark**. AWS describes this benchmark as a set of security configuration best practices for AWS, including step-by-step implementation and assessment procedures. ([AWS Documentation](https://docs.aws.amazon.com/securityhub/latest/userguide/cis-aws-foundations-benchmark.html "CIS AWS Foundations Benchmark in Security Hub CSPM - AWS Security Hub"))

### 3.2 CIS AWS Foundations Benchmark

The CIS AWS Foundations Benchmark focuses on foundational AWS account and service security controls, such as:

- AWS account security contacts.
    
- CloudTrail enablement.
    
- CloudTrail encryption and log validation.
    
- AWS Config enablement.
    
- IAM MFA requirements.
    
- IAM access key rotation.
    
- Root account protections.
    
- EC2 security group restrictions.
    
- VPC flow logging.
    
- EBS encryption.
    
- IMDSv2 enforcement.
    

AWS Security Hub CSPM currently supports multiple CIS AWS Foundations Benchmark versions, including **v5.0.0, v3.0.0, v1.4.0, and v1.2.0**. AWS recommends using **v5.0.0** to stay current with security best practices. ([AWS Documentation](https://docs.aws.amazon.com/securityhub/latest/userguide/cis-aws-foundations-benchmark.html "CIS AWS Foundations Benchmark in Security Hub CSPM - AWS Security Hub"))

### 3.3 CIS Benchmark levels

CIS controls are commonly grouped into levels:

|Level|Meaning|
|---|---|
|Level 1|Baseline security recommendations intended to reduce risk without major operational impact.|
|Level 2|More restrictive recommendations for environments requiring stronger security controls. These may require more planning and operational review.|

### 3.4 Example CIS AWS controls

Examples of CIS AWS Foundations Benchmark controls include:

|Area|Example control|
|---|---|
|Account|Security contact information should be configured.|
|CloudTrail|CloudTrail should be enabled and configured with a multi-Region trail.|
|CloudTrail|CloudTrail log file validation should be enabled.|
|AWS Config|AWS Config should be enabled and use a service-linked role.|
|IAM|MFA should be enabled for IAM users with console access.|
|IAM|Root user access keys should not exist.|
|EC2|Security groups should not allow unrestricted administrative access.|
|EC2|EC2 instances should use IMDSv2.|
|EBS|EBS default encryption should be enabled.|

AWS Security Hub’s CIS AWS Foundations Benchmark documentation lists supported controls such as CloudTrail, AWS Config, EC2, EFS, and IAM controls. ([AWS Documentation](https://docs.aws.amazon.com/securityhub/latest/userguide/cis-aws-foundations-benchmark.html "CIS AWS Foundations Benchmark in Security Hub CSPM - AWS Security Hub"))

---

# 4. AWS Config for Security Compliance

## 4.1 What is AWS Config?

**AWS Config** is an AWS service used to assess, audit, and evaluate AWS resource configurations. It records supported AWS resource configurations, tracks configuration changes, and evaluates those resources against rules.

AWS Config rules represent desired configuration states. AWS Config evaluates resources against these rules to determine whether they are compliant or noncompliant. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html?utm_source=chatgpt.com "Evaluating Resources with AWS Config Rules - AWS Config"))

## 4.2 Why use AWS Config for compliance?

AWS Config is useful for security compliance because it can:

- Continuously evaluate AWS resources.
    
- Detect configuration drift.
    
- Identify noncompliant resources.
    
- Provide compliance history.
    
- Support managed and custom rules.
    
- Trigger remediation actions.
    
- Support conformance packs for grouped compliance controls.
    

AWS Config rules are evaluated when changes occur in the AWS environment, which allows teams to detect violations quickly. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/mt/implement-aws-config-rule-remediation-with-systems-manager-change-manager/ "Implement AWS Config rule remediation with Systems Manager Change Manager | AWS Cloud Operations Blog"))

---

# 5. AWS Config Guide

## 5.1 Core AWS Config components

|Component|Description|
|---|---|
|Configuration recorder|Records configuration changes for supported AWS resources.|
|Delivery channel|Delivers configuration snapshots and history to an S3 bucket.|
|AWS Config rule|Evaluates resources against a desired configuration.|
|Managed rule|Prebuilt AWS rule for common security, operational, or compliance checks.|
|Custom rule|User-defined rule using AWS Lambda or AWS Config custom policy.|
|Compliance result|Evaluation result showing whether a resource or rule is compliant.|
|Remediation action|Action used to fix a noncompliant resource.|
|Conformance pack|Collection of AWS Config rules and remediation actions deployed together.|

## 5.2 Enable AWS Config

Recommended setup:

1. Open the **AWS Config** console.
    
2. Enable the configuration recorder.
    
3. Select the resource types to record.
    
4. Use the AWS Config service-linked role where possible.
    
5. Configure an S3 bucket for delivery.
    
6. Enable SNS notifications if required.
    
7. Confirm that AWS Config is recording resources in the required Regions.
    

Important: AWS Config can only evaluate resources that it records. For example, if a rule checks CloudTrail but CloudTrail resources are not recorded, AWS Config cannot correctly evaluate those resources. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_view-rules.html?utm_source=chatgpt.com "Viewing Details and Compliance Information for your AWS Config Rules"))

## 5.3 Add AWS Config rules

AWS Config supports many AWS managed rules. AWS describes these as managed rules used to evaluate whether resources comply with common best practices. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html "List of AWS Config Managed Rules - AWS Config"))

Common security-related AWS Config managed rules include:

|Rule|Purpose|
|---|---|
|`cloudtrail-enabled`|Checks whether CloudTrail is enabled.|
|`multi-region-cloudtrail-enabled`|Checks whether multi-Region CloudTrail is enabled.|
|`cloud-trail-log-file-validation-enabled`|Checks CloudTrail log file validation.|
|`restricted-ssh`|Checks whether security groups allow unrestricted SSH access.|
|`restricted-common-ports`|Checks whether common ports are unrestricted.|
|`s3-bucket-public-read-prohibited`|Checks whether S3 buckets allow public read access.|
|`s3-bucket-public-write-prohibited`|Checks whether S3 buckets allow public write access.|
|`encrypted-volumes`|Checks whether attached EBS volumes are encrypted.|
|`iam-user-mfa-enabled`|Checks whether IAM users have MFA enabled.|
|`iam-root-access-key-check`|Checks whether root access keys exist.|
|`access-keys-rotated`|Checks whether IAM access keys are rotated within a defined period.|

## 5.4 Use conformance packs

A **conformance pack** is a collection of AWS Config rules and remediation actions that can be deployed as a single unit to an account, Region, or across an AWS Organization. Conformance packs are defined using YAML templates and can include managed rules, custom rules, and remediation actions. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html?utm_source=chatgpt.com "Conformance Packs for AWS Config"))

Use conformance packs when you need to deploy a full compliance baseline, such as:

- CIS AWS Foundations Benchmark.
    
- PCI DSS.
    
- HIPAA-aligned checks.
    
- Internal security standards.
    
- Organization-wide cloud governance policies.
    

---

# 6. Compliant and Noncompliant Rules

## 6.1 Compliance states

AWS Config evaluates resources and rules using compliance states.

|State|Meaning|
|---|---|
|`COMPLIANT`|The resource or rule satisfies the defined condition.|
|`NON_COMPLIANT`|The resource or rule violates the defined condition.|
|`INSUFFICIENT_DATA`|AWS Config does not have enough evaluation data.|

AWS defines a resource as compliant when it complies with all AWS Config rules that evaluate it. A resource is noncompliant if it does not comply with one or more rules. A rule is compliant if all evaluated resources comply, and noncompliant if any evaluated resource does not comply. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/APIReference/API_Compliance.html?utm_source=chatgpt.com "Compliance - AWS Config"))

## 6.2 Example: compliant rule

A rule is compliant when all evaluated resources pass.

Example:

|Rule|Resource|Result|
|---|---|---|
|`s3-bucket-public-read-prohibited`|`prod-logs-bucket`|`COMPLIANT`|

Meaning:

- The S3 bucket does not allow public read access.
    
- No remediation is required.
    

## 6.3 Example: noncompliant rule

A rule is noncompliant when at least one evaluated resource fails.

Example:

|Rule|Resource|Result|
|---|---|---|
|`restricted-ssh`|`sg-0123456789abcdef0`|`NON_COMPLIANT`|

Meaning:

- The security group allows SSH from an unrestricted source such as `0.0.0.0/0`.
    
- This violates the security baseline.
    
- The resource should be remediated.
    

## 6.4 Common causes of noncompliance

|Area|Example issue|
|---|---|
|IAM|MFA not enabled for users.|
|IAM|Root access key exists.|
|EC2|Security group allows SSH from the internet.|
|EC2|Instance does not enforce IMDSv2.|
|S3|Bucket allows public read or write access.|
|CloudTrail|CloudTrail disabled or not multi-Region.|
|EBS|Volumes are not encrypted.|
|VPC|Flow logs are disabled.|
|RDS|Storage encryption is disabled.|

## 6.5 Handling noncompliance

Recommended workflow:

1. Detect noncompliant resource using AWS Config.
    
2. Classify severity.
    
3. Identify affected account, Region, and resource.
    
4. Confirm whether the finding is valid.
    
5. Decide remediation type:
    
    - Manual remediation.
        
    - Automatic remediation.
        
    - Approval-based remediation.
        
6. Apply remediation.
    
7. Re-evaluate the AWS Config rule.
    
8. Record evidence for audit.
    

---

# 7. AWS Config Remediation

## 7.1 What is remediation in AWS Config?

AWS Config remediation allows you to fix noncompliant resources evaluated by AWS Config rules.

AWS Config applies remediation using **AWS Systems Manager Automation documents**. These documents define the actions to perform on noncompliant AWS resources. AWS provides managed automation documents, and teams can also create custom automation documents. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/remediation.html "Remediating Noncompliant Resources with AWS Config - AWS Config"))

## 7.2 Remediation types

|Type|Description|Use case|
|---|---|---|
|Manual remediation|Operator reviews and starts the remediation manually.|High-risk changes or investigation required.|
|Automatic remediation|AWS Config automatically starts remediation when noncompliance is detected.|Low-risk, well-tested fixes.|
|Approval-based remediation|AWS Config starts a workflow that requires approval before execution.|Production environments or high-impact resources.|

## 7.3 Example remediation actions

|Noncompliant issue|Possible remediation|
|---|---|
|Security group allows unrestricted SSH|Remove `0.0.0.0/0` ingress rule for port 22.|
|S3 bucket allows public access|Enable S3 Block Public Access.|
|EBS volume is unencrypted|Replace with encrypted volume or enforce encryption for new volumes.|
|CloudTrail log validation disabled|Enable log file validation.|
|IAM access key too old|Rotate or deactivate old access key.|
|EC2 instance has public IP|Stop instance, remove public IP path, or move behind controlled access.|

---

# 8. Implement AWS Config Rule Remediation with Systems Manager Change Manager

## 8.1 Purpose

For production environments, fully automatic remediation may be too risky. Some remediations can interrupt services, remove access, stop instances, or change network behavior.

**AWS Systems Manager Change Manager** provides a controlled approval workflow for operational changes. AWS describes Change Manager as a tool used to request, approve, implement, and report on operational changes to application configuration and infrastructure. AWS Config can trigger a change request when it detects a noncompliant resource. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/mt/implement-aws-config-rule-remediation-with-systems-manager-change-manager/ "Implement AWS Config rule remediation with Systems Manager Change Manager | AWS Cloud Operations Blog"))

## 8.2 Architecture

Typical flow:

```text
AWS resource changes
        ↓
AWS Config evaluates resource
        ↓
AWS Config rule becomes NON_COMPLIANT
        ↓
AWS Config remediation action starts
        ↓
Systems Manager Automation document runs
        ↓
Automation creates Change Manager request
        ↓
Approver reviews request
        ↓
Approved change executes remediation
        ↓
AWS Config re-evaluates resource
        ↓
Resource becomes COMPLIANT
```

## 8.3 When to use Change Manager

Use Change Manager when remediation requires human approval.

Good use cases:

- Stopping EC2 instances.
    
- Changing security group rules in production.
    
- Disabling public access.
    
- Modifying IAM permissions.
    
- Changing RDS, EKS, or network settings.
    
- Applying changes only during maintenance windows.
    
- Producing approval evidence for audits.
    

Avoid Change Manager for low-risk fixes that are safe to automate directly, such as tagging enforcement or simple configuration corrections in non-production environments.

---

# 9. Implementation Guide: AWS Config + Change Manager Remediation

## 9.1 Prerequisites

Before implementation, confirm:

- AWS Config is enabled.
    
- Required resource types are recorded.
    
- Required AWS Config managed or custom rules exist.
    
- AWS Systems Manager is enabled.
    
- Change Manager is configured.
    
- Change templates are created.
    
- IAM roles exist for automation execution.
    
- Approvers are defined.
    
- Maintenance windows or change calendars are configured if required.
    

## 9.2 Required AWS services

|Service|Purpose|
|---|---|
|AWS Config|Detect noncompliant resources.|
|AWS Systems Manager Automation|Execute remediation logic.|
|AWS Systems Manager Change Manager|Require approval before remediation.|
|IAM|Provide permissions for automation execution.|
|CloudTrail|Audit API activity.|
|SNS / EventBridge|Optional notifications.|

## 9.3 Step 1: Create or select an AWS Config rule

Example rule:

```text
restricted-ssh
```

Purpose:

- Detects security groups that allow unrestricted SSH access.
    

AWS’s example for AWS Config rule remediation with Change Manager uses AWS Config to detect noncompliant resources and then initiates a change request that can be approved before remediation. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/mt/implement-aws-config-rule-remediation-with-systems-manager-change-manager/ "Implement AWS Config rule remediation with Systems Manager Change Manager | AWS Cloud Operations Blog"))

## 9.4 Step 2: Create an IAM role for remediation

Create an IAM role that Systems Manager Automation can assume.

Example role name:

```text
ConfigAutoRemediation
```

Trust relationship:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ssm.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Example permissions should include only the required remediation actions.

For example, if remediation removes public SSH access from a security group, permissions may include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SecurityGroupRemediation",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSecurityGroups",
        "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "*"
    },
    {
      "Sid": "StartChangeRequest",
      "Effect": "Allow",
      "Action": [
        "ssm:StartChangeRequestExecution"
      ],
      "Resource": "*"
    }
  ]
}
```

Use least privilege in production.

## 9.5 Step 3: Create a Systems Manager Automation document

The Automation document defines what remediation does.

Example remediation flow:

```text
Input: SecurityGroupId
Action 1: Create Change Manager request
Action 2: Wait for approval
Action 3: Remove unrestricted SSH ingress rule
Action 4: Report execution result
```

Example document structure:

```yaml
schemaVersion: '0.3'
description: Remediate unrestricted SSH after Change Manager approval.
assumeRole: '{{ AutomationAssumeRole }}'
parameters:
  AutomationAssumeRole:
    type: String
  SecurityGroupId:
    type: String
mainSteps:
  - name: RevokeUnrestrictedSSH
    action: aws:executeAwsApi
    inputs:
      Service: ec2
      Api: RevokeSecurityGroupIngress
      GroupId: '{{ SecurityGroupId }}'
      IpPermissions:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          IpRanges:
            - CidrIp: 0.0.0.0/0
```

In a Change Manager-based implementation, the remediation document or workflow should create or run through a change request before performing the change.

## 9.6 Step 4: Configure Change Manager

Configure Change Manager with:

|Item|Description|
|---|---|
|Change template|Defines required approvals and execution behavior.|
|Approvers|Users or groups allowed to approve remediation.|
|Change calendar|Optional control for allowed execution windows.|
|Notification settings|Optional notifications for approval requests.|
|Execution role|IAM role used by Systems Manager Automation.|

A Change Manager workflow can be configured to execute immediately after approval or during the next available maintenance window based on the change calendar. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/mt/implement-aws-config-rule-remediation-with-systems-manager-change-manager/ "Implement AWS Config rule remediation with Systems Manager Change Manager | AWS Cloud Operations Blog"))

## 9.7 Step 5: Attach remediation to AWS Config rule

In AWS Config:

1. Open **AWS Config**.
    
2. Go to **Rules**.
    
3. Select the target rule.
    
4. Choose **Manage remediation**.
    
5. Select **Automatic remediation** or manual remediation depending on the design.
    
6. Select the Systems Manager Automation document.
    
7. Map the AWS Config resource ID to the Automation document parameter.
    
8. Provide the `AutomationAssumeRole` ARN.
    
9. Save the remediation action.
    

AWS’s remediation process allows SSM documents to be associated with AWS Config rules through the console or APIs. ([AWS Documentation](https://docs.aws.amazon.com/config/latest/developerguide/remediation.html "Remediating Noncompliant Resources with AWS Config - AWS Config"))

## 9.8 Step 6: Test the workflow

Example test for `restricted-ssh`:

1. Create a test security group.
    
2. Add inbound SSH access from `0.0.0.0/0`.
    
3. Wait for AWS Config evaluation.
    
4. Confirm the rule becomes `NON_COMPLIANT`.
    
5. Confirm remediation starts.
    
6. Confirm a Change Manager request is created.
    
7. Approve the change.
    
8. Confirm the security group rule is removed.
    
9. Re-run or wait for AWS Config evaluation.
    
10. Confirm the resource becomes `COMPLIANT`.
    

## 9.9 Step 7: Monitor and audit

Monitor:

- AWS Config compliance dashboard.
    
- AWS Config rule history.
    
- Systems Manager Automation execution history.
    
- Change Manager approval history.
    
- CloudTrail API logs.
    
- Security Hub findings if Security Hub is enabled.
    

Audit evidence should include:

- Rule name.
    
- Resource ID.
    
- Noncompliant timestamp.
    
- Remediation action.
    
- Approver.
    
- Approval timestamp.
    
- Execution result.
    
- Final compliance state.
    

---

# 10. Operational Best Practices

## 10.1 Rule design

- Start with AWS managed rules.
    
- Use custom rules only when managed rules do not meet requirements.
    
- Align rules to CIS controls where possible.
    
- Use conformance packs for grouped control deployment.
    
- Apply different baselines for production and non-production accounts if required.
    

## 10.2 Remediation design

- Use automatic remediation only for low-risk changes.
    
- Use Change Manager for high-impact changes.
    
- Test remediation in non-production first.
    
- Use least-privilege IAM permissions.
    
- Log every remediation action.
    
- Include rollback steps where possible.
    
- Avoid destructive remediation without approval.
    

## 10.3 Compliance operations

- Review noncompliant resources daily or continuously through dashboards.
    
- Prioritize high-risk findings such as public access, disabled logging, missing encryption, and IAM misconfiguration.
    
- Track exceptions with expiration dates.
    
- Use AWS Organizations for multi-account governance.
    
- Use Security Hub to consolidate CIS control results.
    
- Use CloudTrail and Config history for audit evidence.
    

---

# 11. Example Compliance Workflow

```text
Control:
  CIS requires that security groups should not allow unrestricted remote administration access.

AWS Config rule:
  restricted-ssh

Detection:
  AWS Config evaluates security groups.

Noncompliant condition:
  Security group allows TCP/22 from 0.0.0.0/0.

Remediation:
  Systems Manager Automation removes unrestricted SSH ingress.

Approval:
  Change Manager requires security team approval before execution.

Evidence:
  AWS Config rule result, Change Manager approval record, Automation execution result, CloudTrail API logs.

Final state:
  Security group no longer allows unrestricted SSH and AWS Config reports COMPLIANT.
```

---

# 12. Recommended Implementation Roadmap

## Phase 1: Foundation

- Enable AWS Config in all required accounts and Regions.
    
- Enable CloudTrail.
    
- Enable Security Hub if centralized security monitoring is required.
    
- Confirm resource recording coverage.
    

## Phase 2: CIS Baseline

- Identify required CIS AWS Foundations Benchmark version.
    
- Enable relevant Security Hub CIS standard.
    
- Deploy AWS Config managed rules or conformance packs.
    
- Define severity and ownership for each control.
    

## Phase 3: Compliance Monitoring

- Create dashboards for compliant and noncompliant resources.
    
- Configure notifications for critical noncompliance.
    
- Define triage process.
    
- Create exception process.
    

## Phase 4: Remediation

- Start with manual remediation.
    
- Add automatic remediation for low-risk controls.
    
- Add Change Manager approval for high-risk controls.
    
- Document rollback procedures.
    

## Phase 5: Audit and Continuous Improvement

- Review compliance trends.
    
- Tune rules and false positives.
    
- Review remediation success rates.
    
- Periodically update CIS benchmark version.
    
- Maintain evidence for audits.
    

---

# 13. Summary

CIS Benchmarks provide recognized security baselines for AWS environments. AWS Config evaluates AWS resources against desired configurations and reports whether they are compliant or noncompliant. AWS Config remediation uses Systems Manager Automation documents to fix noncompliant resources. For sensitive production changes, Systems Manager Change Manager adds approval, scheduling, and auditability before remediation actions are executed.

A mature implementation should combine:

- CIS AWS Foundations Benchmark.
    
- AWS Config managed rules.
    
- Conformance packs.
    
- Security Hub reporting.
    
- Manual and automatic remediation.
    
- Change Manager approval workflows.
    
- CloudTrail and Config history for audit evidence.