# Chapter 12 — Production-style Kubernetes deployment

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The capstone release has the intended workload and controls, replacement Pods become Ready, HTTP is verified and AWS resources are cleaned up or deliberately retained only as authorised.

**Where to run:** Your local terminal, repository root, exact approved AWS identity, Region and EKS context, `flask` namespace. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Prove the complete request path, inspect HPA and PDB controls, observe workload recovery, and prepare evidence for a safe release or rollback.

**Prerequisites:** You already deployed Chapter 10's Helm release in the intended EKS account/Region. Confirm the active Kubernetes context and ECR image before making changes; read [EKS safety](../../docs/EKS-SAFETY.md) first.

From the repository root:

```bash
# Identify the active AWS account and caller; stop if not the authorised lab identity.
aws sts get-caller-identity
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# List Helm releases in the specified namespace(s).
helm list -n flask
# Inspect deployment,service,ingress,hpa,pdb in the selected cluster/namespace.
kubectl get deployment,service,ingress,hpa,pdb -n flask
# Inspect pods in the selected cluster/namespace.
kubectl get pods -n flask -o wide
```

[`eks/values-capstone.yaml`](../../eks/values-capstone.yaml) adds capstone replica, resource, availability and topology-spread settings. Use the actual ECR repository as a Helm override, leaving the committed source unchanged. Set `AWS_REGION` and `ECR_REPOSITORY` to the authorised Chapter 10 values and obtain the account-specific registry from the verified identity. Compare the image tag/digest with the prior release before proceeding. The chart implements `topologySpread.enabled` as an optional feature so local Helm exercises remain compatible.

**Check before applying:**

```bash
# Set the intended AWS Region; keep it consistent with the cluster configuration.
export AWS_REGION=eu-west-2
# Set the lab ECR repository name.
export ECR_REPOSITORY=flask-app
# Retrieve the active caller's account ID.
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
# Construct the account-specific ECR registry hostname.
export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
# Inspect the image tag and digest in your approved ECR repository.
aws ecr describe-images --region "$AWS_REGION" --repository-name "$ECR_REPOSITORY" --image-ids imageTag=v2.3.0
# Lint the chart with the selected values and overrides; no installation.
helm lint helm/flask-app -f eks/values-capstone.yaml --set-string image.repository="${ECR_REGISTRY}/${ECR_REPOSITORY}"
# Render the release manifests locally for review; no cluster change.
helm template flask-app helm/flask-app -n flask -f eks/values-capstone.yaml --set-string image.repository="${ECR_REGISTRY}/${ECR_REPOSITORY}" > /tmp/flask-capstone.yaml
# List release revisions before choosing an upgrade or rollback.
helm history flask-app -n flask
```

Only after reviewing the rendered release, confirming the EKS context and approving costs, quotas and desired capacity, upgrade the existing lab release (this may increase billable capacity):

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Install or update the named lab Helm release with the chosen values and wait for readiness.
helm upgrade --install flask-app helm/flask-app -n flask -f eks/values-capstone.yaml --set-string image.repository="${ECR_REGISTRY}/${ECR_REPOSITORY}" --wait --timeout 10m
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app -n flask
# Inspect deployment,pods,hpa,pdb,ingress in the selected cluster/namespace.
kubectl get deployment,pods,hpa,pdb,ingress -n flask -o wide
# Read recent application logs for the selected workload.
kubectl logs deployment/flask-app -n flask --tail=40
```

Expect at least three Ready replicas once the HPA converges, HPA minimum 3, PDB minimum 2 and an external HTTP response as in Chapter 10. Verify actual ALB target health.  A cluster may require multiple AZs and sufficient capacity to meet your intended distribution and disruption objectives.

**Controlled recovery:** after taking note of the current release revision, inspect rollout history, deliberately remove **one lab-owned Pod**, and verify a replacement appears and the application's HTTP endpoint still works. Do not delete nodes or cluster resources to simulate a failure.

```bash
# Inspect pods in the selected cluster/namespace.
kubectl get pods -n flask -l app.kubernetes.io/name=flask-app
# List release revisions before choosing an upgrade or rollback.
helm history flask-app -n flask
```

Replace `POD_NAME` below with the exact lab-owned application Pod you just inspected. Delete only one and watch reconciliation; repeat listing until a different Ready Pod appears.

```bash
# Delete only the inspected lab-owned Pod (replace POD_NAME); the Deployment should create another.
kubectl delete pod POD_NAME -n flask
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app -n flask
# Inspect pods in the selected cluster/namespace.
kubectl get pods -n flask -l app.kubernetes.io/name=flask-app
```

If a new release is faulty, review revision history and roll back to the intended previous revision (replace `REVISION` with the verified revision number):

```bash
# List release revisions before choosing an upgrade or rollback.
helm history flask-app -n flask
# Restore the specifically verified earlier Helm revision (replace REVISION).
helm rollback flask-app REVISION -n flask --wait --timeout 10m
# Wait for the workload rollout to complete; inspect the failure if it times out.
kubectl rollout status deployment/flask-app -n flask
# Inspect the release status in the selected namespace.
helm status flask-app -n flask
```

Repeat Chapter 10's external `/healthz` and `/` tests and compare the actual image with the intended revision. Do not copy a revision number from a different environment.

**Finish with AWS cleanup**: [Remove the workload, inspect ALBs, then remove the cluster and lab ECR repository](../../docs/CLEANUP.md). EKS billing can continue until cleanup is confirmed.


## Verification boundaries

Verify that the release serves traffic, replacement Pods become Ready, and Helm returns to the intended image after rollback. Helm 4 supports `--rollback-on-failure` (Helm 3 uses `--atomic`).

Inspect where Pods actually run. `ScheduleAnyway` is a scheduling preference and does not establish multi-AZ placement. Deleting a Pod is not a test of PodDisruptionBudget eviction enforcement. CPU-driven HPA scale-out, loss of a node or Availability Zone, and EKS NetworkPolicy enforcement require separate controlled tests. Do not claim those outcomes based on a successful deployment alone.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness checks files and renders configurations without creating EKS; live AWS checks require separate authorisation.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 12
```

A PASS covers automated checks only. For chargeable EKS stages, see the [separate AWS live guide](../../validation/aws-live/README.md).

**Next:** [Chapter index](../../README.md#choose-your-chapter).
