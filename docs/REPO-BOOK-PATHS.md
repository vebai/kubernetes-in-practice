# Locate the chapter files

The book's exercises sometimes create files in chapter-specific working directories. The companion repository provides ready-to-use copies organised for reuse. These are **alternative ways to work**, not directories that must both exist.

| Reader-built path in the book | Companion path from repository root |
|---|---|
| `flask-app/` (Chapter 1 source) | `flask-app/` |
| Chapter 6 app variant | `flask-app/versions/v2.2.0/` |
| Hardened Chapter 7/10 variant | `flask-app/versions/v2.3.0/` |
| `chapter-09/flask-app/` Helm chart | `helm/flask-app/` |
| `chapter-09/values-development.yaml` | `helm/values-development.yaml` |
| `chapter-09/values-production.yaml` | `helm/values-production.yaml` |
| `chapter-10/values-eks.yaml` | `eks/values-eks.yaml` |
| Chapter 12 capstone overrides | `eks/values-capstone.yaml` |
| EKS cluster, IngressClass files | `eks/cluster.yaml`, `eks/alb-ingress-class*.yaml` |
| Chapter-specific Kubernetes YAML | `manifests/chapter-XX/` |

Run these **from the repository root** when using the companion files:

```bash
# Run repository offline checks without deploying or altering a service.
bash tests/validate-files.sh
# Check tools, Docker capacity and local validation prerequisites before running the harness.
bash validation/preflight.sh
# Lint the chart with the selected values and overrides; no installation.
helm lint helm/flask-app -f helm/values-development.yaml
# Render the release manifests locally for review; no cluster change.
helm template flask-app helm/flask-app -n flask -f eks/values-capstone.yaml \
  --set-string image.repository=EXAMPLE_ECR_REGISTRY/flask-app
```

The final `helm template` is a **render-only** example: replace its placeholder with the actual registry only when you own the relevant AWS account. Do not use this example as permission to deploy or create an EKS cluster. For cost-controlled AWS lab validation, use `validation/aws-live/README.md`.

The **manual Chapter 7 lab** names the isolated Minikube profile `security-lab`. The **automated test harness** deliberately names its dedicated profile `book-k8s-security` to distinguish tests from hand-built exercises. Keep the paths and contexts consistent within the workflow you choose. Never assume a local context is an EKS context.
