# Chapter 2 — Understand Kubernetes and create a local cluster

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** A named local Minikube node becomes Ready, the Pod starts from the loaded image, and the standalone Pod is removed before Chapter 3.

**Where to run:** Your local terminal, repository root, intended Minikube profile; not inside a Pod. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Create a Minikube cluster, verify the active context, load your Chapter 1 image and run a first Pod.

**Starting state:** The `flask-app:v1.0.0` image exists locally, and Docker, `kubectl` and Minikube are installed. Work from the **repository root**.

```bash
# Create/start the local Minikube cluster using Docker.
minikube start --driver=docker
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect nodes in the selected cluster/namespace.
kubectl get nodes
```

Confirm that the context is `minikube` and the node is `Ready` before loading the image.

> [!WARNING]
> Stop if `minikube start` fails or `kubectl get nodes` reports `connection refused`. The Kubernetes API is unreachable, so Pod inspection, deployment and cleanup cannot proceed. If startup reports `GUEST_CERT`, expired kubeadm certificates and an old kubeadm configuration API such as `kubeadm.k8s.io/v1beta2`, use the recovery steps below.

### Recover from expired certificates on an older profile

Start a separate local profile so the existing cluster and its data are preserved. If `k8s-chapter02` is already in use for another lab, choose an unused name and substitute it throughout.

```bash
# Start a separate lab profile without switching the current context.
minikube start -p k8s-chapter02 --driver=docker --keep-context
# Wait until the selected node(s) or Pod(s) report Ready.
kubectl --context=k8s-chapter02 wait --for=condition=Ready node --all --timeout=120s
# Inspect nodes in the selected cluster/namespace.
kubectl --context=k8s-chapter02 get nodes
```

Once the node is `Ready`, run `kubectl config use-context k8s-chapter02` and confirm it with `kubectl config current-context`. In the block below, use `minikube -p k8s-chapter02 image load flask-app:v1.0.0` for the image-loading command. Use the same profile for later Minikube commands in this lab.

### Run the Flask Pod

```bash
# Load the host-built image into the selected Minikube profile.
minikube image load flask-app:v1.0.0
# Create or update the lab resources declared in manifests/chapter-02/flask-pod.yaml.
kubectl apply -f manifests/chapter-02/flask-pod.yaml
# Inspect pod flask-app in the selected cluster/namespace.
kubectl get pod flask-app -o wide
# Inspect detailed resource state, conditions and events for pod flask-app.
kubectl describe pod flask-app
```

Expected: the `flask-app` Pod eventually reports `Running` in the selected lab context. If it fails, inspect events and check that the image is loaded into the **same** Minikube profile.

Confirm the context immediately before cleanup:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Remove only the explicitly named lab resource(s), after checking ownership and context.
kubectl delete -f manifests/chapter-02/flask-pod.yaml
```

Confirm you are still using the same lab context before running cleanup. Remove this standalone Pod before Chapter 3, which introduces the Deployment that will own its Pods. **Do not delete the Minikube cluster or the local image.**

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 02
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 3](../chapter-03-deployments/README.md).
