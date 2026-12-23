# Chapter 6 — Health probes, resources and scaling

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The v2.2.0 application becomes Ready, resource requests/limits and probe definitions are visible, and the HPA receives CPU metrics (scale-out is a separate test).

**Where to run:** Your local terminal, repository root, same Minikube profile and `default` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Distinguish readiness, liveness and startup checks, set resource requests/limits and observe HPA behaviour. The application evolves across `v2.1.0` (readiness), `v2.2.0` (CPU work), and `v2.3.0` (hardened release).

**Starting state:** The Minikube profile and earlier Service exist. The following runnable configuration uses the Chapter 6 `v2.2.0` baseline. Run from the **repository root**:

Confirm that `kubectl` is targeting the same local Minikube profile you used in the earlier chapters. In the commands below, use that profile name (`minikube` or, for example, `k8s-chapter02`).

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
```

After confirming the context is your local lab profile, run:

```bash
# Store the confirmed local context as the Minikube profile name for subsequent commands.
LAB_PROFILE="$(kubectl config current-context)"
# Build and tag the application image inside the intended Minikube profile.
minikube -p "$LAB_PROFILE" image build -t flask-app:v2.2.0 ./flask-app/versions/v2.2.0
```

> [!WARNING]
> Stop if the build fails. If `pip` shows `Temporary failure in name resolution` before reporting `No matching distribution found`, the builder could not reach the package index. Keep the pinned dependencies and try building with your host Docker engine, then load the image into the same Minikube profile.

```bash
# Build the specified application image from the supplied build context and tag it; load it into Minikube only if the build succeeds.
docker build -t flask-app:v2.2.0 ./flask-app/versions/v2.2.0 &&
  minikube -p "$LAB_PROFILE" image load flask-app:v2.2.0
```

Before applying the manifests, confirm that the profile lists `flask-app:v2.2.0`:

```bash
# List images available inside the selected Minikube profile.
minikube -p "$LAB_PROFILE" image ls
```

```bash
# Create or update the lab resources declared in manifests/chapter-06/flask-config.yaml.
kubectl apply -f manifests/chapter-06/flask-config.yaml
# Create or update the lab resources declared in manifests/chapter-06/flask-deployment.yaml.
kubectl apply -f manifests/chapter-06/flask-deployment.yaml
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
# Inspect pods in the selected cluster/namespace.
kubectl get pods -l app.kubernetes.io/name=flask-app
```

The Deployment contains startup, readiness and liveness probes plus CPU and memory requests/limits. If a Pod is initially not Ready, inspect the startup delay rather than increasing all probe thresholds blindly.

If the Deployment was already applied and a Pod shows `ErrImageNeverPull`, confirm the image is present in the correct profile. If the rollout has exceeded its progress deadline, restart it after loading the image:

```bash
# Trigger a fresh rollout after confirming the correct image is available.
kubectl rollout restart deployment/flask-app
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app --timeout=150s
```

## Enable Metrics Server for CPU-based scaling

If `kubectl top pods` reports `Metrics API not available`, enable the Metrics Server add-on in your local lab profile. Confirm the active context is your Minikube profile before running these commands:

```bash
# Store the confirmed local context as the Minikube profile name for subsequent commands.
LAB_PROFILE="$(kubectl config current-context)"
# Enable Metrics Server in the verified local profile to collect resource metrics.
minikube -p "$LAB_PROFILE" addons enable metrics-server
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl --context="$LAB_PROFILE" -n kube-system rollout status deployment/metrics-server --timeout=180s
# Wait until the Metrics API reports Available.
kubectl --context="$LAB_PROFILE" wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=120s
# Request current per-Pod CPU and memory metrics from Metrics Server.
kubectl --context="$LAB_PROFILE" top pods
```

After the Metrics API becomes available, wait briefly for the first sample if `kubectl top pods` still has no data. If the rollout or API wait times out, inspect the add-on and API service:

```bash
# Inspect detailed resource state, conditions and events for deployment metrics-server.
kubectl --context="$LAB_PROFILE" -n kube-system describe deployment metrics-server
# Inspect detailed resource state, conditions and events for apiservice v1beta1.metrics.k8s.io.
kubectl --context="$LAB_PROFILE" describe apiservice v1beta1.metrics.k8s.io
```

Once `kubectl top pods` shows CPU and memory for the Flask Pods, apply the HPA:

```bash
# Create or update the lab resources declared in manifests/chapter-06/hpa.yaml.
kubectl apply -f manifests/chapter-06/hpa.yaml
# Inspect hpa flask-app in the selected cluster/namespace.
kubectl get hpa flask-app
```

**Evidence:** inspect Pod readiness, rollout status, CPU utilisation and HPA desired replicas. Load generators consume resources; run only the controlled load exercise in the book on your own cluster and stop it afterwards.

## Cleanup

Confirm the local lab context, then remove only its HPA when finished:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Remove only the explicitly named lab resource(s), after checking ownership and context.
kubectl delete -f manifests/chapter-06/hpa.yaml
```

Keep the cluster, Deployment and Service for later exercises. The HPA may initially show `<unknown>` until metrics arrive; this is not evidence of CPU scale-out.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 06
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 7](../chapter-07-security/README.md).
