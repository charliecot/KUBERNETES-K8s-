# Deploying React, Django and MongoDB on AWS EC2 Using Kubernetes
## Complete Installation and Usage Guide for the Required Packages

**Environment:** AWS EC2, Ubuntu Server, Kubernetes, React, Django, MongoDB, Traefik and AWS services.

**Purpose:** Understand what each package does, install it correctly, verify the installation, and learn how to use it during deployment.

---

# PART 1 — Understand the Two Kubernetes Deployment Methods

Before installing anything, understand that there are two major ways to run Kubernetes on AWS.

## Method A: Self-managed Kubernetes using kubeadm

You create an EC2 instance and install the Kubernetes components yourself.

You are responsible for:
- Installing the container runtime.
- Installing Kubernetes components.
- Initializing the cluster.
- Installing the networking plugin.
- Installing an Ingress Controller.
- Configuring storage.
- Managing cluster upgrades and maintenance.

The main advantage is that you learn how Kubernetes works internally.

The disadvantage is that you manage almost everything yourself.

## Method B: Amazon EKS

Amazon provides the Kubernetes control plane as a managed service.

You do not manually install kubeadm or kubelet on the managed control plane.

AWS manages the Kubernetes control plane, while you configure worker nodes or managed compute, deploy your applications and install the add-ons your workloads need.

**Important:** Do not follow the kubeadm installation section if you are creating a managed EKS cluster.

---

# PART 2 — Recommended EC2 Configuration

For learning and experimenting with a self-managed Kubernetes cluster:

| Resource | Suggested starting configuration |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | x86_64 |
| CPU | 4 vCPUs |
| RAM | 8–16 GB |
| Storage | 40–80 GB EBS |
| Public IP | Elastic IP |
| Access | SSH |
| Kubernetes | kubeadm |

These are starting suggestions, not guaranteed production requirements. Your application, database and monitoring workloads determine the actual resources needed.

Your computer is relatively resource-constrained, so running the cluster on EC2 rather than trying to run a large local cluster can make sense.

**Important:** A single EC2 instance running the control plane and workloads is suitable for learning, but it is not a highly available production architecture. If the instance fails, your cluster becomes unavailable.

---

# PART 3 — Packages to Install and Their Responsibilities

First, understand the package categories.

| Package | What it does | Where it is installed |
|---|---|---|
| Ubuntu packages | Basic Linux utilities and dependencies | EC2 |
| containerd | Runs containers | EC2 |
| kubeadm | Initializes and manages cluster setup | Kubernetes nodes |
| kubelet | Runs and supervises Pods on each node | Kubernetes nodes |
| kubectl | Sends commands to Kubernetes | Your computer or EC2 |
| CNI plugin | Provides Pod networking | Kubernetes cluster |
| Helm | Installs and manages Kubernetes applications | Your computer or EC2 |
| Traefik | Routes external HTTP/HTTPS traffic | Kubernetes cluster |
| cert-manager | Automates TLS certificates | Kubernetes cluster |
| AWS CLI | Communicates with AWS services | Your computer or EC2 |
| eksctl | Creates and manages EKS clusters | Your computer |
| Git | Downloads and manages application source code | Your computer or EC2 |
| Docker Buildx | Builds container images | Your computer or CI/CD |
| Amazon ECR | Stores container images | AWS |
| EBS CSI Driver | Connects Kubernetes persistent storage to AWS EBS | Kubernetes cluster |
| Headlamp | Graphical Kubernetes management | Your computer or cluster |
| Metrics Server | Provides basic CPU and memory metrics | Kubernetes cluster |
| Prometheus | Collects monitoring metrics | Kubernetes cluster |
| Grafana | Displays monitoring dashboards | Kubernetes cluster |

You do not need to install all of these immediately. Some are essential, while others are optional.

---

# PART 4 — Prepare the Ubuntu EC2 Server

Connect to your EC2 instance using SSH.

From Windows PowerShell:

```powershell
ssh -i "my-key.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace:
- `my-key.pem` with your downloaded private key.
- `YOUR_EC2_PUBLIC_IP` with your EC2 public IP.

## 4.1 Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

### What do these commands do?

- `apt`: Ubuntu's package management tool.
- `update`: Refreshes the list of available packages.
- `upgrade`: Installs available updates.
- `-y`: Automatically confirms installation prompts.

## 4.2 Install basic packages

```bash
sudo apt install -y \
  curl \
  wget \
  git \
  vim \
  nano \
  ca-certificates \
  gnupg \
  lsb-release \
  apt-transport-https \
  software-properties-common \
  unzip \
  jq
```

### What each package does

| Package | Purpose |
|---|---|
| curl | Downloads files and communicates with HTTP APIs |
| wget | Downloads files from websites |
| git | Downloads and manages source code |
| vim | Terminal text editor |
| nano | Beginner-friendly terminal text editor |
| ca-certificates | Provides trusted certificate authorities for HTTPS |
| gnupg | Verifies and manages cryptographic signatures |
| lsb-release | Displays Linux distribution information |
| apt-transport-https | HTTPS transport support for APT |
| software-properties-common | Provides tools for managing software repositories |
| unzip | Extracts ZIP archives |
| jq | Reads and processes JSON data in the terminal |

### Examples of usage

Download a file:

```bash
wget https://example.com/file.zip
```

Download a file using curl:

```bash
curl -LO https://example.com/file.zip
```

Display Ubuntu information:

```bash
lsb_release -a
```

Display JSON in a readable format:

```bash
echo '{"name":"Django","port":8000}' | jq
```

Edit a configuration file:

```bash
sudo nano /etc/hosts
```

---

# PART 5 — Install the Container Runtime: containerd

## 5.1 What is a container runtime?

A container runtime is the software responsible for running containers.

For example, your Django application may be packaged into a container image. Kubernetes needs a runtime to create and run that container.

There are different container runtimes, including:
- containerd
- CRI-O

For this guide, use containerd.

### Understand the relationship

```text
Kubernetes
    |
    v
kubelet
    |
    v
Container Runtime Interface (CRI)
    |
    v
containerd
    |
    v
Running Containers
```

Kubernetes does not require Docker Engine to run containers.

Docker Engine is useful for building and managing images, but Kubernetes can run containers directly through containerd.

## 5.2 Install containerd

On Ubuntu:

```bash
sudo apt update
sudo apt install -y containerd
```

Check the version:

```bash
containerd --version
```

## 5.3 Generate the containerd configuration

Create the configuration directory:

```bash
sudo mkdir -p /etc/containerd
```

Generate the default configuration:

```bash
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Open the configuration:

```bash
sudo nano /etc/containerd/config.toml
```

Find:

```toml
SystemdCgroup = false
```

Change it to:

```toml
SystemdCgroup = true
```

Why?

Kubernetes and containerd should use compatible cgroup management. On a system using systemd, using the systemd cgroup driver is the recommended arrangement.

Restart containerd:

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Check its status:

```bash
sudo systemctl status containerd
```

Expected result: containerd should show `active (running)`.

### Useful containerd commands

```bash
sudo systemctl start containerd
sudo systemctl stop containerd
sudo systemctl restart containerd
sudo systemctl status containerd
```

You can also use `ctr`:

```bash
sudo ctr version
```

`ctr` is a low-level containerd client. For everyday Kubernetes management, you will normally use `kubectl`, not `ctr`.

**Remember:** containerd runs containers; it does not initialize your Kubernetes cluster. That is one of kubeadm's responsibilities.

Official reference: https://containerd.io/docs/

---

# PART 6 — Install Kubernetes Packages

Kubernetes has three important tools for a kubeadm installation.

## 6.1 kubeadm

**Purpose:** kubeadm helps you create and configure a Kubernetes cluster.

It handles tasks such as:
- Initializing the control plane.
- Generating cluster certificates.
- Configuring Kubernetes control-plane components.
- Generating commands for joining worker nodes.

Example:

```bash
sudo kubeadm init
```

This initializes a Kubernetes control plane.

## 6.2 kubelet

**Purpose:** kubelet is an agent that runs on each Kubernetes node.

It communicates with the Kubernetes control plane and makes sure the containers described by assigned Pods are running.

For example, when Kubernetes schedules a Django Pod on a node, kubelet works with the container runtime to make that Pod run.

## 6.3 kubectl

**Purpose:** kubectl is the command-line client you use to communicate with Kubernetes.

Examples:

```bash
kubectl get nodes
kubectl get pods
kubectl get services
kubectl get deployments
```

It is similar to using a command-line client to communicate with a remote server.

### Install kubeadm, kubelet and kubectl

The following example uses the Kubernetes v1.37 package repository. Kubernetes package repositories are version-specific. If you select another supported minor version, change the repository URL and keep your Kubernetes components compatible.

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
```

Download the repository signing key:

```bash
curl -fsSL \
  https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor \
  -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the repository:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Update package information:

```bash
sudo apt update
```

Install the packages:

```bash
sudo apt install -y kubelet kubeadm kubectl
```

Prevent accidental automatic upgrades:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

Check installation:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

### Why hold the packages?

Kubernetes components should be upgraded in a controlled manner. An automatic version change can create compatibility problems.

### Important kubeadm commands

```bash
sudo kubeadm init
```

Initializes the control plane.

```bash
sudo kubeadm token create --print-join-command
```

Generates a worker-node join command.

```bash
sudo kubeadm reset
```

Resets a kubeadm node. This is a destructive operation and should not be used casually.

Official reference: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

---

# PART 7 — Prepare Linux for Kubernetes

Before initializing the cluster, configure the operating system.

## 7.1 Disable swap

```bash
sudo swapoff -a
```

To prevent swap from being enabled again after reboot, inspect `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Comment out the swap entry if one exists.

## 7.2 Load required kernel modules

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Make them persistent:

```bash
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

## 7.3 Configure networking parameters

```bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply the configuration:

```bash
sudo sysctl --system
```

These settings support packet forwarding and network filtering needed by Kubernetes networking.

---

# PART 8 — Install a CNI Networking Plugin

## 8.1 What is CNI?

CNI means Container Network Interface.

Kubernetes uses a networking plugin to provide network connectivity to Pods.

For example:

- React runs inside one Pod.
- Django runs inside another Pod.
- MongoDB runs inside another Pod.

These Pods need network connectivity to communicate.

A CNI plugin provides the networking functionality.

Common options:

| CNI | Description |
|---|---|
| Flannel | Simple overlay networking |
| Calico | Networking and network policy support |
| Cilium | eBPF-based networking, security and observability |

For a beginner learning kubeadm, Flannel is a reasonable starting choice.

## 8.2 Initialize the cluster with kubeadm

For a single-node learning cluster:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

The CIDR above is commonly used with Flannel. The selected Pod CIDR must match the networking plugin configuration and must not conflict with your VPC or other network ranges.

After initialization, configure kubectl:

```bash
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Check the cluster:

```bash
kubectl get nodes
```

The node may initially show `NotReady`. That is expected until you install a compatible CNI plugin.

## 8.3 Install Flannel

Follow the current official Flannel installation instructions:

https://github.com/flannel-io/flannel

Apply the official release manifest, selecting a release compatible with your Kubernetes version and the Pod CIDR you configured.

Then check:

```bash
kubectl get pods -n kube-flannel
kubectl get nodes
```

You want the Flannel Pods to be running and the node to become `Ready`.

**Important:** Install one primary CNI plugin. Do not install Flannel, Calico and Cilium together as competing primary networking plugins.

---

# PART 9 — Install Helm

## 9.1 What is Helm?

Helm is a package manager for Kubernetes.

Think of it this way:

On Ubuntu, you use:

```bash
sudo apt install nginx
```

With Helm, you can install a Kubernetes application using a chart.

A Helm chart is a package containing Kubernetes resource templates and configuration.

For example, Traefik requires several Kubernetes resources. Helm can install and manage those resources for you.

## 9.2 Install Helm on Ubuntu

Use the official Helm installation instructions:

https://helm.sh/docs/intro/install/

One supported installation method is downloading and verifying the official release binary.

The following is an example of installing Helm using the official script:

```bash
curl -fsSL -o get_helm.sh \
  https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
```

Inspect the downloaded script:

```bash
less get_helm.sh
```

Run it:

```bash
chmod 700 get_helm.sh
./get_helm.sh
```

Verify:

```bash
helm version
```

## 9.3 Important Helm commands

Add a chart repository:

```bash
helm repo add traefik https://traefik.github.io/charts
```

Update repository information:

```bash
helm repo update
```

List repositories:

```bash
helm repo list
```

Search for charts:

```bash
helm search repo traefik
```

Install an application:

```bash
helm install my-traefik traefik/traefik
```

List installed releases:

```bash
helm list -A
```

Upgrade an application:

```bash
helm upgrade my-traefik traefik/traefik
```

Uninstall an application:

```bash
helm uninstall my-traefik
```

### Understand the important Helm terms

| Term | Meaning |
|---|---|
| Repository | A location containing Helm charts |
| Chart | The package definition |
| Release | An installed instance of a chart |
| values.yaml | Configuration values used by a chart |
| helm install | Installs a chart |
| helm upgrade | Updates an installed release |
| helm rollback | Returns to a previous release revision |

You will use Helm to install Traefik, cert-manager, Headlamp, monitoring tools and other Kubernetes applications.

---

# PART 10 — Install Traefik Ingress Controller

## 10.1 What does Traefik do?

Traefik is an Ingress Controller and reverse proxy.

Suppose you have:

- `dashboard.com` for React.
- `api.dashboard.com` for Django.

Traefik receives external HTTP/HTTPS traffic and forwards it to the appropriate Kubernetes Service.

Example:

```text
Internet
   |
   v
EC2 Public IP / Load Balancer
   |
   v
Traefik
   |
   |----------------------|
   |                      |
   v                      v
React Service        Django Service
   |                      |
   v                      v
React Pods            Django Pods
```

Traefik does not replace Kubernetes Services. It routes traffic to those Services.

## 10.2 Install Traefik

Add its official Helm repository:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
```

Create a namespace:

```bash
kubectl create namespace traefik
```

Install Traefik:

```bash
helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --set providers.kubernetesIngress.enabled=true \
  --wait
```

Verify:

```bash
kubectl get pods -n traefik
kubectl get services -n traefik
kubectl get ingressclass
```

## 10.3 Understand how you use Traefik

You create an Ingress resource that tells Traefik how to route requests.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dashboard-ingress
  namespace: dashboard
spec:
  ingressClassName: traefik
  rules:
    - host: dashboard.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: react-service
                port:
                  number: 80

    - host: api.dashboard.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: django-service
                port:
                  number: 8000
```

Apply it:

```bash
kubectl apply -f ingress.yaml
```

Check it:

```bash
kubectl get ingress -n dashboard
```

**Important:** This example assumes both Services exist in the `dashboard` namespace. An Ingress backend Service must be in the same namespace as the Ingress resource.

### AWS networking consideration

Installing Traefik does not automatically make it publicly accessible.

You must provide an external traffic entry point.

Possible approaches include:

1. AWS Network Load Balancer (NLB).
2. AWS Application Load Balancer (ALB) using the AWS Load Balancer Controller.
3. A deliberately configured public EC2 entry point that forwards traffic to Traefik.

For a simple AWS architecture, decide whether Traefik or the AWS Load Balancer Controller will be responsible for your external routing design. Do not assume that installing both automatically creates a working traffic path.

Official guide: https://doc.traefik.io/traefik/setup/kubernetes/

---

# PART 11 — Install cert-manager

## 11.1 What is cert-manager?

cert-manager automates the management of TLS certificates in Kubernetes.

For example, when users visit:

```text
https://dashboard.com
```

the website needs a valid TLS certificate.

cert-manager can request, install, renew and manage certificates from supported certificate authorities such as Let's Encrypt.

Without a valid certificate, your browser may show a security warning.

## 11.2 Install cert-manager

The official documentation recommends using its OCI Helm chart for current releases.

Example:

```bash
helm install cert-manager \
  oci://quay.io/jetstack/charts/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --wait
```

For a reproducible deployment, select and pin a specific compatible chart version using the current cert-manager installation documentation.

Verify:

```bash
kubectl get pods -n cert-manager
```

You should see components such as:

- cert-manager
- cert-manager-cainjector
- cert-manager-webhook

## 11.3 How do you use cert-manager?

You configure an Issuer or ClusterIssuer.

An Issuer works within one namespace.

A ClusterIssuer can be used by certificate resources across namespaces.

For example, a ClusterIssuer can request a Let's Encrypt certificate using an ACME challenge.

Your Ingress can then reference the TLS secret created by cert-manager.

A simplified TLS section looks like:

```yaml
spec:
  tls:
    - hosts:
        - dashboard.com
      secretName: dashboard-tls
```

This assumes you have already configured a suitable Issuer or ClusterIssuer and connected it to the certificate issuance process.

**Important:** Installing cert-manager alone does not give your website HTTPS. You must configure certificate issuance, DNS and/or HTTP challenge requirements, and the Ingress TLS configuration.

Official documentation:

https://cert-manager.io/docs/installation/helm/

---

# PART 12 — Install AWS CLI

## 12.1 What is AWS CLI?

AWS CLI is a command-line tool for interacting with Amazon Web Services.

Instead of performing every action in the AWS Console, you can use commands.

For example:

- Inspect EC2 instances.
- Manage ECR repositories.
- Inspect IAM information.
- Interact with EKS.
- Configure AWS services.

## 12.2 Install AWS CLI on Windows

Open PowerShell:

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Alternatively, use the official Windows installer instructions.

Check:

```powershell
aws --version
```

## 12.3 Install AWS CLI on Ubuntu

Download the official Linux installer:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
  -o "awscliv2.zip"
```

Extract:

```bash
unzip awscliv2.zip
```

Install:

```bash
sudo ./aws/install
```

Check:

```bash
aws --version
```

## 12.4 Configure AWS CLI

On your own computer:

```bash
aws configure
```

It asks for:

```text
AWS Access Key ID
AWS Secret Access Key
Default region name
Default output format
```

Use an IAM identity with only the permissions required for your work. Do not use your AWS root account credentials.

For an EC2 instance, prefer an attached IAM role rather than storing long-lived access keys on the server.

Check the identity:

```bash
aws sts get-caller-identity
```

Example:

```bash
aws ec2 describe-instances
```

This lists EC2 instances accessible to the configured identity.

Official documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

---

# PART 13 — Install Git

## 13.1 What is Git?

Git is a version-control system.

It helps you manage your application source code and track changes.

For example, your project may contain:

```text
my-project/
    frontend/
        React application
    backend/
        Django application
    deployment/
        Kubernetes manifests
```

You can store this project in a Git repository and download it onto EC2.

## 13.2 Install Git on Ubuntu

```bash
sudo apt update
sudo apt install -y git
```

Check:

```bash
git --version
```

## 13.3 Install Git on Windows

Using PowerShell:

```powershell
winget install --id Git.Git -e --source winget
```

Check:

```powershell
git --version
```

## 13.4 Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Clone a repository:

```bash
git clone https://github.com/username/project.git
```

Enter the project:

```bash
cd project
```

See the current changes:

```bash
git status
```

Download the latest changes from the configured remote branch:

```bash
git pull
```

Official installation:

https://git-scm.com/install

---

# PART 14 — Build Container Images with Docker Buildx

## 14.1 What is Docker Buildx?

Docker Buildx is a tool for building container images.

Your React and Django applications need to be packaged into images before Kubernetes can run them.

For example:

```text
Django source code
       |
       v
Dockerfile
       |
       v
Docker Buildx
       |
       v
Django container image
```

Buildx supports advanced image-building features, including multi-platform builds and build caching.

## 14.2 Where should you install Docker Buildx?

You can install Docker Desktop on your Windows development computer and use its Buildx functionality.

You do not need to install Docker Desktop on an Ubuntu EC2 server just because Kubernetes is running there.

Your EC2 Kubernetes nodes can use containerd as their runtime.

## 14.3 Verify Docker and Buildx

On Windows, open PowerShell:

```powershell
docker --version
docker buildx version
```

List available builders:

```powershell
docker buildx ls
```

Create and use a builder if needed:

```powershell
docker buildx create --name mybuilder --use
```

Inspect it:

```powershell
docker buildx inspect --bootstrap
```

## 14.4 Build a Django image

From the directory containing your Django Dockerfile:

```powershell
docker buildx build -t django-app:1.0 .
```

For a local image that you want to run locally, you can use:

```powershell
docker buildx build --load -t django-app:1.0 .
```

The `--load` option loads the resulting image into the local Docker image store for a single-platform build.

For an image you want to deploy to AWS, you will normally push it to a container registry.

---

# PART 15 — Amazon ECR: Store Your Container Images

## 15.1 What is ECR?

Amazon Elastic Container Registry (ECR) is AWS's container image registry.

It stores your application images.

For example:

```text
React Docker image
       |
       v
Amazon ECR

Django Docker image
       |
       v
Amazon ECR

MongoDB image
       |
       v
Container registry
```

Kubernetes nodes can pull the images they need from a registry.

ECR is useful because it integrates with AWS IAM and other AWS services.

## 15.2 Create an ECR repository

First, create a repository:

```bash
aws ecr create-repository \
  --repository-name django-app \
  --region YOUR_REGION
```

Create another repository for React:

```bash
aws ecr create-repository \
  --repository-name react-app \
  --region YOUR_REGION
```

Replace `YOUR_REGION` with your AWS region, for example `eu-west-1`.

## 15.3 Authenticate Docker to ECR

```bash
aws ecr get-login-password --region YOUR_REGION \
  | docker login \
    --username AWS \
    --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.YOUR_REGION.amazonaws.com
```

## 15.4 Tag your image

```bash
docker tag django-app:1.0 \
  YOUR_ACCOUNT_ID.dkr.ecr.YOUR_REGION.amazonaws.com/django-app:1.0
```

## 15.5 Push your image

```bash
docker push \
  YOUR_ACCOUNT_ID.dkr.ecr.YOUR_REGION.amazonaws.com/django-app:1.0
```

Your Django image is now stored in ECR.

Repeat the process for React.

**Important:** Your Kubernetes nodes also need permission to pull private ECR images. Configure the appropriate IAM permissions and image-pull authentication for your chosen cluster architecture.

Official ECR guide:

https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html

---

# PART 16 — Install the AWS EBS CSI Driver

## 16.1 What is EBS?

Amazon Elastic Block Store (EBS) provides block storage volumes for EC2 instances.

Kubernetes uses PersistentVolumes and PersistentVolumeClaims to manage persistent storage.

For example, your MongoDB database needs storage that remains available after its Pod is restarted.

Without persistent storage, data written only inside a container's writable layer can be lost when the container is replaced.

## 16.2 What is the EBS CSI Driver?

CSI means Container Storage Interface.

The AWS EBS CSI Driver allows Kubernetes to create, attach, mount and manage EBS volumes.

The relationship is:

```text
MongoDB Pod
    |
    v
PersistentVolumeClaim
    |
    v
PersistentVolume
    |
    v
EBS CSI Driver
    |
    v
AWS EBS Volume
```

## 16.3 Important installation difference

For EKS, AWS provides an EBS CSI add-on installation path.

For self-managed kubeadm, you must configure the driver and its AWS IAM permissions yourself.

Do not simply install the EKS add-on on a self-managed cluster and assume that it will work.

## 16.4 EKS installation

For EKS, follow the AWS EBS CSI Driver add-on instructions.

The add-on requires suitable IAM permissions, normally configured using EKS Pod Identity or IAM Roles for Service Accounts.

Official documentation:

https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html

## 16.5 Self-managed Kubernetes installation

For kubeadm, follow the upstream driver's installation instructions:

https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/install.md

You must:
1. Create the required IAM policy.
2. Give the EBS CSI controller access to the required AWS permissions.
3. Configure a suitable AWS identity for the controller.
4. Install the driver.
5. Configure a StorageClass.
6. Test volume provisioning.

Do not give every Pod unrestricted EC2 or EBS permissions.

## 16.6 Example StorageClass

A simplified StorageClass example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-storage
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
  fsType: ext4
```

Apply it:

```bash
kubectl apply -f storage-class.yaml
```

Check:

```bash
kubectl get storageclass
```

A MongoDB StatefulSet can then use a PersistentVolumeClaim that requests storage through this StorageClass.

---

# PART 17 — Install Headlamp: Kubernetes Dashboard

## 17.1 What is Headlamp?

Headlamp is a graphical interface for managing Kubernetes.

Instead of typing every command, you can use a browser or desktop application to inspect:

- Nodes.
- Pods.
- Deployments.
- Services.
- Namespaces.
- ConfigMaps.
- Secrets.
- PersistentVolumes.
- Events.

For example, you can open a graphical interface and inspect whether your Django Pod is running.

## 17.2 Headlamp versus kubectl

| kubectl | Headlamp |
|---|---|
| Command-line interface | Graphical interface |
| Uses commands | Uses a graphical interface |
| Useful for automation | Useful for visual inspection |
| Excellent for scripting | Useful for browsing resources |

Both communicate with the Kubernetes API.

## 17.3 Install Headlamp on your computer

You can install the desktop application from:

https://headlamp.dev/docs/latest/installation/

Use the appropriate Windows or Linux download.

Your desktop Headlamp application needs a valid Kubernetes connection and credentials.

## 17.4 Install Headlamp inside Kubernetes

You can also deploy Headlamp inside the cluster using Helm.

```bash
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
helm repo update
```

Create a namespace:

```bash
kubectl create namespace headlamp
```

Install:

```bash
helm upgrade --install headlamp headlamp/headlamp \
  --namespace headlamp \
  --wait
```

Check:

```bash
kubectl get pods -n headlamp
kubectl get services -n headlamp
```

## 17.5 Access Headlamp

For a temporary local connection:

```bash
kubectl port-forward -n headlamp svc/headlamp 4466:80
```

Then open:

```text
http://localhost:4466
```

Confirm the actual Service name and port using:

```bash
kubectl get services -n headlamp
```

### Security warning

Do not expose Headlamp publicly without proper authentication, authorization and HTTPS.

Headlamp uses Kubernetes RBAC to determine what a user can access. Avoid giving every dashboard user cluster-admin privileges.

Official documentation:

https://headlamp.dev/docs/latest/installation/

---

# PART 18 — Install Metrics Server

## 18.1 What is Metrics Server?

Metrics Server collects resource usage metrics from Kubernetes nodes and Pods.

It provides basic CPU and memory usage information through the Kubernetes Metrics API.

For example:

```bash
kubectl top nodes
```

This shows node resource usage.

```bash
kubectl top pods
```

This shows Pod resource usage.

## 18.2 Install Metrics Server

Use the official installation manifest:

```bash
kubectl apply -f \
  https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Check:

```bash
kubectl get pods -n kube-system
```

Test:

```bash
kubectl top nodes
kubectl top pods -A
```

If metrics do not appear, inspect the Metrics Server logs and kubelet connectivity and certificate configuration.

Do not immediately disable TLS verification as a permanent solution.

## 18.3 Why do you need it?

Metrics Server supports resource metrics and is commonly used by the Horizontal Pod Autoscaler.

For example, you may want Kubernetes to increase the number of Django Pods when CPU usage becomes high.

Metrics Server is not a complete monitoring system. For historical metrics, dashboards and alerts, use tools such as Prometheus and Grafana.

Official documentation:

https://kubernetes-sigs.github.io/metrics-server/

---

# PART 19 — Install Prometheus and Grafana

These packages are optional at the beginning, but useful when learning production monitoring.

## 19.1 Prometheus

Prometheus collects and stores metrics.

For example, it can collect information about:
- CPU usage.
- Memory usage.
- Application request counts.
- Application response times.
- Kubernetes node health.
- Pod health.

## 19.2 Grafana

Grafana displays monitoring information through dashboards.

The relationship:

```text
Kubernetes
    |
    v
Prometheus
    |
    v
Metrics Database
    |
    v
Grafana
    |
    v
Monitoring Dashboards
```

Prometheus collects metrics; Grafana visualizes them.

## 19.3 Install the Prometheus community Helm repository

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
```

## 19.4 Install kube-prometheus-stack

```bash
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --wait
```

This chart installs a collection of monitoring components, including Prometheus and Grafana.

Check:

```bash
kubectl get pods -n monitoring
```

## 19.5 Access Grafana temporarily

First inspect the Services:

```bash
kubectl get services -n monitoring
```

Find the Grafana Service, then use port forwarding.

For example, if its Service is named `monitoring-grafana`:

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

Open:

```text
http://localhost:3000
```

The default chart may generate an administrator password in a Kubernetes Secret. Retrieve it using the chart's documented Secret name and key.

Do not expose Grafana publicly without authentication and HTTPS.

## 19.6 Why not install it immediately?

Prometheus and Grafana consume memory and storage.

Start with:
1. A working Kubernetes cluster.
2. Your applications deployed.
3. Metrics Server.
4. Monitoring after the basic deployment is stable.

Official chart documentation:

https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack

---

# PART 20 — Optional: Install eksctl for Amazon EKS

This section is only for the EKS deployment method.

## 20.1 What is eksctl?

eksctl is a command-line tool for creating and managing Amazon EKS clusters.

It can create:
- EKS clusters.
- Managed node groups.
- Networking resources.
- Related AWS resources.

It is different from kubeadm.

| kubeadm | eksctl |
|---|---|
| Initializes self-managed Kubernetes | Creates and manages EKS clusters |
| You manage the control plane | AWS manages the EKS control plane |
| Used for kubeadm clusters | Used for EKS clusters |

## 20.2 Install eksctl on Windows

Use the official installation instructions:

https://docs.aws.amazon.com/eks/latest/eksctl/installation.html

Download the Windows AMD64 release, extract the archive and put `eksctl.exe` in a directory included in your PATH.

Verify:

```powershell
eksctl version
```

## 20.3 Install eksctl on Linux

Use the official release instructions:

https://docs.aws.amazon.com/eks/latest/eksctl/installation.html

After installing, verify:

```bash
eksctl version
```

## 20.4 Create an EKS cluster

After configuring AWS CLI and the required IAM permissions, a basic example is:

```bash
eksctl create cluster \
  --name my-cluster \
  --region YOUR_REGION \
  --nodes 2
```

This creates an EKS cluster and worker nodes using the selected defaults.

It can take several minutes and creates billable AWS resources.

Configure kubectl:

```bash
aws eks update-kubeconfig \
  --region YOUR_REGION \
  --name my-cluster
```

Check:

```bash
kubectl get nodes
```

**Important:** EKS has additional AWS costs, including its cluster management charge and the resources used by its worker nodes and supporting services.

Official guide:

https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html

---

# PART 21 — Optional: AWS Load Balancer Controller

## 21.1 What does it do?

The AWS Load Balancer Controller provisions AWS load balancers in response to Kubernetes resources.

It can create:
- Application Load Balancers (ALB).
- Network Load Balancers (NLB).

For example, you can create an Ingress resource and configure the controller to provision an ALB.

This is different from Traefik.

| Traefik | AWS Load Balancer Controller |
|---|---|
| Kubernetes Ingress Controller and reverse proxy | Provisions AWS load-balancer resources |
| Can route requests to Services | Connects Kubernetes resources to AWS load balancers |
| Runs as software in your cluster | Manages AWS load-balancer resources |

You may use one or both, but you must deliberately design the traffic flow.

## 21.2 EKS installation

The controller requires appropriate AWS IAM permissions.

A typical installation involves:

1. Create or configure the controller's IAM policy.
2. Create an IAM identity for the controller using EKS Pod Identity or IRSA.
3. Install the controller's Helm chart.
4. Configure the cluster name, region and VPC.
5. Create an Ingress or Service that requests an AWS load balancer.

Follow the current official installation instructions:

https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/

**Important:** The EKS installation process is not identical to installation on a self-managed kubeadm cluster. Non-EKS clusters require additional networking, IAM and metadata configuration.

---

# PART 22 — Windows Tools You Should Install

You do not have to install every package on Windows. Your Windows computer can act as the administration and development machine.

## 22.1 kubectl

Install kubectl on Windows using the official Kubernetes installation instructions:

https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/

Check:

```powershell
kubectl version --client
```

Usage:

```powershell
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
```

You need a valid kubeconfig file to communicate with the remote cluster.

## 22.2 Helm

Install Helm using the official installation guide:

https://helm.sh/docs/intro/install/

Check:

```powershell
helm version
```

Usage:

```powershell
helm list -A
helm repo list
helm repo update
```

## 22.3 AWS CLI

Install AWS CLI version 2 using:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Check:

```powershell
aws --version
```

Usage:

```powershell
aws sts get-caller-identity
aws ec2 describe-instances
```

## 22.4 Git

Install:

```powershell
winget install --id Git.Git -e --source winget
```

Check:

```powershell
git --version
```

## 22.5 Docker Desktop and Buildx

Install Docker Desktop if you want to build and test container images locally.

Check:

```powershell
docker --version
docker buildx version
```

Docker Desktop is optional for managing a remote Kubernetes cluster. You can use other image-building tools or CI/CD systems.

---

# PART 23 — Configure Your EC2 Security Group

The security group acts as a virtual firewall for your EC2 instance.

For a basic single-node learning setup, consider:

| Port | Protocol | Purpose | Suggested access |
|---|---|---|---|
| 22 | TCP | SSH | Your trusted IP only |
| 80 | TCP | HTTP | Public if hosting a website |
| 443 | TCP | HTTPS | Public if hosting a website |
| 6443 | TCP | Kubernetes API | Your trusted administration IP only |

For a multi-node kubeadm cluster, additional internal ports are required for the control plane, kubelet, CNI and other cluster communication.

Restrict these to the private network and the required node security group rules.

Do not publicly expose:
- MongoDB port 27017.
- Kubernetes kubelet port 10250.
- Kubernetes dashboard interfaces.
- Internal databases.
- Unrestricted NodePort ranges.

Do not expose port 6443 to the entire internet merely to make kubectl work. Use a VPN, restricted source IP, private networking or another secure administration path.

---

# PART 24 — DNS and Your Domain

You mentioned using your domain `nzeggecharles.org`.

A possible DNS structure is:

```text
nzeggecharles.org
    |
    v
React frontend

api.nzeggecharles.org
    |
    v
Django backend
```

You can use Amazon Route 53 to manage DNS records.

The DNS records should point to your chosen public entry point:
- An Elastic IP, if you deliberately expose an EC2-based entry point.
- A load balancer DNS name, if using an AWS load balancer.

DNS does not route traffic inside Kubernetes. Traefik or another configured routing component performs that job.

You also need TLS certificates for HTTPS.

---

# PART 25 — How the Packages Work Together

Here is the overall deployment architecture.

```text
                 YOUR COMPUTER
          Windows / PowerShell / Git Bash
                       |
        ---------------------------------
        |              |                |
      Git            kubectl          Helm
        |              |                |
        |              |                |
        v              v                v
   Source code    Kubernetes API   Install charts
                       |
                       v
                  AWS EC2 SERVER
                       |
              Kubernetes Cluster
                       |
        ----------------------------------
        |                 |              |
     containerd         kubelet        CNI
        |                 |              |
        ----------------------------------
                       |
                    Pods
                       |
       -----------------------------------
       |                |                |
   React Pod         Django Pod       MongoDB Pod
       |                |                |
       -----------------------------------
                       |
                 Kubernetes Services
                       |
                    Traefik
                       |
                 Public traffic
                       |
                  Internet users
```

Supporting services:

- ECR stores the container images.
- EBS CSI provides persistent storage.
- cert-manager manages TLS certificates.
- Metrics Server provides basic resource metrics.
- Prometheus collects monitoring metrics.
- Grafana displays dashboards.
- Headlamp provides graphical cluster management.

---

# PART 26 — Installation Order: What Should You Install First?

Do not install everything at once. Follow this order.

## Stage 1: Prepare the EC2 server

- [ ] Create Ubuntu EC2 instance.
- [ ] Configure SSH.
- [ ] Configure security group.
- [ ] Update Ubuntu.
- [ ] Install basic packages.

## Stage 2: Install Kubernetes

- [ ] Install containerd.
- [ ] Configure containerd.
- [ ] Disable swap.
- [ ] Configure kernel modules.
- [ ] Install kubeadm.
- [ ] Install kubelet.
- [ ] Install kubectl.
- [ ] Initialize the cluster.
- [ ] Install one CNI plugin.
- [ ] Confirm node is Ready.

## Stage 3: Install cluster management tools

- [ ] Install Helm.
- [ ] Install Traefik.
- [ ] Verify the Ingress Controller.
- [ ] Install Headlamp if required.

## Stage 4: Prepare AWS integration

- [ ] Install AWS CLI where needed.
- [ ] Configure IAM permissions.
- [ ] Create ECR repositories.
- [ ] Configure image pulling.
- [ ] Configure EBS CSI if persistent EBS storage is required.
- [ ] Configure the public traffic entry point.

## Stage 5: Deploy the application

- [ ] Build React image.
- [ ] Build Django image.
- [ ] Push images to ECR.
- [ ] Create Kubernetes namespaces.
- [ ] Create ConfigMaps.
- [ ] Create Secrets.
- [ ] Deploy React.
- [ ] Deploy Django.
- [ ] Deploy or connect MongoDB.
- [ ] Create Services.
- [ ] Create Ingress rules.
- [ ] Test application connectivity.

## Stage 6: Production-related improvements

- [ ] Configure DNS.
- [ ] Configure cert-manager.
- [ ] Enable HTTPS.
- [ ] Configure persistent backups.
- [ ] Install Metrics Server.
- [ ] Install Prometheus and Grafana if needed.
- [ ] Configure logging.
- [ ] Configure monitoring and alerts.
- [ ] Review IAM and network security.

---

# PART 27 — Packages You Should NOT Install Without a Reason

| Package or component | Why you should not install it automatically |
|---|---|
| Docker Desktop on EC2 | Kubernetes can use containerd directly |
| Multiple primary CNI plugins | They can conflict with one another |
| Multiple Ingress Controllers | They can create confusing or conflicting routing |
| Kubernetes Dashboard legacy project | Prefer a maintained dashboard such as Headlamp |
| Prometheus and Grafana immediately | They consume resources and are not needed to run your first application |
| MongoDB publicly exposed | Database access should be restricted |
| Public Kubernetes API | Creates unnecessary security risk |

---

# PART 28 — Useful Troubleshooting Commands

Check nodes:

```bash
kubectl get nodes -o wide
```

Check all Pods:

```bash
kubectl get pods -A
```

Check Services:

```bash
kubectl get services -A
```

Check Ingress:

```bash
kubectl get ingress -A
```

Describe a Pod:

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Read Pod logs:

```bash
kubectl logs POD_NAME -n NAMESPACE
```

Follow logs:

```bash
kubectl logs -f POD_NAME -n NAMESPACE
```

Check Kubernetes events:

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Check containerd:

```bash
sudo systemctl status containerd
```

Check kubelet:

```bash
sudo systemctl status kubelet
```

Read kubelet logs:

```bash
sudo journalctl -u kubelet -f
```

Check Helm releases:

```bash
helm list -A
```

Check EC2 networking:

```bash
ip addr
ip route
```

---

# PART 29 — Official Documentation and Downloads

Use official sources when downloading installation packages.

| Tool | Official documentation |
|---|---|
| Kubernetes | https://kubernetes.io/docs/ |
| kubeadm | https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ |
| containerd | https://containerd.io/docs/ |
| Helm | https://helm.sh/docs/ |
| Traefik | https://doc.traefik.io/traefik/ |
| cert-manager | https://cert-manager.io/docs/ |
| AWS CLI | https://docs.aws.amazon.com/cli/ |
| Amazon EKS | https://docs.aws.amazon.com/eks/ |
| eksctl | https://eksctl.io/ |
| Amazon ECR | https://docs.aws.amazon.com/ecr/ |
| AWS EBS CSI Driver | https://github.com/kubernetes-sigs/aws-ebs-csi-driver |
| Headlamp | https://headlamp.dev/ |
| Metrics Server | https://github.com/kubernetes-sigs/metrics-server |
| Prometheus | https://prometheus.io/docs/ |
| Grafana | https://grafana.com/docs/ |
| Git | https://git-scm.com/doc |
| Docker Buildx | https://docs.docker.com/build/buildx/ |

---

# Final Recommendation

For your first self-managed Kubernetes deployment, concentrate on these packages:

1. Ubuntu.
2. containerd.
3. kubeadm.
4. kubelet.
5. kubectl.
6. One CNI plugin.
7. Helm.
8. Traefik.
9. AWS CLI.
10. Git.
11. Docker Buildx on your development computer.
12. ECR.
13. EBS CSI Driver if you need persistent EBS storage.

After you successfully deploy React and Django, add cert-manager, Headlamp, Metrics Server, Prometheus and Grafana.

**The most important thing is to understand the responsibility of each package.** Installing a package does not automatically configure the entire deployment. For example, installing Traefik does not automatically configure DNS, installing cert-manager does not automatically issue a certificate, and installing the EBS CSI Driver does not automatically configure all required AWS IAM permissions.