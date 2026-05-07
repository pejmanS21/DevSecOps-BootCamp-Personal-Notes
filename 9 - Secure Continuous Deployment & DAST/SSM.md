It's not a security best practice to open SSH port to anyone. 
Improvement is to SSH with whitelisted IP addresses to access SSH port.
In AWS, Best practice is 
- Close SSH port completely, and have no static SSH keys
- Use AWS authentication and authorization mechanism for server access

### AWS SSM

- It’s a management service that helps you manage and automate operational tasks across your AWS resources 
- `aws ssm` sub command is used to interact with AWS SSM Secure end-to-end solution that enables secure operations at scale 
- SSM includes several key features/tools


### In Action

```bash
aws ssm send-command --instance-ids "i-00fef952b853e73b9" --document-name "AWS-RunShellScript" --parameters 'commands=["echo HelloWorld"]'
```

- Output
```json
{
    "Command": {
        "CommandId": "ee90d734-7a55-4af0-8756-94c75f79a71a",
        "DocumentName": "AWS-RunShellScript",
        "DocumentVersion": "$DEFAULT",
        "Comment": "",
        "ExpiresAfter": "2023-08-03T12:45:01.120000+00:00",
        "Parameters": {
            "commands": [
                "echo HelloWorld"
            ]
        },
        "InstanceIds": [
            "i-00fef952b853e73b9"
        ],
        "Targets": [],
        "RequestedDateTime": "2023-08-03T10:45:01.120000+00:00",
        "Status": "Pending",
        "StatusDetails": "Pending",
        "OutputS3Region": "eu-west-3",
        "OutputS3BucketName": "",
        "OutputS3KeyPrefix": "",
        "MaxConcurrency": "50",
        "MaxErrors": "0",
        "TargetCount": 1,
        "CompletedCount": 0,
        "ErrorCount": 0,
        "DeliveryTimedOutCount": 0,
        "ServiceRole": "",
        "NotificationConfig": {
            "NotificationArn": "",
            "NotificationEvents": [],
            "NotificationType": ""
        },
        "CloudWatchOutputConfig": {
            "CloudWatchLogGroupName": "",
            "CloudWatchOutputEnabled": false
        },
        "TimeoutSeconds": 3600,
        "AlarmConfiguration": {
            "IgnorePollAlarmFailure": false,
            "Alarms": []
        },
        "TriggeredAlarms": []
    }
}
```

> To get `aws ssm send-command` results we use `aws ssm get-command-invocation` and passing `CommandId` from `send-command` output.

```bash
# Execute command and query for Command.CommandId in output
# save Command.CommandId as text in $COMMAND_ID
COMMAND_ID=$(aws ssm send-command --instance-ids "i-00fef952b853e73b9" --document-name "AWS-RunShellScript" --parameters 'commands=["echo HelloWorld"]' --query "Command.CommandId" --output text)

# Get command results
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "i-00fef952b853e73b9"
```

```json
{
    "CommandId": "77519365-f381-44a1-92e2-3cf7d9b053c9",
    "InstanceId": "i-00fef952b853e73b9",
    "Comment": "",
    "DocumentName": "AWS-RunShellScript",
    "DocumentVersion": "$DEFAULT",
    "PluginName": "aws:runShellScript",
    "ResponseCode": 0,
    "ExecutionStartDateTime": "2023-08-03T10:51:34.975Z",
    "ExecutionElapsedTime": "PT0.027S",
    "ExecutionEndDateTime": "2023-08-03T10:51:34.975Z",
    "Status": "Success",
    "StatusDetails": "Success",
    "StandardOutputContent": "HelloWorld\n",
    "StandardOutputUrl": "",
    "StandardErrorContent": "",
    "StandardErrorUrl": "",
    "CloudWatchOutputConfig": {
        "CloudWatchLogGroupName": "",
        "CloudWatchOutputEnabled": false
    }
}
```

> Some commands, takes more time to execute completely, so we can use `sleep` or `aws ssm wait`.

```bash
# Execute command and query for Command.CommandId in output
# save Command.CommandId as text in $COMMAND_ID
COMMAND_ID=$(aws ssm send-command --instance-ids "i-00fef952b853e73b9" --document-name "AWS-RunShellScript" --parameters 'commands=["echo HelloWorld"]' --query "Command.CommandId" --output text)

aws ssm wait --command-id "$COMMAND_ID" --instance-id "i-00fef952b853e73b9"
# Get command results
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "i-00fef952b853e73b9"
```

> The downside is `aws ssm wait` return output if command executed successfully.


