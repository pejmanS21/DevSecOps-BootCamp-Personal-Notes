# DevOps Runbook: Investigating Incidents Using CloudWatch and CloudTrail

## Purpose

This runbook explains how to investigate operational or security incidents in AWS by correlating:

- **CloudWatch** (metrics, logs, alarms)
- **CloudTrail** (API activity and infrastructure changes)

This procedure helps answer critical questions such as:

- What failed?
- When did it fail?
- Did someone change infrastructure before the failure?
- Who performed the change?

---

# 1. Identify the Incident

Incidents are typically triggered by:

- CloudWatch alarms
- Observability dashboards
- User reports
- Security alerts

Examples:

- Error rate suddenly increases
- Service latency spikes
- Infrastructure resource disappears
- Unauthorized IAM change

First step: determine **the time window** when the issue started.

Example:

Incident start time:  
```
2026-04-06 14:05 UTC
```

This timestamp will be used to filter logs and events.

---

# 2. Check CloudWatch Metrics

Navigate to:

```
AWS Console → CloudWatch → Metrics
```

Look for abnormal changes in metrics such as:

Typical application metrics:

- Request count
- Latency
- Error rate
- CPU usage
- Memory usage

Example indicators:

- HTTP 5xx error spike
- CPU usage suddenly jumps
- Container restart count increases

Key goal:

Determine **when the problem started** and **which component is affected**.

Example conclusion:

```
Error rate started increasing at 14:03 UTC
Service: user-api
Environment: production
```

---

# 3. Analyze CloudWatch Logs

Navigate to:

```
CloudWatch → Logs → Log Groups
```

Find the log group for the affected service.

Example:

```
/ecs/user-api-prod
```

Filter logs within the incident time window.

Example filter:

```
@timestamp >= "2026-04-06T14:00:00"
```

Look for:

- Exceptions
- Stack traces
- Connection failures
- Authentication failures
- Dependency errors

Example error:

```
Database connection timeout
```

This suggests either:

- Database issue
- Network issue
- Configuration change

At this point we suspect **something changed in infrastructure**.

Next step: check CloudTrail.

---

# 4. Inspect CloudTrail Event History

Navigate to:

```
AWS Console → CloudTrail → Event History
```

CloudTrail records **AWS API activity**, including:

- resource creation
- configuration changes
- IAM modifications
- infrastructure deployments

Filter events using:

Time range:

```
Start: 2026-04-06 13:50
End:   2026-04-06 14:10
```

Optional filters:

- Event Source
- Username
- Resource Name
- Event Name

Examples:

```
Event Source: ecs.amazonaws.com
Event Name: UpdateService
```

---

# 5. Inspect Detailed Event Entries

CloudTrail allows opening detailed event records.

Typical fields:

```
eventTime
eventName
eventSource
userIdentity
sourceIPAddress
requestParameters
responseElements
```

Example event:

```
eventName: UpdateService
userIdentity: ci-cd-role
eventTime: 14:02 UTC
```

Interpretation:

```
CI/CD pipeline updated the ECS service two minutes before errors began.
```

This strongly suggests a **bad deployment**.

---

# 6. Correlate Events Across Services

Now correlate findings:

CloudWatch:

```
Error spike: 14:03
```

CloudTrail:

```
Deployment event: 14:02
```

CloudWatch Logs:

```
Database connection errors
```

Conclusion:

```
New deployment introduced incorrect database configuration.
```

Resolution steps:

- Rollback deployment
- Restore previous configuration
- Redeploy fixed version

---

# 7. Security Incident Investigation

CloudTrail is especially valuable for **security investigations**.

Example suspicious scenario:

```
Unexpected IAM user creation
```

Filter CloudTrail:

```
Event Name: CreateUser
```

Investigate:

```
Who created it?
From which IP?
At what time?
```

Example:

```
userIdentity: admin-user
sourceIPAddress: unknown external IP
```

Response actions:

- Disable credentials
- Rotate secrets
- Review IAM policies
- Investigate access origin

---

# 8. Post‑Incident Actions

After resolving the issue:

Document:

- Root cause
- Timeline
- Impact
- Fix

Also improve monitoring:

Examples:

Add alarm:

```
ErrorRate > 5% for 5 minutes
```

Add logs for missing events.

Ensure all infrastructure changes are traceable.

---

# Terraform Example: Logging & Monitoring Infrastructure

This section demonstrates how DevOps teams automate logging and monitoring infrastructure using Terraform.

The goal aligns with the training message:

> Logging and monitoring should be automated.

---

# 1. Enable CloudTrail

CloudTrail provides AWS API activity logs.

Terraform example:

```hcl
resource "aws_s3_bucket" "cloudtrail_logs" {
  bucket = "company-cloudtrail-logs"

  lifecycle_rule {
    enabled = true

    expiration {
      days = 365
    }
  }
}

resource "aws_cloudtrail" "main_trail" {
  name                          = "main-cloudtrail"
  s3_bucket_name                = aws_s3_bucket.cloudtrail_logs.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_logging                = true
}
```

This configuration:

- Enables CloudTrail
- Logs events to S3
- Captures events across regions
- Stores logs for auditing

---

# 2. CloudWatch Log Group for Applications

Applications should send logs to CloudWatch.

Example:

```hcl
resource "aws_cloudwatch_log_group" "app_logs" {
  name              = "/ecs/user-api"
  retention_in_days = 30
}
```

Benefits:

- Centralized logs
- Searchable logs
- Integration with alarms

---

# 3. CloudWatch Metric Alarm

Create alarms to detect issues automatically.

Example: CPU utilization alarm.

```hcl
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "user-api-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = 60
  statistic           = "Average"
  threshold           = 80

  alarm_description = "Triggered when CPU exceeds 80%"
}
```

When triggered, this alarm can notify:

- SNS
- PagerDuty
- Slack

---

# 4. Log-based Alerts

You can also detect errors directly from logs.

Example metric filter:

```hcl
resource "aws_cloudwatch_log_metric_filter" "error_filter" {
  name           = "application-errors"
  log_group_name = aws_cloudwatch_log_group.app_logs.name
  pattern        = "ERROR"

  metric_transformation {
    name      = "AppErrorCount"
    namespace = "ApplicationMetrics"
    value     = "1"
  }
}
```

This converts logs into metrics for alerting.

---

# 5. Observability Architecture

Typical production architecture:

```
Applications
     │
     │ logs
     ▼
CloudWatch Logs
     │
     ├─ dashboards
     ├─ alarms
     └─ metric filters
     
CloudTrail
     │
     ▼
S3 Audit Storage
     │
     ▼
Security & Compliance Analysis
```

---

# Key Takeaways

From the training module:

- DevOps environments must **automate logging and monitoring**.
- **CloudWatch** provides operational visibility.
- **CloudTrail** provides security and audit visibility.
- **Event History** allows quick investigation of AWS API activity.
- Combining both tools enables effective **incident response and security monitoring**.

---

If you want, Pejman, I can also build the **next level DevOps version** of this:

- A **production‑grade AWS observability architecture**
- Using  
  **CloudWatch + OpenTelemetry + Prometheus + Grafana + Loki**

That’s what most **serious DevOps/SRE teams** deploy beyond basic CloudWatch.