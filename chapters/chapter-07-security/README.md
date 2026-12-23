# Chapter 7 — Secure a Kubernetes workload

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The named ConfigMap is readable but Secret access is denied; runtime UID is non-root; both test clients can connect before policy, only the labelled client after policy.

**Where to run:** Your local terminal, repository root, separate `security-lab` Minikube profile and `shop` namespace. Commands following `kubectl exec ... --` run inside the selected Pod. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Practise restricted Pods, namespace-scoped RBAC and NetworkPolicy without touching your earlier Minikube environment. This uses a **separate** profile named `security-lab`.

**Prerequisites:** Docker, Minikube, kubectl and a supported CNI with NetworkPolicy enforcement. Check whether your Minikube version supports the book's Kubernetes version before specifying it. From the repository root:

```bash
# Create/start the dedicated Calico security profile; it can enforce NetworkPolicy.
minikube start -p security-lab --driver=docker --cni=calico
# Switch to the explicitly named, verified local lab context.
kubectl config use-context security-lab
# Create or update the lab resources declared in manifests/chapter-07/namespace.yaml.
kubectl apply -f manifests/chapter-07/namespace.yaml
# Create or update the lab resources declared in manifests/chapter-07/flask-config.yaml.
kubectl apply -f manifests/chapter-07/flask-config.yaml
# Create or update the lab resources declared in manifests/chapter-07/rbac.yaml.
kubectl apply -f manifests/chapter-07/rbac.yaml
# Build and tag the application image inside the intended Minikube profile.
minikube image build -p security-lab -t flask-app:v2.3.0 ./flask-app/versions/v2.3.0
# Create or update the lab resources declared in manifests/chapter-07/deployment-secure.yaml.
kubectl apply -f manifests/chapter-07/deployment-secure.yaml
# Create or update the lab resources declared in manifests/chapter-07/service.yaml.
kubectl apply -f manifests/chapter-07/service.yaml
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app -n shop
```

**Verify permissions and runtime identity:**

```bash
# Check that the lab ServiceAccount can read the named ConfigMap; yes is expected.
kubectl auth can-i get configmap/flask-config -n shop --as system:serviceaccount:shop:config-reader
# Check that the lab ServiceAccount cannot read Secrets; no is expected.
kubectl auth can-i get secrets -n shop --as system:serviceaccount:shop:config-reader
# Run id inside the workload Pod to observe its actual UID and groups.
kubectl exec -n shop deployment/flask-app -- id
```

Expected RBAC responses: `yes` for the named ConfigMap and `no` for Secrets (an administrator may need impersonation permissions to perform these tests).

**NetworkPolicy exercise:** create both test clients, then apply the default-deny rule and narrowly scoped allow rule. Verify the labelled `allowed-client` can contact `flask-app:80` and `denied-client` cannot. **Policies only work if the CNI enforces them**; a successful YAML apply alone proves nothing.

```bash
# Create or update the lab resources declared in manifests/chapter-07/test-client-allowed.yaml.
kubectl apply -f manifests/chapter-07/test-client-allowed.yaml
# Create or update the lab resources declared in manifests/chapter-07/test-client-denied.yaml.
kubectl apply -f manifests/chapter-07/test-client-denied.yaml
# Wait until the selected node(s) or Pod(s) report Ready.
kubectl wait -n shop --for=condition=Ready pod/allowed-client pod/denied-client --timeout=240s
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec -n shop allowed-client -- wget -qO- -T 6 http://flask-app.shop.svc.cluster.local/healthz
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec -n shop denied-client -- wget -qO- -T 6 http://flask-app.shop.svc.cluster.local/healthz
```

Both must return `{"status":"alive"}` before applying policies. If rerunning in a retained profile, check whether earlier lab policies already exist; do not remove unrelated policies. Apply only after recording the baseline:

```bash
# Create or update the lab resources declared in manifests/chapter-07/default-deny-ingress.yaml.
kubectl apply -f manifests/chapter-07/default-deny-ingress.yaml
# Create or update the lab resources declared in manifests/chapter-07/allow-frontend.yaml.
kubectl apply -f manifests/chapter-07/allow-frontend.yaml
# Inspect networkpolicy in the selected cluster/namespace.
kubectl get networkpolicy -n shop
```

Repeat the HTTP requests after policy convergence:

```bash
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec -n shop allowed-client -- wget -qO- -T 6 http://flask-app.shop.svc.cluster.local/healthz
# Resolve the Service DNS name from inside the selected Pod.
kubectl exec -n shop denied-client -- nslookup flask-app.shop.svc.cluster.local
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec -n shop denied-client -- wget -qO- -T 6 http://flask-app.shop.svc.cluster.local/healthz
```

The allowed client must succeed; the denied client should still resolve DNS but fail HTTP (repeat after convergence to rule out a transient failure). If both fail, investigate the application and network before concluding the policy worked.

## Cleanup

After verifying no other workloads use this dedicated profile, delete **only that profile** and return to your original local context (substitute `k8s-chapter02` if that was your Chapter 2 profile):

```bash
# List local profiles; verify ownership before deleting any cluster.
minikube profile list
# Permanently delete only the named dedicated lab profile and its cluster data.
minikube delete -p security-lab
# Switch to the explicitly named, verified local lab context.
kubectl config use-context minikube
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
```

Deletion permanently removes the security-lab cluster and its data. If keeping it for inspection, stop it instead of deleting it.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 07
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 8](../chapter-08-troubleshooting/README.md).
