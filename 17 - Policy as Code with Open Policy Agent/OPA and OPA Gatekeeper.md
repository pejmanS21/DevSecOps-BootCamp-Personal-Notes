## **Open Policy Agent (OPA) and OPA Gatekeeper**

---

## **1. What is OPA?**

**Open Policy Agent (OPA)** is an open-source, general-purpose policy engine used to enforce rules and decisions across software systems. It separates **policy logic** from application code, allowing centralized, declarative control over authorization and governance.

- Policies are written in **Rego**, a declarative language.
- OPA evaluates input data (e.g., API requests, configs) against policies and returns decisions (allow/deny, mutate, validate).
- It is **system-agnostic** and integrates with APIs, microservices, CI/CD pipelines, Kubernetes, and more.

---

## **What is OPA Gatekeeper?**

**OPA Gatekeeper** is a Kubernetes-native admission controller built on top of OPA.

- It enforces policies on Kubernetes resources.
- Uses Kubernetes **admission control** to validate or reject requests before they are applied.
- Provides a structured way to define policies via **ConstraintTemplates** and **Constraints**.

In short:

- **OPA** = general policy engine
- **Gatekeeper** = Kubernetes-specific policy enforcement layer using OPA

---

## **2. Use Cases**

### **OPA (General)**

- API authorization (RBAC/ABAC)
- Microservices access control
- CI/CD policy enforcement (e.g., prevent insecure deployments)
- Infrastructure compliance (Terraform, cloud configs)
- Data filtering and masking

### **OPA Gatekeeper (Kubernetes)**

- Enforce security best practices:
    - No privileged containers
    - Mandatory resource limits
- Governance:
    - Required labels/annotations
    - Naming conventions
- Compliance:
    - Restrict container registries
    - Enforce TLS usage
- Multi-tenancy controls:
    - Namespace isolation rules

---

## **3. How It Works**

### **OPA Workflow**

1. **Input provided** (JSON):
    - API request, config, or system state
2. **Policy evaluation**:
    - Rego rules process input
3. **Decision output**:
    - `allow = true/false` or structured result

**Example flow:**

```
Request → OPA → Policy Evaluation → Decision → Enforced by system
```

---

### **Gatekeeper Workflow (Kubernetes)**

1. User submits a resource (e.g., Pod YAML)
2. Kubernetes sends it to **Admission Controller**
3. Gatekeeper intercepts request
4. OPA evaluates against policies
5. Decision:
    - ✅ Allowed → Resource created
    - ❌ Denied → Request rejected

---

### **Key Components in Gatekeeper**

- **ConstraintTemplate**
    - Defines reusable policy logic (Rego)
- **Constraint**
    - Applies policy to specific resources

---

## **4. Benefits**

### **OPA**

- Centralized policy management
- Decouples policy from code
- Language-agnostic enforcement
- Highly flexible and extensible
- Works across environments (cloud, APIs, CI/CD)

### **Gatekeeper**

- Native Kubernetes integration
- Prevents misconfigurations before deployment
- Improves security posture
- Enforces consistency across clusters
- Supports auditing existing resources

---

## **5. Examples**

### **Example 1: OPA Policy (Allow Only Admin Users)**

**Rego:**

```rego
package example.auth

default allow = false

allow {
  input.user.role == "admin"
}
```

**Input:**

```json
{
  "user": {
    "name": "pejman",
    "role": "admin"
  }
}
```

**Output:**

```
allow = true
```

---

### **Example 2: Gatekeeper Policy – Disallow Privileged Containers**

#### **ConstraintTemplate**

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8spspprivilegedcontainer
spec:
  crd:
    spec:
      names:
        kind: K8sPSPPrivilegedContainer
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8spspprivilegedcontainer

        violation[{"msg": msg}] {
          input.review.object.spec.containers[_].securityContext.privileged == true
          msg := "Privileged containers are not allowed"
        }
```

#### **Constraint**

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sPSPPrivilegedContainer
metadata:
  name: no-privileged-containers
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
```

---

### **Example 3: Require Labels on Resources**

**Policy goal:** Every resource must have `owner` label.

**Rego (simplified):**

```rego
violation[{"msg": msg}] {
  not input.review.object.metadata.labels.owner
  msg := "Missing required label: owner"
}
```

---

### **Example 4: Restrict Container Image Registry**

Allow only images from `mycompany.com`:

```rego
violation[{"msg": msg}] {
  image := input.review.object.spec.containers[_].image
  not startswith(image, "mycompany.com/")
  msg := sprintf("Unauthorized image: %s", [image])
}
```

---

## **Summary**

- **OPA** provides a universal, declarative policy engine.
- **Gatekeeper** applies OPA policies specifically to Kubernetes.
- Together, they enable **policy-as-code**, improving security, compliance, and governance across systems.

---