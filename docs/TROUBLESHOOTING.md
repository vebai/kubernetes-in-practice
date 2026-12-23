# Troubleshooting: inspect evidence before changing anything

**First establish where commands are going:**

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect nodes in the selected cluster/namespace.
kubectl get nodes
# Inspect pods in the selected cluster/namespace.
kubectl get pods -A
```

**Then narrow the failing layer:**

```bash
# Inspect deployment,service,pods in the selected cluster/namespace.
kubectl get deployment,service,pods
# Inspect detailed resource state, conditions and events for deployment flask-app.
kubectl describe deployment flask-app
# List recent Kubernetes events ordered by last timestamp.
kubectl get events --sort-by=.lastTimestamp
# Read recent application logs for the selected workload.
kubectl logs deployment/flask-app --tail=60
# Inspect EndpointSlices associated with the Flask Service to identify eligible backends.
kubectl get endpointslices -l kubernetes.io/service-name=flask-app
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app
```

If Pods are `Pending`, inspect the scheduler events and resource requests. For `ImagePullBackOff`, check the exact image/tag and whether the image is accessible from **that** cluster. For `CrashLoopBackOff`, inspect `kubectl logs --previous` on the relevant Pod and its exit code. A Service with no endpoints usually points to a label/selector mismatch or unready Pods.

For configuration errors, inspect the referenced ConfigMap/Secret **names and keys** without printing secret values. For NetworkPolicy, confirm your CNI enforces it, the client Pod labels and namespace are correct, and the expected ports are allowed.

Make the smallest justified change, then repeat the original request or readiness check. See [Chapter 8's diagnostic exercise](../chapters/chapter-08-troubleshooting/README.md).

On EKS, also confirm AWS identity/Region, ECR image digest, Ingress controller resources, ALB target health and relevant AWS service quotas before changing infrastructure.
