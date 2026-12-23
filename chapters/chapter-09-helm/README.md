# Chapter 9 — Package and release the application with Helm

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The chart lints/renders and the local release has one Ready replica; the app responds and the release is safely uninstalled.

**Where to run:** Your local terminal, repository root, intended Minikube profile, `flask` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Use one chart for repeatable releases, validate it before installation and understand environment-specific values.

Start with a running Minikube cluster. From the repository root:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Store the confirmed local context as the Minikube profile name for subsequent commands.
LAB_PROFILE="$(kubectl config current-context)"
# Build and tag the application image inside the intended Minikube profile.
minikube -p "$LAB_PROFILE" image build -t flask-app:v2.3.0 ./flask-app/versions/v2.3.0
# Lint the chart with the selected values and overrides; no installation.
helm lint helm/flask-app -f helm/values-development.yaml
# Render the release manifests locally for review; no cluster change.
helm template flask-app helm/flask-app -n flask -f helm/values-development.yaml > /tmp/flask-rendered.yaml
# Render the namespace without creating it, then apply the rendered YAML idempotently.
kubectl create namespace flask --dry-run=client -o yaml | kubectl apply -f -
# Install or update the named lab Helm release with the chosen values and wait for readiness.
helm upgrade --install flask-app helm/flask-app -n flask -f helm/values-development.yaml --wait --timeout 5m
# Inspect the release status in the selected namespace.
helm status flask-app -n flask
# Inspect deployment,service,pods in the selected cluster/namespace.
kubectl get deployment,service,pods -n flask
```

Expected: a rendered Deployment, Service and ConfigMap; a healthy Helm release; one Ready application replica in the `flask` namespace. Confirm the image exists inside the active Minikube profile if Pods report image errors.

The same chart also contains disabled-by-default optional HPA, Ingress and PDB templates. Production-like values require compatible cluster capabilities and a reachable image; do not apply [`values-production.yaml`](../../helm/values-production.yaml) blindly on a local cluster.

Verify the Flask endpoint in the installed release (inside the selected Pod):

```bash
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec -n flask deployment/flask-app -- python -c 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:5000/healthz", timeout=5).read().decode())'
```

Expected `{"status":"alive"}`.

**Cleanup:**

```bash
# Remove the verified lab Helm release from its namespace.
helm uninstall flask-app -n flask
```

Only delete the `flask` namespace after verifying nothing else uses it. Keep the Helm chart and local application image for later work.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 09
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 10](../chapter-10-eks/README.md).
