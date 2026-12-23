# Chapter 4 — Services, DNS and the request path

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** EndpointSlices contain ready backends; in-cluster DNS resolves to the Service IP, HTTP works and the original selector is restored after a fault.

**Where to run:** Your local terminal, repository root, same Minikube context and `default` namespace. Run the port-forward in one terminal and HTTP checks in another. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Give the Chapter 3 Deployment a stable ClusterIP Service, verify backends through EndpointSlices and isolate a selector mismatch.

Run from the **repository root** using the same local context as Chapter 3 (`minikube` or the separate profile you started in Chapter 2). Confirm it before applying the Service:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect deployment flask-app in the selected cluster/namespace.
kubectl get deployment flask-app
# Create or update the lab resources declared in manifests/chapter-04/flask-service.yaml.
kubectl apply -f manifests/chapter-04/flask-service.yaml
# Inspect service flask-app in the selected cluster/namespace.
kubectl get service flask-app
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl get endpointslices -l kubernetes.io/service-name=flask-app
# Forward a loopback host port to the lab Service; leave this terminal open.
kubectl port-forward --address 127.0.0.1 service/flask-app 18080:80
```

Wait for `Forwarding from 127.0.0.1:18080 -> 5000`. Leave that terminal open and use a **second terminal**:

```bash
# Send an HTTP request to the local lab endpoint; fail on HTTP errors.
curl --fail http://127.0.0.1:18080/healthz
```

Expected: `{"status":"alive"}`. The Service selector must match the Deployment Pod label `app.kubernetes.io/name: flask-app`, and EndpointSlices must show eligible Pod backends.

> [!WARNING]
> If the port is already in use, pick another local port and use it in both commands. If an earlier port-forward prints only `Forwarding from [::1]:8080` and an IPv4 request to `127.0.0.1:8080` returns HTTP 403, another local service may be answering that request. Stop the old port-forward with Ctrl+C and use the explicit IPv4 command above.

## Verify in-cluster DNS and Service HTTP

From your local terminal, run the following; the Python commands execute inside a Flask Pod. The DNS result should match the ClusterIP printed by the first command, and the HTTP request returns `{"status":"alive"}`. Unlike port-forwarding, this checks the Service path from a Pod.

```bash
# Print the Service ClusterIP for comparison with in-cluster DNS.
kubectl get service flask-app -o jsonpath='{.spec.clusterIP}'
# Resolve the Service DNS name from inside the selected Pod.
kubectl exec deployment/flask-app -- python -c 'import socket; print(socket.gethostbyname("flask-app.default.svc.cluster.local"))'
# Make the bounded HTTP request from inside the selected Pod; inspect the result.
kubectl exec deployment/flask-app -- python -c 'import urllib.request; print(urllib.request.urlopen("http://flask-app.default.svc.cluster.local/healthz", timeout=5).read().decode())'
```

**Controlled failure:** Stop port-forwarding with Ctrl+C first. In the verified local lab, change only the lab Service selector (no source file change):

```bash
# Replace the lab Service selector with a label that matches no Pods.
kubectl patch service flask-app --type=json -p '[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"deliberately-missing"}}]'
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl get endpointslices -l kubernetes.io/service-name=flask-app
```

Wait for EndpointSlices to drain and repeat the in-Pod HTTP test, which should fail. Restore the exact original selector and manifest:

```bash
# Restore the exact canonical lab Service selector.
kubectl patch service flask-app --type=json -p '[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"flask-app"}}]'
# Create or update the lab resources declared in manifests/chapter-04/flask-service.yaml.
kubectl apply -f manifests/chapter-04/flask-service.yaml
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl get endpointslices -l kubernetes.io/service-name=flask-app
```

Repeat the in-Pod HTTP test after ready endpoints return. If you restart port-forwarding, stop it with Ctrl+C when finished. **Keep** the Service and Deployment for the next chapter. If requests fail, investigate the request path—Service selector, ready Pod endpoints, target port, and application response.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness uses separate, disposable validation profiles; it may require earlier automated chapters before this checkpoint.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 04
```

A PASS covers automated checks only. Do not use the harness against production.

**Next:** [Chapter 5](../chapter-05-configuration/README.md).
