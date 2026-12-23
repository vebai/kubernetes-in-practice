# Prepare your Kubernetes learning environment

Run these commands from your **own computer's terminal** (macOS, Linux or WSL 2). Commands without `$` are intended to be copied as written. Follow the matching chapter's README for the exact starting directory.

## 1. Docker and curl

Install and start Docker Desktop on macOS or Windows (enable Docker Desktop's WSL 2 integration for Linux commands on Windows), or Docker Engine on Linux. Ubuntu/Debian package option:

```bash
# Refresh package metadata from the configured Ubuntu/Debian repositories.
sudo apt update
# Install the named packages on the authorised lab host using its distribution package manager.
sudo apt install -y docker.io curl
# Start Docker now and enable it at boot.
sudo systemctl enable --now docker
```

Fedora distribution package option:

```bash
# Install the named packages on the authorised lab host using its distribution package manager.
sudo dnf install -y moby-engine curl
# Start Docker now and enable it at boot.
sudo systemctl enable --now docker
```

macOS with Homebrew:

```bash
# Install the named CLI tools or Docker Desktop using Homebrew.
brew install --cask docker-desktop
```

Start Docker Desktop manually. Check that the engine is accessible:

```bash
# Display the installed tool version and check access to the engine.
docker version
# Run Docker's disposable test image and remove the completed container.
docker run --rm hello-world
# Display the installed tool version.
curl --version
```

On Linux you may need an authorised `sudo docker` setup. Adding someone to the Docker group grants root-equivalent host privileges; do not do so casually. Use the official vendor installation guides when distribution packages differ.

## 2. Install and verify Minikube, kubectl and Helm

Follow the supported platform instructions for [Minikube](https://minikube.sigs.k8s.io/docs/start/), [kubectl](https://kubernetes.io/docs/tasks/tools/) and [Helm](https://helm.sh/docs/intro/install/). For macOS with Homebrew:

```bash
# Install the named CLI tools or Docker Desktop using Homebrew.
brew install minikube kubectl helm
```

Verify the installed tools:

```bash
# Display the installed tool version.
minikube version
# Display the installed tool version.
kubectl version --client
# Display the installed tool version.
helm version
```

Chapters use the Kubernetes version documented in the book; verify the version is supported by your Minikube release. On a MacBook, Docker Desktop must be running before starting Minikube with the Docker driver. For the NetworkPolicy exercise, use a supported CNI with enforcement (the security lab uses Calico).

## 3. Start the local cluster (when you reach Chapter 2)

```bash
# Create/start the local Minikube cluster using Docker.
minikube start --driver=docker
# Display the active Kubernetes context; stop if it is not the intended lab cluster.
kubectl config current-context
# Inspect nodes in the selected cluster/namespace.
kubectl get nodes
```

Expected current context: `minikube`; the node eventually reports `Ready`. If you have other Kubernetes contexts, explicitly switch to `minikube` before applying resources.

## 4. Optional AWS EKS tools (Chapters 10–12 only)

Install [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and [`eksctl`](https://eksctl.io/installation/) from their official sources. Configure a non-production AWS identity with appropriate permissions; prefer temporary, federated credentials over static access keys. Verify:

```bash
# Display the installed tool version.
aws --version
# Display the installed tool version.
eksctl version
# Identify the active AWS account and caller; stop if not the authorised lab identity.
aws sts get-caller-identity
```

Choose `eu-west-2` (London) for the documented EKS example, or adjust every EKS-related file consistently. Check the available EKS Kubernetes versions before creating a cluster. Read [AWS costs and safety](EKS-SAFETY.md) first.

## Optional chapter-by-chapter validation

The manual book labs and the repository automated harness are alternative routes. For the harness, use the distinct `book-k8s-validation` and `book-k8s-security` profiles, check Docker Desktop capacity and run `bash validation/preflight.sh` followed by `bash validation/run.sh 01` from the repository root. For the AWS live path, see `validation/aws-live/README.md`; the local harness never creates AWS resources.

## General rules

- Work from the repository root unless the chapter guide says otherwise.
- Never put credentials, access keys, real secrets or personal kubeconfig files into Git.
- A failed command is a reason to inspect the error, version, context, prerequisites and permissions—not to delete resources indiscriminately.
