# Istio Service Mesh Implementation Guide

## Scope

This document covers:

1. Installing Istio in a Kubernetes cluster
    
2. Configuring traffic routing
    
3. Configuring a secure gateway
    
4. mTLS deep dive
    
5. Authorization in Istio deep dive
    
6. Istio policies vs Kubernetes NetworkPolicies
    
7. Configuring AuthorizationPolicies
    

The examples assume:

```text
Namespace: production
Application services:
- frontend
- reviews
- payments
- orders
```

Istio examples use the current `networking.istio.io/v1` and `security.istio.io/v1` APIs where applicable. Istio’s current documentation recommends `istioctl`, Helm, or other supported install methods, and documents `VirtualService`, `DestinationRule`, `Gateway`, `PeerAuthentication`, and `AuthorizationPolicy` as core configuration resources. ([Istio](https://istio.io/latest/docs/setup/install/?utm_source=chatgpt.com "Istio / Installation Guides"))

---

# 1. Install Istio in a Kubernetes Cluster

## 1.1 Prerequisites

Required:

```bash
kubectl version --client
kubectl cluster-info
```

You need:

```text
- A running Kubernetes cluster
- kubectl access with admin permissions
- istioctl installed locally
- A CNI that supports Kubernetes networking
```

For production, avoid installing directly into a shared cluster without first deciding:

```text
- Sidecar mode or ambient mode
- Namespace onboarding process
- mTLS rollout plan
- Ingress and egress model
- Observability stack
- GitOps ownership model
```

---

## 1.2 Download Istio

```bash
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH="$PWD/bin:$PATH"
```

Verify:

```bash
istioctl version
```

---

## 1.3 Install Istio Using `istioctl`

For local testing:

```bash
istioctl install --set profile=demo -y
```

For a more production-oriented baseline:

```bash
istioctl install --set profile=default -y
```

The `demo` profile is useful for learning because it installs commonly used components. The `default` profile is a better starting point for real environments because you should explicitly tune gateways, telemetry, resource requests, and security settings. Istio documents installation profiles and recommends choosing the install guide and profile based on the deployment model. ([Istio](https://istio.io/latest/docs/setup/install/?utm_source=chatgpt.com "Istio / Installation Guides"))

Check installed components:

```bash
kubectl get pods -n istio-system
```

Expected output:

```text
NAME                                    READY   STATUS    RESTARTS
istiod-xxxxx                            1/1     Running   0
istio-ingressgateway-xxxxx              1/1     Running   0
```

---

## 1.4 Enable Istio for a Namespace

Create an application namespace:

```bash
kubectl create namespace production
```

Enable automatic sidecar injection:

```bash
kubectl label namespace production istio-injection=enabled
```

Deploy workloads:

```bash
kubectl apply -n production -f app.yaml
```

Check that sidecars were injected:

```bash
kubectl get pods -n production
```

Expected sidecar mode result:

```text
NAME                         READY
frontend-xxxxx               2/2
reviews-v1-xxxxx             2/2
reviews-v2-xxxxx             2/2
payments-xxxxx               2/2
```

`2/2` means:

```text
1 application container
1 istio-proxy sidecar container
```

---

## 1.5 Verify Proxy Configuration

```bash
istioctl proxy-status
```

Inspect a specific workload:

```bash
istioctl proxy-config clusters deploy/frontend -n production
istioctl proxy-config routes deploy/frontend -n production
istioctl proxy-config listeners deploy/frontend -n production
```

---

# 2. Configure Traffic Routing

Istio traffic routing is mainly controlled by:

```text
VirtualService
DestinationRule
Gateway
ServiceEntry
```

Istio’s traffic management documentation describes `VirtualService` as the resource for routing rules and `DestinationRule` as the resource for policies applied after a destination has been selected, such as subsets, load balancing, and connection behavior. ([Istio](https://istio.io/latest/docs/concepts/traffic-management/?utm_source=chatgpt.com "Istio / Traffic Management"))

---

## 2.1 Example Application Model

Assume this service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: reviews
  namespace: production
spec:
  selector:
    app: reviews
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

Two versions:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviews-v1
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: reviews
      version: v1
  template:
    metadata:
      labels:
        app: reviews
        version: v1
    spec:
      serviceAccountName: reviews
      containers:
        - name: reviews
          image: example/reviews:v1
          ports:
            - containerPort: 8080
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reviews-v2
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: reviews
      version: v2
  template:
    metadata:
      labels:
        app: reviews
        version: v2
    spec:
      serviceAccountName: reviews
      containers:
        - name: reviews
          image: example/reviews:v2
          ports:
            - containerPort: 8080
```

---

## 2.2 DestinationRule: Define Service Subsets

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: production
spec:
  host: reviews.production.svc.cluster.local
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

This tells Istio:

```text
reviews subset v1 = Pods with label version=v1
reviews subset v2 = Pods with label version=v2
```

Apply:

```bash
kubectl apply -f destinationrule-reviews.yaml
```

---

## 2.3 VirtualService: Route All Traffic to v1

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Apply:

```bash
kubectl apply -f virtualservice-reviews-v1.yaml
```

Use this when you want a stable baseline before introducing new versions.

---

## 2.4 Canary Routing: 90% v1, 10% v2

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
          weight: 90
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v2
          weight: 10
```

Apply:

```bash
kubectl apply -f virtualservice-reviews-canary.yaml
```

Rollout pattern:

```text
v2: 10%
v2: 25%
v2: 50%
v2: 100%
```

This lets you gradually shift traffic without changing Kubernetes Services or application code.

---

## 2.5 Header-Based Routing

Route requests from a specific user to `v2`:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - match:
        - headers:
            end-user:
              exact: pejman
      route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v2
    - route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Use cases:

```text
- Internal testing
- Beta users
- A/B testing
- Feature preview
```

---

## 2.6 Path-Based Routing

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: frontend
  namespace: production
spec:
  hosts:
    - frontend.production.svc.cluster.local
  http:
    - match:
        - uri:
            prefix: /api/v2
      route:
        - destination:
            host: frontend.production.svc.cluster.local
            subset: v2
    - route:
        - destination:
            host: frontend.production.svc.cluster.local
            subset: v1
```

---

## 2.7 Timeouts

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - timeout: 2s
      route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Use timeouts to avoid indefinite waits between services.

---

## 2.8 Retries

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - retries:
        attempts: 3
        perTryTimeout: 1s
        retryOn: 5xx,gateway-error,connect-failure,refused-stream
      route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Use retries carefully.

Avoid retries for non-idempotent operations unless the application supports idempotency keys:

```text
- payment creation
- order creation
- account mutation
- inventory decrement
```

---

## 2.9 Fault Injection

Inject delay into 10% of requests:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - fault:
        delay:
          percentage:
            value: 10
          fixedDelay: 5s
      route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Inject HTTP 500 into 5% of requests:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - fault:
        abort:
          percentage:
            value: 5
          httpStatus: 500
      route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
```

Use this to test resilience, client behavior, alerting, and graceful degradation.

---

# 3. Configure a Secure Gateway

Istio can expose services through an ingress gateway. A secure gateway usually terminates HTTPS at the gateway and routes traffic to services inside the mesh.

Istio documents secure ingress with HTTPS and mutual TLS examples, and notes that Istio supports both Kubernetes Gateway API and Istio configuration APIs for ingress traffic management. ([Istio](https://istio.io/latest/docs/tasks/traffic-management/ingress/secure-ingress/?utm_source=chatgpt.com "Istio / Secure Gateways"))

---

## 3.1 Create TLS Certificate Secret

For production, use certificates from a trusted CA or cert-manager.

Example using an existing certificate:

```bash
kubectl create secret tls frontend-credential \
  -n istio-system \
  --cert=frontend.example.com.crt \
  --key=frontend.example.com.key
```

Secret must be in the namespace where the ingress gateway runs, commonly:

```text
istio-system
```

---

## 3.2 Gateway with HTTPS Termination

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: frontend-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 443
        name: https
        protocol: HTTPS
      hosts:
        - frontend.example.com
      tls:
        mode: SIMPLE
        credentialName: frontend-credential
```

Important:

```text
tls.mode: SIMPLE
```

means the gateway terminates TLS from external clients.

---

## 3.3 Bind Gateway to VirtualService

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: frontend
  namespace: production
spec:
  hosts:
    - frontend.example.com
  gateways:
    - frontend-gateway
  http:
    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: frontend.production.svc.cluster.local
            port:
              number: 80
```

Apply:

```bash
kubectl apply -f gateway-frontend.yaml
kubectl apply -f virtualservice-frontend-gateway.yaml
```

---

## 3.4 Optional HTTP to HTTPS Redirect

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: frontend-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - frontend.example.com
      tls:
        httpsRedirect: true

    - port:
        number: 443
        name: https
        protocol: HTTPS
      hosts:
        - frontend.example.com
      tls:
        mode: SIMPLE
        credentialName: frontend-credential
```

---

## 3.5 Gateway with Mutual TLS from External Client

Use this when external clients must present client certificates.

Create CA secret:

```bash
kubectl create secret generic frontend-mtls-credential \
  -n istio-system \
  --from-file=tls.key=frontend.example.com.key \
  --from-file=tls.crt=frontend.example.com.crt \
  --from-file=ca.crt=client-ca.crt
```

Gateway:

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: frontend-mtls-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 443
        name: https-mtls
        protocol: HTTPS
      hosts:
        - frontend.example.com
      tls:
        mode: MUTUAL
        credentialName: frontend-mtls-credential
```

This requires clients to present a certificate signed by the configured CA.

---

# 4. mTLS Deep Dive

## 4.1 What mTLS Does

mTLS means both sides authenticate each other:

```text
Client verifies server identity.
Server verifies client identity.
Traffic is encrypted.
```

In Istio sidecar mode:

```text
frontend app
  ↓ plaintext localhost
frontend Envoy sidecar
  ↓ encrypted mTLS
reviews Envoy sidecar
  ↓ plaintext localhost
reviews app
```

The application does not usually need to implement TLS itself. The sidecar proxies handle mesh-to-mesh encryption.

---

## 4.2 Istio Identity Model

Istio identity is based on workload identity.

Typical SPIFFE-style identity format:

```text
cluster.local/ns/production/sa/frontend
```

This means:

```text
Trust domain: cluster.local
Namespace: production
ServiceAccount: frontend
```

Best practice:

```text
Use one Kubernetes ServiceAccount per application.
Do not run all workloads with the default ServiceAccount.
```

Example:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: frontend
  namespace: production
```

Deployment:

```yaml
spec:
  template:
    spec:
      serviceAccountName: frontend
```

---

## 4.3 PeerAuthentication

`PeerAuthentication` controls whether workloads accept plaintext, mTLS, or both. Istio documents `PeerAuthentication`with namespace-level and mesh-level examples, including `STRICT` mode for requiring mTLS. ([Istio](https://istio.io/latest/docs/reference/config/security/peer_authentication/?utm_source=chatgpt.com "Istio / PeerAuthentication"))

Modes:

```text
STRICT      Accept only Istio mTLS
PERMISSIVE  Accept both plaintext and mTLS
DISABLE     Disable mTLS
UNSET       Inherit from parent scope
```

---

## 4.4 Namespace-Wide STRICT mTLS

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

Apply:

```bash
kubectl apply -f peerauthentication-strict.yaml
```

This requires all workloads in `production` to use mTLS.

---

## 4.5 Workload-Specific mTLS

Require mTLS only for `payments`:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: payments-strict
  namespace: production
spec:
  selector:
    matchLabels:
      app: payments
  mtls:
    mode: STRICT
```

---

## 4.6 Port-Level mTLS

Disable mTLS for a specific port:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: payments-port-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: payments
  mtls:
    mode: STRICT
  portLevelMtls:
    8080:
      mode: DISABLE
```

Use this only when a workload or protocol cannot support mesh mTLS.

---

## 4.7 DestinationRule TLS Modes

`PeerAuthentication` controls what a server accepts.

`DestinationRule` can control how clients connect to destinations.

Example:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-mtls
  namespace: production
spec:
  host: reviews.production.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

Common TLS modes:

```text
ISTIO_MUTUAL  Use Istio-managed mTLS certificates
DISABLE       Do not use TLS
SIMPLE        Originate TLS to upstream
MUTUAL        Originate mTLS using provided certificates
```

In most modern Istio setups, automatic mTLS is commonly used, so explicit `DestinationRule` TLS settings are not always necessary. Use explicit rules when you need precise behavior or are debugging traffic.

---

## 4.8 mTLS Rollout Strategy

Recommended rollout:

```text
1. Enable Istio injection.
2. Deploy workloads with sidecars.
3. Start with PERMISSIVE mode.
4. Verify service-to-service communication.
5. Check telemetry and proxy status.
6. Move low-risk namespaces to STRICT.
7. Move production namespaces to STRICT.
8. Add AuthorizationPolicies.
```

Permissive mode example:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: PERMISSIVE
```

---

## 4.9 Verify mTLS

Check authentication policy:

```bash
istioctl authn tls-check deploy/frontend.production
```

Check proxy secrets:

```bash
istioctl proxy-config secret deploy/frontend -n production
```

Check service communication:

```bash
kubectl exec -n production deploy/frontend -c frontend -- \
  curl -s http://reviews
```

---

# 5. Authorization in Istio: Deep Dive

## 5.1 What AuthorizationPolicy Does

`AuthorizationPolicy` controls whether a request is allowed or denied.

It can match on:

```text
- Source principal
- Source namespace
- Source IP
- Request path
- HTTP method
- Host
- Port
- JWT claims
- Destination workload labels
```

Istio AuthorizationPolicy supports `CUSTOM`, `DENY`, and `ALLOW` actions. If multiple action types apply, Istio evaluates `CUSTOM`first, then `DENY`, then `ALLOW`. ([Istio](https://istio.io/latest/docs/reference/config/security/authorization-policy/?utm_source=chatgpt.com "Istio / Authorization Policy"))

---

## 5.2 Authorization Evaluation Model

Simplified evaluation:

```text
1. If CUSTOM policy matches and external auth denies, deny.
2. If DENY policy matches, deny.
3. If ALLOW policies exist for workload:
   - allow only matching requests
   - deny non-matching requests
4. If no ALLOW policy exists for workload:
   - allow by default
```

Important consequence:

```text
Creating one ALLOW policy for a workload changes that workload from allow-by-default to allow-only-matching.
```

---

## 5.3 AuthorizationPolicy Structure

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: example
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
      to:
        - operation:
            methods: ["GET"]
            paths: ["/reviews/*"]
```

Main sections:

```text
selector  Target workload
action    ALLOW, DENY, CUSTOM, AUDIT
rules     Conditions that must match
from      Source identity
to        Destination operation
when      Extra conditions, such as JWT claims
```

---

## 5.4 Source-Based Authorization

Allow only `frontend` to call `reviews`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend-to-reviews
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
```

---

## 5.5 Namespace-Based Authorization

Allow calls from any workload in the `production` namespace:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-production-namespace
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            namespaces:
              - production
```

This is easier but less strict than service-account-based authorization.

---

## 5.6 Method and Path Authorization

Allow only `GET /reviews/*`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-read-reviews
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - to:
        - operation:
            methods: ["GET"]
            paths: ["/reviews/*"]
```

Use HTTP path and method matching only for HTTP-aware traffic. For raw TCP traffic, HTTP attributes are unavailable.

---

## 5.7 Explicit Deny

Deny access to admin paths:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-admin-paths
  namespace: production
spec:
  selector:
    matchLabels:
      app: frontend
  action: DENY
  rules:
    - to:
        - operation:
            paths: ["/admin/*"]
```

Because `DENY` is evaluated before `ALLOW`, this blocks matching requests even if another policy allows them. ([Istio](https://istio.io/latest/docs/reference/config/security/authorization-policy/?utm_source=chatgpt.com "Istio / Authorization Policy"))

---

## 5.8 JWT-Based Authorization

First configure JWT authentication:

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: frontend-jwt
  namespace: production
spec:
  selector:
    matchLabels:
      app: frontend
  jwtRules:
    - issuer: "https://issuer.example.com"
      jwksUri: "https://issuer.example.com/.well-known/jwks.json"
```

Then require a claim:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-admin-role
  namespace: production
spec:
  selector:
    matchLabels:
      app: frontend
  action: ALLOW
  rules:
    - when:
        - key: request.auth.claims[role]
          values: ["admin"]
```

This is useful at ingress or internal service boundaries where JWTs are propagated.

---

# 6. Istio Policies vs Kubernetes NetworkPolicies

## 6.1 Main Difference

Kubernetes NetworkPolicy controls network reachability at L3/L4.

Istio AuthorizationPolicy controls service access at L4/L7 using workload identity and request attributes.

Kubernetes documentation describes NetworkPolicies as additive: when policies select a Pod, the allowed connections are the union of matching policies, and ordering does not affect the result. ([Kubernetes](https://kubernetes.io/docs/concepts/services-networking/network-policies/?utm_source=chatgpt.com "Network Policies - Kubernetes"))

---

## 6.2 Comparison Table

|Area|Kubernetes NetworkPolicy|Istio AuthorizationPolicy|
|---|---|---|
|Layer|L3/L4|L4/L7|
|Identity|Pod labels, namespaces, IP blocks|ServiceAccount identity, namespace, principal, JWT claims|
|HTTP awareness|No|Yes|
|Path-based control|No|Yes|
|Method-based control|No|Yes|
|mTLS identity|No|Yes|
|Requires CNI support|Yes|Requires Istio data plane|
|Default behavior|Allow all unless policy selects Pod|Allow all unless ALLOW policy applies to workload|
|Deny semantics|No explicit deny in native NetworkPolicy|Explicit DENY supported|
|Best for|Network segmentation|Service-to-service authorization|

---

## 6.3 Example Kubernetes NetworkPolicy

Allow traffic to `reviews` only from Pods labeled `app=frontend`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-reviews
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: reviews
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

This controls packet-level access, not service identity.

A malicious or compromised Pod with the same label could match unless label governance is strong.

---

## 6.4 Equivalent Istio AuthorizationPolicy

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend-to-reviews
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
```

This uses cryptographic workload identity from mTLS instead of only Pod labels.

---

## 6.5 Use Both Together

Recommended production approach:

```text
Use Kubernetes NetworkPolicies for baseline network segmentation.
Use Istio AuthorizationPolicies for service identity and L7 access control.
```

Example layering:

```text
NetworkPolicy:
- Only allow traffic between approved namespaces and Pods.

Istio AuthorizationPolicy:
- Only allow frontend ServiceAccount to call reviews.
- Only allow GET /reviews/*.
- Deny /admin/*.
- Require JWT claim role=admin for privileged routes.
```

---

## 6.6 When to Use Kubernetes NetworkPolicy

Use NetworkPolicy when you need:

```text
- Namespace isolation
- Pod-level ingress control
- Pod-level egress control
- Blocking direct traffic outside mesh policy
- Defense-in-depth below Istio
- Protection for non-mesh workloads
```

---

## 6.7 When to Use Istio AuthorizationPolicy

Use Istio AuthorizationPolicy when you need:

```text
- Service identity-based authorization
- mTLS-backed access control
- HTTP method/path authorization
- JWT claim-based authorization
- Explicit deny rules
- Mesh-wide service-to-service policy
```

---

# 7. Configure Authorization Policies

This section gives a practical authorization rollout pattern.

---

## 7.1 Step 1: Use Dedicated ServiceAccounts

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: frontend
  namespace: production
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: reviews
  namespace: production
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments
  namespace: production
```

Deployments:

```yaml
spec:
  template:
    spec:
      serviceAccountName: frontend
```

```yaml
spec:
  template:
    spec:
      serviceAccountName: reviews
```

```yaml
spec:
  template:
    spec:
      serviceAccountName: payments
```

---

## 7.2 Step 2: Enforce STRICT mTLS

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

Without mTLS, source principal-based authorization is not reliable.

---

## 7.3 Step 3: Start With One Service

Start with `reviews`.

Allow `frontend` to call `reviews`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-allow-frontend
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
```

Apply:

```bash
kubectl apply -f reviews-allow-frontend.yaml
```

Test allowed path:

```bash
kubectl exec -n production deploy/frontend -c frontend -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://reviews
```

Test denied caller:

```bash
kubectl exec -n production deploy/orders -c orders -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://reviews
```

Expected:

```text
frontend -> reviews: allowed
orders -> reviews: denied
```

---

## 7.4 Step 4: Add HTTP Method and Path Constraints

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-allow-read-from-frontend
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
      to:
        - operation:
            methods: ["GET"]
            paths: ["/reviews", "/reviews/*"]
```

This allows:

```text
GET /reviews
GET /reviews/123
```

It denies:

```text
POST /reviews
DELETE /reviews/123
```

---

## 7.5 Step 5: Deny Sensitive Paths

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-deny-admin
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: DENY
  rules:
    - to:
        - operation:
            paths: ["/admin", "/admin/*"]
```

This denial takes precedence over ALLOW policies.

---

## 7.6 Step 6: Configure Payments Access

Only `orders` may call `payments`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-orders
  namespace: production
spec:
  selector:
    matchLabels:
      app: payments
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/orders
      to:
        - operation:
            methods: ["POST"]
            paths: ["/payments", "/payments/*"]
```

This is a typical service-to-service authorization model:

```text
frontend -> reviews: allowed
frontend -> payments: denied
orders -> payments: allowed
reviews -> payments: denied
```

---

## 7.7 Step 7: Deny Cross-Namespace Access

Example: deny access from `dev` namespace to production workloads.

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-dev-to-production
  namespace: production
spec:
  action: DENY
  rules:
    - from:
        - source:
            namespaces:
              - dev
```

This applies to all workloads in the `production` namespace because there is no selector.

---

## 7.8 Step 8: Default Deny Pattern

To make a workload deny-by-default, create a specific ALLOW policy for it.

Example for `payments`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-nothing
  namespace: production
spec:
  selector:
    matchLabels:
      app: payments
  action: ALLOW
  rules: []
```

Then add explicit allows.

Alternative: use only specific ALLOW policies and avoid an empty one if your policy set is clear.

---

## 7.9 Step 9: Test Authorization

Use curl from different workloads:

```bash
kubectl exec -n production deploy/frontend -c frontend -- \
  curl -i http://reviews/reviews
```

```bash
kubectl exec -n production deploy/orders -c orders -- \
  curl -i http://reviews/reviews
```

Check proxy logs:

```bash
kubectl logs -n production deploy/reviews-v1 -c istio-proxy
```

Inspect authorization config:

```bash
istioctl proxy-config listeners deploy/reviews-v1 -n production
istioctl proxy-config routes deploy/reviews-v1 -n production
```

---

# 8. Complete Example: Secure Production Namespace

## 8.1 Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    istio-injection: enabled
```

---

## 8.2 ServiceAccounts

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: frontend
  namespace: production
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: reviews
  namespace: production
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders
  namespace: production
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments
  namespace: production
```

---

## 8.3 Enforce mTLS

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

---

## 8.4 Reviews Authorization

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-allow-frontend
  namespace: production
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/frontend
      to:
        - operation:
            methods: ["GET"]
            paths: ["/reviews", "/reviews/*"]
```

---

## 8.5 Payments Authorization

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-orders
  namespace: production
spec:
  selector:
    matchLabels:
      app: payments
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/production/sa/orders
      to:
        - operation:
            methods: ["POST"]
            paths: ["/payments", "/payments/*"]
```

---

## 8.6 Deny Admin Paths

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-admin-paths
  namespace: production
spec:
  action: DENY
  rules:
    - to:
        - operation:
            paths: ["/admin", "/admin/*"]
```

---

## 8.7 Traffic Routing

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: production
spec:
  host: reviews.production.svc.cluster.local
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: production
spec:
  hosts:
    - reviews.production.svc.cluster.local
  http:
    - route:
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v1
          weight: 90
        - destination:
            host: reviews.production.svc.cluster.local
            subset: v2
          weight: 10
```

---

## 8.8 Secure Gateway

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: frontend-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - frontend.example.com
      tls:
        httpsRedirect: true

    - port:
        number: 443
        name: https
        protocol: HTTPS
      hosts:
        - frontend.example.com
      tls:
        mode: SIMPLE
        credentialName: frontend-credential
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: frontend-gateway-route
  namespace: production
spec:
  hosts:
    - frontend.example.com
  gateways:
    - frontend-gateway
  http:
    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: frontend.production.svc.cluster.local
            port:
              number: 80
```

---

# 9. Recommended Repository Structure

```text
platform/
└── istio/
    ├── base/
    │   ├── namespace.yaml
    │   ├── peerauthentication.yaml
    │   └── serviceaccounts.yaml
    ├── traffic/
    │   ├── destinationrules/
    │   └── virtualservices/
    ├── gateways/
    │   ├── frontend-gateway.yaml
    │   └── frontend-virtualservice.yaml
    ├── security/
    │   ├── authorizationpolicies/
    │   ├── requestauthentication/
    │   └── peerauthentication/
    └── networkpolicies/
```

---

# 10. Operational Checklist

## Installation

```text
[ ] Istio installed with selected profile
[ ] istiod healthy
[ ] ingress gateway healthy
[ ] namespace injection enabled
[ ] workloads show 2/2 containers
[ ] istioctl proxy-status clean
```

## Traffic Management

```text
[ ] DestinationRules define subsets
[ ] VirtualServices define default routes
[ ] Canary routing tested
[ ] Timeouts configured
[ ] Retries configured only for safe operations
[ ] Fault injection tested outside production first
```

## Gateway Security

```text
[ ] TLS secret exists in gateway namespace
[ ] HTTP redirects to HTTPS
[ ] Gateway hosts are explicit
[ ] VirtualService binds to correct Gateway
[ ] Certificates rotate automatically if possible
```

## mTLS

```text
[ ] Workloads use dedicated ServiceAccounts
[ ] mTLS starts in PERMISSIVE mode
[ ] STRICT mTLS tested per namespace
[ ] PeerAuthentication applied
[ ] Source principals verified
```

## Authorization

```text
[ ] AuthorizationPolicies target workloads with selectors
[ ] ALLOW policies are service-account based
[ ] DENY policies protect sensitive paths
[ ] JWT authorization used where needed
[ ] Policy behavior tested from allowed and denied clients
```

## Defense in Depth

```text
[ ] Kubernetes NetworkPolicies used for baseline segmentation
[ ] Istio AuthorizationPolicies used for identity-aware access
[ ] Non-mesh workloads are still protected by NetworkPolicies
```

---

# 11. Key Takeaways

Istio should be treated as a platform security and traffic-management layer, not just a proxy injector.

Use it for:

```text
- Secure service-to-service communication
- mTLS-backed workload identity
- Canary and progressive delivery
- Gateway TLS termination
- Service-level authorization
- L7 routing and policy enforcement
```

Do not use Istio AuthorizationPolicy as a complete replacement for Kubernetes NetworkPolicy. Use both:

```text
Kubernetes NetworkPolicy = network segmentation
Istio AuthorizationPolicy = service identity and application-aware authorization
```

A strong production model is:

```text
1. Dedicated ServiceAccounts
2. STRICT mTLS
3. Default routes
4. Explicit AuthorizationPolicies
5. Secure ingress gateway
6. Kubernetes NetworkPolicies for baseline isolation
7. GitOps-managed Istio configuration
```