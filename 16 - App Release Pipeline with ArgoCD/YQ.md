# **YQ Tool – Notes**

---

# **1. Introduction**

`yq` is a lightweight command-line tool used to process, query, and manipulate YAML files. It is widely used in Kubernetes and DevSecOps workflows for automating configuration changes, validating manifests, and integrating YAML processing into CI/CD pipelines.

It is conceptually similar to `jq` (for JSON), but designed for YAML.

---

# **2. Why YQ in DevSecOps**

YAML is the standard format for:

- Kubernetes manifests
- CI/CD pipelines (GitHub Actions, GitLab CI)
- Infrastructure-as-Code configs

Manual editing is error-prone. `yq` enables:

- **Automated configuration updates**
- **Policy enforcement**
- **Dynamic pipeline behavior**
- **Secure secret handling (indirectly)**

---

# **3. Installation**

## **macOS (Homebrew)**

```bash
brew install yq
```

## **Linux (Binary)**

```bash
wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 -O /usr/local/bin/yq
chmod +x /usr/local/bin/yq
```

## **Verify**

```bash
yq --version
```

---

# **4. Core Concepts**

## **4.1 Reading YAML**

Example file:

```yaml
app:
  name: my-app
  version: v1
```

Query:

```bash
yq '.app.name' file.yaml
```

Output:

```
my-app
```

---

## **4.2 Updating Values**

```bash
yq '.app.version = "v2"' file.yaml
```

In-place update:

```bash
yq -i '.app.version = "v2"' file.yaml
```

---

## **4.3 Adding Fields**

```bash
yq '.app.env = "dev"' file.yaml
```

---

## **4.4 Deleting Fields**

```bash
yq 'del(.app.version)' file.yaml
```

---

## **4.5 Working with Arrays**

```yaml
containers:
  - name: app
    image: nginx
```

Query:

```bash
yq '.containers[0].image' file.yaml
```

---

## **4.6 Filtering**

```bash
yq '.containers[] | select(.name == "app")' file.yaml
```

---

# **5. Practical DevSecOps Use Cases**

## **5.1 Modify Kubernetes Manifests in CI/CD**

Update image dynamically:

```bash
yq -i '.spec.template.spec.containers[0].image = "nginx:1.26"' deployment.yaml
```

---

## **5.2 Inject Environment Variables**

```bash
yq -i '.spec.template.spec.containers[0].env += [{"name":"ENV","value":"prod"}]' deployment.yaml
```

---

## **5.3 Enforce Security Settings**

```bash
yq -i '.spec.template.spec.securityContext.runAsNonRoot = true' deployment.yaml
```

---

## **5.4 Validate Required Fields**

```bash
yq '.spec.template.spec.containers[].image' deployment.yaml
```

If empty → pipeline should fail.

---

## **5.5 Merge YAML Files**

```bash
yq eval-all '. as $item ireduce ({}; . * $item)' base.yaml override.yaml
```

---

## **5.6 Convert YAML ↔ JSON**

```bash
yq -o=json file.yaml
```

---

# **6. Integration with Kustomize**

Modify Kustomize output before deployment:

```bash
kubectl kustomize k8s/overlays/prod | yq '.metadata.labels.env = "prod"'
```

---

# **7. Integration with CI/CD Pipelines**

Example (GitHub Actions step):

```yaml
- name: Update image tag
  run: |
    yq -i '.spec.template.spec.containers[0].image = "myapp:${{ github.sha }}"' k8s/base/deployment.yaml
```

---

# **8. Security Considerations**

- Avoid injecting secrets directly into YAML
- Use:
    - Kubernetes Secrets
    - External secret managers
- Validate YAML after modification:

```bash
kubectl apply --dry-run=client -f file.yaml
```

---

# **9. Advantages**

- Fast and lightweight
- Works well in pipelines
- No need for full scripting languages
- Easy YAML manipulation
- Compatible with Kubernetes workflows

---

# **10. Limitations**

- Syntax can be complex for beginners
- Debugging nested queries is difficult
- Not a full validation tool (needs integration with others)

---

# **11. Best Practices (DevSecOps Focus)**

- Use `-i` cautiously (modifies files directly)
- Validate after every transformation
- Combine with:
    - `kubeval` or `kubectl --dry-run`
    - `trivy`, `checkov`
- Avoid hardcoding sensitive data
- Keep scripts version-controlled

---

# **12. Example DevSecOps Workflow**

```bash
# 1. Build manifests
kubectl kustomize overlays/prod > rendered.yaml

# 2. Modify dynamically
yq -i '.metadata.labels.version = "v1.2.3"' rendered.yaml

# 3. Validate
kubectl apply --dry-run=client -f rendered.yaml

# 4. Security scan
trivy config rendered.yaml

# 5. Deploy
kubectl apply -f rendered.yaml
```

---

# **13. Summary**

`yq` is a critical utility in DevSecOps workflows for handling YAML programmatically. It enables:

- Automation of configuration changes
- Integration into CI/CD pipelines
- Dynamic Kubernetes deployments
- Safer and more consistent infrastructure management

When combined with Kustomize, ArgoCD, and security tools, it becomes a powerful component in modern cloud-native DevSecOps pipelines.
