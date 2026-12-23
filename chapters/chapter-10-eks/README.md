# Chapter 10 — Deploy to Amazon EKS (optional AWS lab)

[All chapters](../../README.md#choose-your-chapter) · [Setup](../../docs/SETUP.md) · [Troubleshooting](../../docs/TROUBLESHOOTING.md) · [Cleanup](../../docs/CLEANUP.md)

**Success criteria:** The approved ECR image exists, EKS nodes and workload become Ready, the ALB has healthy IP targets and external HTTP succeeds; keep the cluster only for immediate follow-on work.

**Where to run:** Your local terminal, repository root, approved AWS identity and Region, EKS context only after cluster creation, `flask` namespace for Helm. Run commands individually and compare outputs before advancing. Confirm the intended cluster and namespace before any apply, upgrade or delete.

**Goal:** Publish the known-good image to Amazon ECR, create an EKS Auto Mode cluster and deploy the Helm release through an Application Load Balancer.

**This lab costs money.** It is not required for Chapters 1–9. Before proceeding, read [EKS safety and costs](../../docs/EKS-SAFETY.md). You need AWS CLI v2, `eksctl`, Docker, Helm and `kubectl`, plus appropriate permissions in a **non-production** AWS account.

From the **repository root**, verify identity first. This manual path uses the London Region as in the book. If changing Region, make the cluster YAML, CLI variables, ECR URI and all following commands consistent. Check your AWS Budget alert, pricing estimate, service quotas and intended cleanup window before proceeding; a budget alerts but does not stop billing. For guarded, staged creation, prefer the [AWS live-validation workflow](../../validation/aws-live/README.md).

```bash
# Set the intended AWS Region; keep it consistent with the cluster configuration.
export AWS_REGION=eu-west-2
# Use the same Region for CLI defaults.
export AWS_DEFAULT_REGION="$AWS_REGION"
# Set the approved lab cluster name.
export CLUSTER_NAME=flask-eks
# Set the lab ECR repository name.
export ECR_REPOSITORY=flask-app
# Choose the exact application image tag.
export IMAGE_TAG=v2.3.0
# Identify the active AWS account and caller; stop if not the authorised lab identity.
aws sts get-caller-identity
# List available EKS Kubernetes versions in the selected Region.
aws eks describe-cluster-versions --region "$AWS_REGION" --query 'clusterVersions[].clusterVersion' --output text
```

**Before creating resources:** inspect [`eks/cluster.yaml`](../../eks/cluster.yaml), confirm `flask-eks`, `eu-west-2` and the supported Kubernetes version. If your account already has a repository or cluster with that name, do not recreate it blindly. The next create commands are **opt-in** and may incur charges. Inspect existing resources first:

```bash
# List existing EKS clusters to detect name collisions before creating anything.
aws eks list-clusters --region "$AWS_REGION"
# List existing ECR repositories to detect name collisions.
aws ecr describe-repositories --region "$AWS_REGION"
```

Stop if the target names already exist and ownership is uncertain. Do not force-delete an existing image or repository to resolve a collision. 

```bash
# Create the lab ECR repository with immutable tags (chargeable storage may follow).
aws ecr create-repository --repository-name "$ECR_REPOSITORY" --image-tag-mutability IMMUTABLE
# Retrieve the active caller's account ID.
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
# Construct the account-specific ECR registry hostname.
export ECR_REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
# Authenticate Docker to ECR using a short-lived token via stdin, not command history.
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
# Build the specified application image from the supplied build context and tag it.
docker build --platform linux/amd64 -t "${ECR_REGISTRY}/flask-app:${IMAGE_TAG}" ./flask-app/versions/v2.3.0
# Publish the tagged application image to your approved ECR repository (storage/transfer may incur costs).
docker push "${ECR_REGISTRY}/flask-app:${IMAGE_TAG}"
```

Verify the published tag and digest before provisioning:

```bash
# Inspect the image tag and digest in your approved ECR repository.
aws ecr describe-images --region "$AWS_REGION" --repository-name "$ECR_REPOSITORY" --image-ids imageTag="$IMAGE_TAG" --query 'imageDetails[0].imageDigest' --output text
```

Use Helm's command-line override for the image repository instead of editing the committed values. For the internet-facing ALB, make a disposable local copy of the IngressClassParams (ensure the destination does not already exist), and restrict `spec.inboundCIDRs` to your authorised public IPv4 egress address `/32`. Verify the egress address from the location you will use for HTTP requests. Do not use `0.0.0.0/0` or expose sensitive data. The existing source manifest does not specify this field; the guarded AWS live scripts generate a restricted manifest automatically.

```bash
# Make an editable temporary copy of the ALB params; keep the source unchanged.
cp eks/alb-ingress-class-params.yaml /tmp/flask-eks-lab-alb-params.yaml
```

In your editor, add an `inboundCIDRs` list under `spec`, alongside `scheme` and `targetType`, containing your verified `/32` only. Review the file before applying. Only when the AWS version, account, Region, quotas, budget and restricted CIDR are confirmed:

```bash
# Create the approved EKS Auto Mode cluster from the configuration; this incurs charges.
eksctl create cluster -f eks/cluster.yaml
# Write/update a kubeconfig context for the approved EKS cluster and select its alias.
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER_NAME" --alias "$CLUSTER_NAME"
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect nodes in the selected cluster/namespace.
kubectl get nodes
# Create or update the lab resources declared in /tmp/flask-eks-lab-alb-params.yaml.
kubectl apply -f /tmp/flask-eks-lab-alb-params.yaml
# Create or update the lab resources declared in eks/alb-ingress-class.yaml.
kubectl apply -f eks/alb-ingress-class.yaml
# Render the namespace without creating it, then apply the rendered YAML idempotently.
kubectl create namespace flask --dry-run=client -o yaml | kubectl apply -f -
# Lint the chart with the selected values and overrides; no installation.
helm lint helm/flask-app -f eks/values-eks.yaml --set-string image.repository="${ECR_REGISTRY}/flask-app"
# Install or update the named lab Helm release with the chosen values and wait for readiness.
helm upgrade --install flask-app helm/flask-app -n flask -f eks/values-eks.yaml --set-string image.repository="${ECR_REGISTRY}/flask-app" --wait --timeout 10m
# Inspect deployment,pods,service,ingress in the selected cluster/namespace.
kubectl get deployment,pods,service,ingress -n flask
```

Verify the application's external HTTP path, the ALB state, target health and HPA. Wait until the Ingress has an address, then run these commands on the same approved workstation (not in a Pod):

```bash
# Read the exact hostname assigned to the lab Ingress.
ALB_HOST="$(kubectl get ingress flask-app -n flask -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')"
# Print the discovered ALB hostname for ownership verification.
printf '%s\n' "$ALB_HOST"
```

Only proceed if the hostname is non-empty and belongs to this lab. If the address is absent, inspect `kubectl describe ingress flask-app -n flask` and events instead of testing an empty URL.

```bash
# Make a bounded external HTTP request to the verified lab ALB; fail on HTTP errors.
curl --fail --max-time 25 "http://$ALB_HOST/healthz"
# Make a bounded external HTTP request to the verified lab ALB; fail on HTTP errors.
curl --fail --max-time 25 "http://$ALB_HOST/"
```

Expected `{"status":"alive"}` and application version `v2.3.0`. In the AWS Console (EC2 → Load Balancers), match the hostname exactly, inspect the listener/rule and target group, and verify healthy IP targets. The Ingress, Service and EndpointSlice describe configuration and eligible backends; the actual IP-target request path is client → ALB → target group → Pod IP:5000 → Flask. DNS resolves the ALB hostname before connection. Confirm the target group's actual health-check path independently; do not assume the annotation was honoured.

## Enable Metrics Server on EKS

Check whether Metrics Server is already installed on the authorised EKS cluster:

```bash
# List the add-ons registered for the chosen EKS cluster.
aws eks list-addons --cluster-name "$CLUSTER_NAME" --region "$AWS_REGION"
# Inspect apiservice v1beta1.metrics.k8s.io in the selected cluster/namespace.
kubectl get apiservice v1beta1.metrics.k8s.io
```

If the add-on and Metrics API are both absent, install the [Metrics Server community add-on](https://docs.aws.amazon.com/eks/latest/userguide/metrics-server.html) from the cluster’s **Add-ons** tab in the EKS console. If the API service already exists, inspect that installation before making changes. Wait for the EKS add-on to become `ACTIVE`, then verify the API and Pod metrics:

```bash
# Wait until the Metrics API reports Available.
kubectl wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=120s
# Request current per-Pod CPU and memory metrics from Metrics Server.
kubectl top pods -n flask
# Inspect hpa in the selected cluster/namespace.
kubectl get hpa -n flask
```

**Cleanup is a separate, required step:** uninstall the Helm release, verify load balancers have gone, delete cluster resources only after confirmation, and inspect ECR. Follow [the EKS cleanup sequence](../../docs/CLEANUP.md).


## Optional tested automation path

The manual book exercise above is self-contained. If you use the **companion** files instead, keep the repository root as the working directory: the chart is `helm/flask-app`, the EKS override is `eks/values-eks.yaml`, and the cluster source is `eks/cluster.yaml`. Use `bash validation/aws-live/00-preflight.sh` for read-only checks and the staged scripts in [AWS live validation](../../validation/aws-live/README.md) for expressly authorised, chargeable deployment and cleanup. The tested process overrides `image.repository` with the actual ECR URI through Helm `--set-string`; it does not require committing a personal registry address into `values-eks.yaml`. The live script also generates a per-operator restricted ALB `inboundCIDRs` manifest in ignored local state. During initial Auto Mode capacity provisioning, Metrics Server may report `DEGRADED` transiently; inspect `health.issues` and wait within defined limits rather than immediately reinstalling the add-on.

## Optional automated validation

From the repository root, follow the [validation guide](../../validation/README.md). The local harness checks files and renders configurations without creating EKS; live AWS checks require separate authorisation.

```bash
# Run the specified validation chapter(s); stop at the first unexpected failure.
bash validation/run.sh 10
```

A PASS covers automated checks only. For chargeable EKS stages, see the [separate AWS live guide](../../validation/aws-live/README.md).

**Next:** [Chapter 11](../chapter-11-eks-operations/README.md).
