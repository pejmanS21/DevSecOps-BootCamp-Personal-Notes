
# 1. Example Argo CD and App Manifests

We’re assuming:

- You have an **EKS cluster** and an **Argo CD instance** (deployed via Terraform or Helm).  
- You have two Git repositories:
  - **App Repository** → contains the source code and CI pipeline.  
  - **GitOps Repository** → contains deployment YAMLs watched by Argo CD.  
- You want Argo CD to deploy a Kubernetes app using manifests from the GitOps repository.

---

## a. Argo CD Application Manifest

File path: `gitops/argocd/applications/my-app.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd  # Argo CD default namespace
spec:
  project: default
  source:
    repoURL: 'git@github.com:YourOrg/gitops-repo.git'  # GitOps repo ArgoCD will pull from
    targetRevision: main                                # branch to track
    path: apps/my-app                                   # path inside repo containing manifests
  destination:
    server: 'https://kubernetes.default.svc'           # points to in-cluster API
    namespace: my-app                                   # namespace where app is deployed
  syncPolicy:
    automated:
      prune: true       # remove resources deleted from Git
      selfHeal: true    # restore if drift happens
    syncOptions:
    - CreateNamespace=true  # ensure namespace exists if missing
```

### Notes:
- `repoURL` — GitOps repo containing the app manifests (not your code repo).  
- `path` — directory inside that GitOps repo, e.g. `apps/my-app`.  
- `prune` and `selfHeal` make this **fully automated GitOps**.  
- `syncOption` ensures Argo CD creates namespaces automatically.

---

## b. Example Kubernetes App Manifests

These live inside the GitOps repo under `apps/my-app/`.

### `apps/my-app/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: registry.gitlab.com/yourorg/my-app:1.0.0  # this tag will be updated by the CI job
        ports:
        - containerPort: 8080
```

### `apps/my-app/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
  namespace: my-app
spec:
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

---

# 2. GitLab CI/CD Pipeline for GitOps Updates

This job runs **after the CI pipeline completes** (when the Docker image is built and pushed).  
Its goal:  
- Clone the GitOps repo  
- Update the `image:` tag in the manifest  
- Commit & push back to Git (triggering Argo CD to deploy)

---

### `.gitlab-ci.yml` Example

```yaml
stages:
  - build
  - test
  - push
  - gitops

variables:
  APP_NAME: "my-app"
  REGISTRY: "registry.gitlab.com/yourorg/${APP_NAME}"
  GITOPS_REPO: "git@github.com:YourOrg/gitops-repo.git"
  MANIFEST_PATH: "apps/${APP_NAME}/deployment.yaml"

# (for example)
build:
  stage: build
  script:
    - docker build -t ${REGISTRY}:${CI_COMMIT_SHORT_SHA} .
    - docker push ${REGISTRY}:${CI_COMMIT_SHORT_SHA}
  artifacts:
    reports:
      dotenv: image.env  # export IMAGE_TAG var for later jobs
  after_script:
    - echo "IMAGE_TAG=${CI_COMMIT_SHORT_SHA}" >> image.env

gitops-update:
  stage: gitops
  image: alpine:latest
  before_script:
    - apk add --no-cache git yq openssh
    # Configure git
    - git config --global user.email "gitlab-ci@example.com"
    - git config --global user.name "GitLab CI Bot"
  script:
    # Clone GitOps repository
    - git clone ${GITOPS_REPO}
    - cd gitops-repo
    # Update image reference in deployment manifest using yq
    - yq -i ".spec.template.spec.containers[0].image = \"${REGISTRY}:${IMAGE_TAG}\"" ${MANIFEST_PATH}
    # Commit and push changes
    - git add ${MANIFEST_PATH}
    - git commit -m "Update image tag to ${IMAGE_TAG} for ${APP_NAME} [CI pipeline]"
    - git push origin main
  only:
    - main
  dependencies:
    - build
```

---

### What Happens Here

1. **Build Stage**  
   - Builds a Docker image tagged with the commit SHA.  
   - Pushes image to container registry.

2. **GitOps Update Stage**  
   - Pulls the GitOps repo containing the manifests.  
   - Uses `yq` (YAML processor) to replace the image tag inside the `Deployment`.  
   - Commits the updated manifest back to the GitOps repo.  

3. **Argo CD Syncs Automatically**  
   - Argo CD detects the new commit → compares desired vs live.  
   - Marks application `OutOfSync`.  
   - Applies changes (since automated sync is enabled).  
   - Returns to `Synced` state after successful deployment.

---

### Security Considerations

- The GitLab runner must have:
  - Private SSH key (or deploy token) to push to the GitOps repo.
- Argo CD needs corresponding read access:
  - Typically via `repoURL`’s deploy key or a Git token stored in a Kubernetes `Secret`.
- Use separate service accounts/keys for automation vs developers.

---

# 3. Quick Validation Checklist (as a trainee would note)

| Component       | Check | Notes                                                        |
| --------------- | ----- | ------------------------------------------------------------ |
| Terraform IaC   | ✅     | Deploys Argo CD to EKS (namespace `argocd`)                  |
| Argo CD App CRD | ✅     | Configured with correct `repoURL`, `path`, and `destination` |
| GitOps Repo     | ✅     | Contains `apps/my-app/` with manifests                       |
| GitLab CI       | ✅     | Updates image tag via Git commit                             |
| Sync Policy     | ✅     | `automated + prune + selfHeal` enabled                       |
| Secrets         | ⚠️    | Add `Secret` for Git credentials                             |
| Namespace       | ⚠️    | Ensure `CreateNamespace=true` or pre-create manually         |

