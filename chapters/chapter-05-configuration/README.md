# Chapter 5 — Configure applications and handle secrets

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** A new rollout serves the ConfigMap message without rebuilding; the sample Secret exists only for the exercise and is removed afterwards.

**Where to run:** Your local terminal, repository root, same Minikube context, `default` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Separate runtime settings from container images. Start with the existing Minikube Deployment and Service from Chapters 3–4.

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Create or update the lab resources declared in manifests/chapter-05/flask-config.yaml.
kubectl apply -f manifests/chapter-05/flask-config.yaml
# Inspect configmap flask-config in the selected cluster/namespace.
kubectl get configmap flask-config -o yaml
```

The sample ConfigMap supplies `APP_MESSAGE`. The ready-to-use file `manifests/chapter-05/flask-deployment-configured.yaml` references its `APP_MESSAGE` key. You can inspect this exact environment variable in that manifest:

```yaml
- name: APP_MESSAGE
  valueFrom:
    configMapKeyRef:
      name: flask-config
      key: APP_MESSAGE
```

Apply the configured Deployment and verify its rollout:

```bash
# Create or update the lab resources declared in manifests/chapter-05/flask-deployment-configured.yaml.
kubectl apply -f manifests/chapter-05/flask-deployment-configured.yaml
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
```

Verify the environment-backed message from the application itself (Python executes inside the selected Pod):

```bash
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec deployment/flask-app -- python -c 'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:5000/", timeout=5).read().decode())'
```

Expect the message `Hello from a Kubernetes ConfigMap` and version `v1.0.0`. The Secret below is a separate demonstration; it is not consumed by the supplied configured Deployment.

For a local-only training secret, create a disposable Secret without committing the token:

```bash
# Create the disposable Secret using an invented training token only.
kubectl create secret generic flask-secret --from-literal=API_TOKEN='training-only-token'
# Inspect Secret metadata and key sizes without displaying values.
kubectl describe secret flask-secret
```

You can reference `API_TOKEN` using `valueFrom.secretKeyRef` as shown in the book. Never print or commit real secret contents. A Secret object is not automatically encrypted end-to-end merely because it is called a Secret.

**Failure exercise:** Remove or rename a ConfigMap key in your lab copy, observe the Pod events, then restore it and reverify the rollout.

## Cleanup

When the secret exercise is finished, confirm the local context and remove only the lab-created Secret:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Remove only the explicitly named lab resource(s), after checking ownership and context.
kubectl delete secret flask-secret
```

Keep `flask-config` and the workload for Chapter 6.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 05
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 6](../chapter-06-health-scaling/README.md).
