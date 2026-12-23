# Safe cleanup by environment

Run these commands from your **local terminal**. Identify your exact active cluster before removing anything; do not use a production context:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect namespaces in the selected cluster/namespace.
kubectl get namespaces
```

## Local Docker image/container

```bash
# List lab Flask containers and their state/port mappings.
docker ps -a --filter name=flask-app
# Stop and remove only the named, verified lab container; retain the image.
docker rm -f flask-app   # only if this is your lab container
```

Keep image versions used by subsequent chapters. Do not run `docker system prune -a --volumes` on a shared machine.

## Local Minikube exercises

From the correct local context, inspect what you own before removing:

```bash
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect deployments,services,configmaps,hpa in the selected cluster/namespace.
kubectl get deployments,services,configmaps,hpa
```

If the lab has finished and no other workloads use the cluster, you may remove **only the lab-created resources** or intentionally delete the dedicated cluster profile:

```bash
# Permanently delete only the named dedicated lab profile and its cluster data.
minikube delete -p book-k8s-security
```

This removes the **dedicated** Chapter 7 profile. The book's separate hand-built lab may instead use `security-lab`; delete only the profile you actually created. The automated suite also uses `book-k8s-validation` for its main local profile. For the main Minikube profile, `minikube delete` removes the entire local cluster; verify it contains no other work before running.

## Helm (local or EKS)

```bash
# List Helm releases in the specified namespace(s).
helm list -A
# Remove the verified lab Helm release from its namespace.
helm uninstall flask-app -n flask
```

Run Helm uninstallation only if that release and namespace belong to your exercise. The namespace may remain; examine it separately. The release may be named differently in a local exercise.

## AWS EKS (cost-sensitive)

1. Confirm your AWS account, Region and Kubernetes context. If you used the guarded live-validation workflow, use its [Stage 99 cleanup](../validation/aws-live/README.md#stage-99-cloud-cleanup--destructive) rather than mixing manual and automated ownership state. Inspect the deployed Helm release, Ingress and load balancer.
2. Uninstall the lab Helm release and **verify that AWS-created ALBs, target groups and security groups have gone**.
3. Remove lab-created IngressClass and IngressClassParams objects only when nothing else uses them.
4. Review `eks/cluster.yaml`, confirm the intended cluster name and Region, and *then* run `eksctl delete cluster -f eks/cluster.yaml --wait` if you have explicitly chosen to destroy it.
5. Verify cluster deletion in EKS and inspect EC2 networking, ECR images, CloudWatch logs and remaining billable resources. Remove the lab ECR repository separately after confirming its images are no longer needed.

### Manual AWS cleanup commands

Use this only for resources you created manually in Chapter 10; use Stage 99 for the guarded live workflow. Run from the repository root, with the approved AWS identity, Region and EKS kubeconfig context. Confirm the ALB hostname and its AWS target group details **before** uninstalling the release, and retain them for comparison. Avoid running the following as one unattended block.

```bash
# Verify the caller and account before any deletion.
aws sts get-caller-identity
# Verify the current cluster before removing the workload.
kubectl config current-context
# Inspect the exact release, Ingress and its load balancer address.
helm status flask-app -n flask
kubectl get ingress flask-app -n flask
# Uninstall only the confirmed lab release.
helm uninstall flask-app -n flask --wait --timeout 10m
```

Wait for AWS to remove the lab ALB and target group. Check them in the AWS Console or compare the following read-only inventory with the details recorded before uninstall. The example uses London; substitute the verified Region only if you used another one.

```bash
# Inspect load balancers in the lab Region; identify the previously recorded lab ALB.
aws elbv2 describe-load-balancers --region eu-west-2
# Inspect target groups in the same Region.
aws elbv2 describe-target-groups --region eu-west-2
```

Do not delete the cluster until the lab ALB and target group have gone; investigate a timeout or remaining security group rather than deleting unrelated resources. Only if the IngressClass is dedicated to your lab and no other workloads use it:

```bash
# Inspect the class and parameters before removing them.
kubectl get ingressclass alb
kubectl get ingressclassparams alb
# Remove the lab-owned class and params in that order.
kubectl delete -f eks/alb-ingress-class.yaml
kubectl delete -f eks/alb-ingress-class-params.yaml
```

Review the exact cluster name/Region in the file and confirm deliberate destruction of the owned EKS cluster:

```bash
# Permanently delete the confirmed lab cluster and wait for deletion.
eksctl delete cluster -f eks/cluster.yaml --wait
# Verify the lab cluster no longer appears in the London Region.
aws eks list-clusters --region eu-west-2
# Inspect remaining lab ECR images; deleting the cluster does not remove them.
aws ecr describe-images --region eu-west-2 --repository-name flask-app
```

If the repository is solely lab-owned and you no longer need its only documented image, explicitly remove that tag, then delete the empty repository. Stop if any extra tags or workloads depend on it. Do not use `--force` to delete unexpected images.

```bash
# Delete the exact verified lab image tag (permanent unless you rebuild/push it).
aws ecr batch-delete-image --region eu-west-2 --repository-name flask-app --image-ids imageTag=v2.3.0
# Delete the now-empty, dedicated lab repository; non-empty repositories should be investigated.
aws ecr delete-repository --region eu-west-2 --repository-name flask-app
# Inspect the remaining repositories in the Region.
aws ecr describe-repositories --region eu-west-2
```

In the AWS Console, inspect the other billable resource types listed below, including the exact cluster's CloudFormation stacks and related network assets. Check billing after usage reporting catches up.

Deleting a Kubernetes workload does not automatically mean the cluster, ECR repository or every load balancer has been deleted. The author independently checked EKS, ECR, ELBv2 and CloudFormation after the November 2026 lab, but also recommends reviewing NAT gateways, EC2 instances, elastic IPs, ENIs, VPCs and delayed billing before declaring costs finished. Do not use blanket deletion commands on other people's resources.
