# Chapter 11 — Operate EKS safely

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** Check application, cluster, ALB and metrics evidence without mutating resources; distinguish configured controls from observed behaviour.

**Where to run:** Your local terminal, repository root, exact approved AWS identity, Region and EKS context, `flask` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Inspect application and platform health, permissions, add-ons, storage requirements and operational evidence on an EKS cluster you already control.

**Prerequisites:** the optional Chapter 10 EKS exercise is running. These commands are **read-only**; they do not create or remove infrastructure. Check the AWS account and target cluster first:

```bash
# Identify the active AWS account and caller; stop if not the authorised lab identity.
aws sts get-caller-identity
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect nodes in the selected cluster/namespace.
kubectl get nodes -L topology.kubernetes.io/zone
# Inspect deployment,pods,service,ingress,hpa,pdb in the selected cluster/namespace.
kubectl get deployment,pods,service,ingress,hpa,pdb -n flask
# List recent Kubernetes events ordered by last timestamp.
kubectl get events -n flask --sort-by=.lastTimestamp
# Read recent application logs for the selected workload.
kubectl logs deployment/flask-app -n flask --tail=40
# Inspect the release status in the selected namespace.
helm status flask-app -n flask
```

**Decisions to investigate:** Does the current identity have the intended access? Are Pods schedulable and Ready? Can the load balancer reach a healthy backend? Is the HPA receiving metrics? Does your EKS Auto Mode CNI and policy configuration support the network isolation you intend to use?

```bash
# Set the intended AWS Region; keep it consistent with the cluster configuration.
export AWS_REGION=eu-west-2
# Set the approved lab cluster name.
export CLUSTER_NAME=flask-eks
# List the add-ons registered for the chosen EKS cluster.
aws eks list-addons --cluster-name "$CLUSTER_NAME" --region "$AWS_REGION"
# Inspect ingressclass in the selected cluster/namespace.
kubectl get ingressclass
# Inspect storageclass in the selected cluster/namespace.
kubectl get storageclass
# Inspect apiservice v1beta1.metrics.k8s.io in the selected cluster/namespace.
kubectl get apiservice v1beta1.metrics.k8s.io
# Request current per-Pod CPU and memory metrics from Metrics Server.
kubectl top pods -n flask
```

The example variables must match the actual approved account/cluster/Region; change them consistently if you deliberately chose a different lab. If `kubectl top pods` reports `Metrics API not available`, use the [Chapter 10 Metrics Server guide](../chapter-10-eks/README.md#enable-metrics-server-on-eks) to check the installation before scheduling any changes.

The presence of an add-on or Kubernetes resource alone does not prove it is correctly configured. Investigate warnings and service behaviour before applying any updates. See [Troubleshooting](../../docs/TROUBLESHOOTING.md).

**Cleanup:** no resources are created by this read-only checklist; keep the same cluster for Chapter 12 if you intend to finish the final project.


## Verify operational behaviour

Confirm target-group health, external HTTP responses, metrics and HPA conditions in the environment you control. Follow the [Chapter 10 ALB checks](../chapter-10-eks/README.md) and confirm the listener's target group reports healthy IP targets. Read HPA conditions without changing them:

```bash
# Inspect detailed resource state, conditions and events for hpa flask-app -n flask.
kubectl describe hpa flask-app -n flask
# Inspect pods in the selected cluster/namespace.
kubectl get pods -n flask -o wide
```

Metrics, target readiness and real HTTP evidence answer different questions. Check Pod placement with `kubectl get pods -n flask -o wide`: Ready nodes across multiple Availability Zones do not prove the application Pods are distributed across those nodes.

For optional read-only AWS inspection, run `bash validation/aws-live/11-observe.sh` from the repository root after following [the AWS validation guide](../../validation/aws-live/README.md). This requires an exact AWS account and a verified Kubernetes context.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness checks files and renders configurations without creating EKS; live AWS checks require separate authorisation.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 11
```

A PASS covers automated checks only. For chargeable EKS stages, see the [separate AWS live guide](../../validation/aws-live/README.md).

**Next:** [Chapter 12](../chapter-12-final-project/README.md).
