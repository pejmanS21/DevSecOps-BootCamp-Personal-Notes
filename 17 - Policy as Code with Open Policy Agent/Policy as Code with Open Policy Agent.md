

# Policy as Code with Open Policy Agent (OPA)

## Overview

Modern Kubernetes platforms already implement several security and automation mechanisms:

- **RBAC** to restrict developer access
- **GitOps tools** (e.g., ArgoCD) for automated deployments
- **DevSecOps pipelines** for vulnerability scanning

However, these controls **do not prevent invalid or insecure Kubernetes manifests from being deployed**.

Example problems:

- Deploying **privileged containers**
- Using **forbidden service types** (e.g., NodePort)
- Missing **required labels or annotations**
- Violating **internal platform policies**

To address this, organizations implement **Policy as Code**.

---

# Policy as Code

## Definition

Policy as Code is the practice of **defining and managing governance, compliance, and security policies as code** instead of manual configuration or documentation.

Policies become part of the software lifecycle.

### Characteristics

- Stored in **version control**
- **Peer reviewed** like application code
- Integrated into **CI/CD pipelines**
- **Automatically enforced**
- Provides **auditability and consistency**

This approach ensures that infrastructure and application deployments always comply with organizational standards.

---

# Open Policy Agent (OPA)

## What is OPA

**Open Policy Agent (OPA)** is an **open‑source, general‑purpose policy engine** designed for cloud‑native environments.

OPA allows systems to **make policy decisions using external policy definitions**.

Instead of embedding policy logic inside applications, the logic is centralized in OPA.

### Core capabilities

OPA can evaluate policies for:

- Kubernetes
- APIs
- Containers
- Service meshes
- Infrastructure platforms
- CI/CD pipelines

Policies in OPA are written using a declarative language called **Rego**.

---

# OPA vs OPA Gatekeeper

## OPA

- A **general-purpose policy engine**
- Can be integrated into many systems
- Flexible and extensible
- Requires custom integration

## OPA Gatekeeper

**OPA Gatekeeper** is a Kubernetes project that integrates OPA with Kubernetes admission control.

Gatekeeper:

- Runs inside the Kubernetes cluster
- Uses OPA internally
- Provides Kubernetes-native policy resources
- Simplifies policy enforcement in Kubernetes

Gatekeeper allows Kubernetes administrators to enforce policies **during resource admission**.

---

# How OPA Gatekeeper Works

Gatekeeper integrates with the **Kubernetes admission controller**.

### Typical workflow

1. **Cluster administrator defines policies**

Example policy:

> NodePort services are not allowed.

---

2. **Developer pushes Kubernetes manifests**

Example manifest:

```
kind: Service
spec:
  type: NodePort
```

---

3. **GitOps system deploys resources**

Example:

- ArgoCD synchronizes manifests from Git to the cluster.

---

4. **Kubernetes API Server evaluates the request**

Before creating the resource, the API server sends the request to **Gatekeeper**.

---

5. **Gatekeeper evaluates policies**

Gatekeeper uses OPA to evaluate the request against configured policies.

---

6. **Admission decision**

- If compliant → resource is created
- If violating policy → request is **rejected**

---

# Gatekeeper Architecture

When Gatekeeper is installed in a cluster, it creates **Custom Resource Definitions (CRDs)**.

Two key CRDs are used to define policies:

- **ConstraintTemplate**
- **Constraint**

---

# ConstraintTemplate

A **ConstraintTemplate** defines the **structure and logic of a policy**.

It acts like a **policy blueprint**.

Each ConstraintTemplate includes:

### 1. Rego Policy

The **Rego code** defines:

- What constitutes a policy violation
- The logic used to evaluate resources

---

### 2. Schema

The schema defines the **parameters allowed in constraints**.

Think of this like **function arguments** for a policy.

This allows administrators to customize how the policy behaves.

---

# Constraint

A **Constraint** is an **instance of a ConstraintTemplate**.

It tells Gatekeeper:

- Which policy to enforce
- Which resources it applies to
- What parameters to use

In other words:

ConstraintTemplate = **policy definition**

Constraint = **policy implementation**

---

## Example Concept

ConstraintTemplate:

```
K8sRequiredLabels
```

Purpose:

- Ensure certain labels exist on resources.

---

Constraint example:

- Enforce that **all namespaces must contain the label `gatekeeper`**.

The constraint references the template and defines:

- Target resource type
- Required labels

---

# Rego – OPA Policy Language

**Rego** is the domain-specific language used by OPA to define policies.

It is designed for evaluating **complex hierarchical data structures** such as JSON and Kubernetes manifests.

### Key properties

- Declarative
- Data-driven
- Focused on **policy evaluation**

Instead of writing step-by-step logic, policies describe **conditions that must be true**.

OPA evaluates these conditions against input data.

---

## Example Conceptual Rego Rule

Conceptually, a rule may express something like:

> Deny a resource if it is a Service and its type is NodePort.

OPA evaluates incoming Kubernetes objects against these rules.

---

# Why Rego Can Be Difficult

Rego is powerful but can feel unfamiliar because:

- It uses **declarative logic**
- It operates on **JSON-like data structures**
- It often uses **set-based reasoning**

For this reason, many organizations use a **Policy Library**, which provides reusable policy templates.

Examples include:

- Required labels
- Disallowed container privileges
- Restricted service types
- Enforced resource limits

---

# Key Takeaways

Policy as Code enables organizations to enforce governance automatically.

OPA provides a **general-purpose policy engine**.

OPA Gatekeeper integrates OPA with Kubernetes to enforce policies at **admission time**.

Core components of Gatekeeper policies:

- **ConstraintTemplate** → defines policy logic
- **Constraint** → applies the policy to resources
- **Rego** → language used to express policy rules

Together, they allow Kubernetes administrators to enforce **security, compliance, and operational standards automatically**.

---