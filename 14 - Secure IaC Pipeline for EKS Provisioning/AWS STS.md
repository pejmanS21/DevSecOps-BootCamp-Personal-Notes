## AWS Security Token Service (STS) – Overview

### What is AWS STS?

AWS Security Token Service (STS) is a web service that enables you to request **temporary, limited-privilege credentials** for AWS resources. These credentials are short-lived and are commonly used to enhance security by avoiding long-term access keys.

Instead of embedding permanent credentials in applications or sharing IAM user keys, STS allows you to **assume roles**and operate with scoped permissions for a defined duration.

---

### Why Use STS?

- **Improved Security**: No need to store long-term credentials.
- **Least Privilege Access**: Grant only the permissions required for a specific task.
- **Cross-Account Access**: Securely access resources in other AWS accounts.
- **Federation Support**: Integrate external identity providers (IdPs) like SAML or OIDC.
- **Temporary Access**: Credentials automatically expire.

---

### Core Concepts

#### 1. Temporary Security Credentials

STS provides:

- Access Key ID
- Secret Access Key
- Session Token

These credentials:

- Expire after a configurable duration (15 minutes to several hours)
- Are automatically invalidated after expiration

---

#### 2. IAM Roles

Roles define:

- A set of permissions (via policies)
- Who can assume the role (via trust policy)

When a role is assumed, STS issues temporary credentials with the role’s permissions.

---

#### 3. AssumeRole API

The most commonly used STS operation.

**Use cases:**

- Cross-account access
- Privilege escalation (within limits)
- Temporary access for applications

Example (CLI):

```
aws sts assume-role \  --role-arn arn:aws:iam::123456789012:role/MyRole \  --role-session-name my-session
```

---

#### 4. AssumeRoleWithSAML / AssumeRoleWithWebIdentity

Used for **federated access**:

- **SAML**: Enterprise identity providers (e.g., Azure AD, Okta)
- **Web Identity (OIDC)**: Mobile apps, Kubernetes (e.g., EKS IRSA)

---

#### 5. GetSessionToken

Used to obtain temporary credentials for:

- IAM users
- Multi-factor authentication (MFA)

---

#### 6. GetCallerIdentity

Returns details about the current credentials:

- AWS Account ID
- IAM user or role ARN

Useful for debugging and verification.

---

### Common Use Cases

#### Cross-Account Access

Account A allows Account B to assume a role via a trust policy.

#### Temporary Elevated Access

Developers assume a role with higher privileges only when needed.

#### CI/CD Pipelines

Pipelines assume roles dynamically instead of storing credentials.

#### Kubernetes (EKS IRSA)

Pods assume IAM roles via OIDC without storing secrets.

#### Federated Login

Users authenticate via external IdP and receive temporary AWS access.

---

### Security Best Practices

- **Use short session durations** where possible
- **Require MFA** for sensitive role assumptions
- **Restrict trust policies** to specific principals
- **Use external IDs** for third-party access
- **Log all activity via CloudTrail**
- **Avoid using root credentials entirely**

---

### Example Trust Policy

```
{  "Version": "2012-10-17",  "Statement": [    {      "Effect": "Allow",      "Principal": {        "AWS": "arn:aws:iam::111122223333:root"      },      "Action": "sts:AssumeRole"    }  ]}
```

---

### Example Flow

1. User or service requests role assumption
2. AWS STS verifies trust policy
3. STS issues temporary credentials
4. Caller uses credentials to access AWS services
5. Credentials expire automatically

---

### STS Endpoints

- Global: `https://sts.amazonaws.com`
- Regional endpoints available for latency and compliance:
    - Example: `https://sts.eu-central-1.amazonaws.com`

Using regional endpoints is recommended for:

- Reduced latency
- Better availability
- Data residency requirements

---

### Key Takeaways

- STS eliminates the need for long-lived credentials
- Enables secure, scalable access patterns
- Essential for modern AWS architectures (multi-account, federated, cloud-native)

---