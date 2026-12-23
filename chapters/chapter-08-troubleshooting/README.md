# Chapter 8 — Troubleshoot Kubernetes without guessing

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** Capture evidence for each controlled failure and restore the known-good Deployment and Service with Ready endpoints and successful HTTP.

**Where to run:** Your local terminal, repository root, explicitly selected original Minikube profile and `default` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Use the evidence path to investigate `Pending`, image failures, `CrashLoopBackOff`, configuration errors, readiness failures and Service selector mismatches.

Use the original local Minikube profile with the Chapter 6 Deployment and Chapter 4 Service in the `default` namespace. From the repository root, **first check the context**:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# List kubeconfig contexts, including the active selection.
kubectl config get-contexts
```

> [!WARNING]
> If you completed Chapter 7, your active context may still be `security-lab`. Its Flask Deployment lives in the `shop` namespace. A `NotFound` error in `default` on that cluster means you are looking in the wrong cluster and namespace for this exercise. Switch back to the profile you used in Chapter 6 before diagnosing failures or restoring manifests.

Set the context for the lab. Replace `minikube` with your profile name if you used a different one, such as `k8s-chapter02`:

```bash
# Set the intended original local context; substitute your actual profile if different.
LAB_CONTEXT=minikube
# Inspect deployment/flask-app service/flask-app in the selected cluster/namespace.
kubectl --context="$LAB_CONTEXT" --namespace=default get deployment/flask-app service/flask-app
```

Proceed once both resources are found. Use the same context and namespace for diagnosis and recovery:

```bash
# Inspect nodes in the selected cluster/namespace.
kubectl --context="$LAB_CONTEXT" --namespace=default get nodes
# Inspect deployment,service,pods in the selected cluster/namespace.
kubectl --context="$LAB_CONTEXT" --namespace=default get deployment,service,pods
# List recent Kubernetes events ordered by last timestamp.
kubectl --context="$LAB_CONTEXT" --namespace=default get events --sort-by=.lastTimestamp
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl --context="$LAB_CONTEXT" --namespace=default rollout status deployment/flask-app
# Read recent application logs for the selected workload.
kubectl --context="$LAB_CONTEXT" --namespace=default logs deployment/flask-app --tail=50
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl --context="$LAB_CONTEXT" --namespace=default get endpointslices -l kubernetes.io/service-name=flask-app
```

## Five controlled failures (one at a time)

Check that the Chapter 6 baseline responds first. **Only use your disposable Minikube profile and the lab-owned `flask-app` Deployment, Service and ConfigMap.** The commands change live lab resources, not source files. Pick one fault, record the symptom, inspect the relevant Pod (`kubectl describe pod POD_NAME` with the exact failing Pod name and the same context/namespace), then perform the recovery block below and repeat the HTTP test **before** moving to the next fault. Do not paste all five blocks together.

### 1. Missing image

```bash
# Request a deliberately unavailable image in the lab Deployment.
kubectl --context="$LAB_CONTEXT" -n default set image deployment/flask-app flask=flask-app:invalid-lab-image
```

Expect `ErrImageNeverPull` or another image-related waiting reason on a new Pod.

### 2. Missing ConfigMap

```bash
# Delete only the Chapter 6 configuration object; existing Pods may retain their environment.
kubectl --context="$LAB_CONTEXT" -n default delete configmap/flask-config
# Start a new rollout to expose the missing reference.
kubectl --context="$LAB_CONTEXT" -n default rollout restart deployment/flask-app
```

Expect `CreateContainerConfigError` on new Pods; inspect their events.

### 3. Wrong readiness path

```bash
# Change only the readiness probe path; the application still starts.
kubectl --context="$LAB_CONTEXT" -n default patch deployment/flask-app --type=json -p '[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/invalid-readiness-path"}]'
```

Expect new Running Pods that are not Ready; old healthy replicas may remain.

### 4. Wrong Service selector

```bash
# Replace the lab Service selector with a label matching no Pods.
kubectl --context="$LAB_CONTEXT" -n default patch service/flask-app --type=json -p '[{"op":"replace","path":"/spec/selector","value":{"nonexistent-label":"yes"}}]'
```

Expect ready EndpointSlice backends to drain and the Service request to fail, although Pods may still be Ready.

### 5. Crashing process

```bash
# Override the lab container command with a process that exits immediately with code 42.
kubectl --context="$LAB_CONTEXT" -n default patch deployment/flask-app --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/command","value":["/bin/sh","-c","exit 42"]}]'
```

Expect container restart attempts, Error or CrashLoopBackOff; inspect the termination reason and previous logs of the failing Pod. Use `kubectl get pods` to identify the exact Pod before inspecting it. A crash loop is a symptom, not a diagnosis.

## Restore and verify after every fault

After each exercise, restore the previously working manifests from [`manifests/chapter-06/`](../../manifests/chapter-06/) and [`manifests/chapter-04/`](../../manifests/chapter-04/):

```bash
# Create or update the lab resources declared in manifests/chapter-06/flask-config.yaml.
kubectl --context="$LAB_CONTEXT" --namespace=default apply -f manifests/chapter-06/flask-config.yaml
# Create or update the lab resources declared in manifests/chapter-06/flask-deployment.yaml.
kubectl --context="$LAB_CONTEXT" --namespace=default apply -f manifests/chapter-06/flask-deployment.yaml
# Create or update the lab resources declared in manifests/chapter-04/flask-service.yaml.
kubectl --context="$LAB_CONTEXT" --namespace=default apply -f manifests/chapter-04/flask-service.yaml
# Explicitly restore the exact Service selector; apply alone may retain direct patch changes.
kubectl --context="$LAB_CONTEXT" -n default patch service/flask-app --type=json -p '[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"flask-app"}}]'
# Restore the Chapter 6 image and readiness path and remove the injected command override.
kubectl --context="$LAB_CONTEXT" -n default patch deployment/flask-app --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"flask","image":"flask-app:v2.2.0","command":null,"readinessProbe":{"httpGet":{"path":"/readyz"}}}]}}}}'
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl --context="$LAB_CONTEXT" --namespace=default rollout status deployment/flask-app
```

**Proof of recovery:** the Deployment becomes Available, EndpointSlices contain ready endpoints and HTTP succeeds. Verify using the healthy Pod's in-cluster Service request:

```bash
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl --context="$LAB_CONTEXT" --namespace=default get endpointslices -l kubernetes.io/service-name=flask-app
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl --context="$LAB_CONTEXT" --namespace=default exec deployment/flask-app -- python -c 'import urllib.request; print(urllib.request.urlopen("http://flask-app.default.svc.cluster.local/healthz", timeout=5).read().decode())'
```

Expected `{"status":"alive"}`. Keep the original baseline for Chapter 9. Use [the short diagnostic reference](../../docs/TROUBLESHOOTING.md) when symptoms are ambiguous.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 08
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 9](../chapter-09-helm/README.md).
