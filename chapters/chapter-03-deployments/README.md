# Chapter 3 — Deploy, scale and recover applications

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The Deployment reaches three Ready replicas, reconciles a deleted Pod and returns to the known-good image after a failed rollout.

**Where to run:** Your local terminal, repository root, same Minikube context as Chapter 2, `default` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Let a Deployment manage replicas, perform a rolling update, and recover from a failed release. Start from Chapter 2's running Minikube cluster, without a leftover standalone `flask-app` Pod.

From the **repository root**:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Store the confirmed local context as the Minikube profile name for subsequent commands.
LAB_PROFILE="$(kubectl config current-context)"
# Load the host-built image into the selected Minikube profile.
minikube -p "$LAB_PROFILE" image load flask-app:v1.0.0
# Create or update the lab resources declared in manifests/chapter-03/flask-deployment.yaml.
kubectl apply -f manifests/chapter-03/flask-deployment.yaml
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
# Inspect deployment,replicasets,pods in the selected cluster/namespace.
kubectl get deployment,replicasets,pods
# Request three replicas of the lab Deployment.
kubectl scale deployment/flask-app --replicas=3
# Inspect pods in the selected cluster/namespace.
kubectl get pods -l app.kubernetes.io/name=flask-app
```

Expected: Deployment `flask-app` has three Ready replicas. Delete one **specific lab-owned Pod** (replace the name with one you inspected); the Deployment should replace it:

```bash
# Inspect pods in the selected cluster/namespace.
kubectl get pods -l app.kubernetes.io/name=flask-app
# Delete only the inspected lab-owned Pod (replace POD_NAME); the Deployment should create another.
kubectl delete pod POD_NAME
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
# Inspect pods in the selected cluster/namespace.
kubectl get pods -l app.kubernetes.io/name=flask-app
```

Compare the new list with the original Pod name and confirm three Ready replicas. A replacement can appear after the rollout-status command returns; repeat the Pod listing if necessary.

**Failure exercise:** Only in the verified lab context and after recording a known-good rollout, introduce an unavailable image tag in the lab Deployment (not the repository file):

```bash
# Inject the missing image into the lab Deployment; the next rollout is expected to fail.
kubectl set image deployment/flask-app flask=flask-app:deliberately-missing
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app --timeout=60s
# Inspect pods in the selected cluster/namespace.
kubectl get pods -l app.kubernetes.io/name=flask-app
# List recent Kubernetes events ordered by last timestamp.
kubectl get events --sort-by=.lastTimestamp
```

The rollout should time out; `ErrImageNeverPull` is expected with the supplied `imagePullPolicy: Never`. Inspect the failing Pod before rollback. Because the Deployment uses `maxUnavailable: 0`, old Pods may remain healthy during the failed update. Do not treat a rollout failure as proof of a total outage.

```bash
# Inspect the Deployment's recorded rollout revisions.
kubectl rollout history deployment/flask-app
# Roll back the lab Deployment to the previous recorded revision.
kubectl rollout undo deployment/flask-app
# Create or update the lab resources declared in manifests/chapter-03/flask-deployment.yaml.
kubectl apply -f manifests/chapter-03/flask-deployment.yaml
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
```

**Keep** the Deployment for Chapter 4. If Pods are missing, inspect label selectors, image availability and scheduling events before making changes.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 03
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 4](../chapter-04-services-dns/README.md).
