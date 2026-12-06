# Kubernetes Ingress Controllers, Dashboards and Supporting Tools
## Complete Installation and Configuration Guide for Windows and Linux

---

# TABLE OF CONTENTS

1. Introduction
2. Understanding Kubernetes Networking
3. What Is an Ingress Controller?
4. Ingress vs Ingress Controller vs Gateway API
5. Different Ingress Controllers
6. Supporting Tools Required
7. Installing kubectl on Windows and Linux
8. Installing Helm on Windows and Linux
9. Installing Traefik Ingress Controller
10. Installing Other Ingress Controllers
11. Installing a Kubernetes Dashboard
12. Headlamp Installation on Windows and Linux
13. Installing Headlamp Inside Kubernetes
14. Kubernetes Dashboard (Legacy)
15. Traefik Dashboard
16. Other Kubernetes Management Tools
17. Supporting Kubernetes Tools
18. Configuring Local Domains
19. Testing an Ingress Controller
20. Managing and Updating Installations
21. Removing Installed Tools
22. Recommended Architecture
23. Troubleshooting
24. Official Download Websites and Documentation

---

# SECTION 1: INTRODUCTION

When working with Kubernetes, you will encounter several tools that perform different responsibilities.

For example:

- Kubernetes manages containerized applications.
- kubectl communicates with the Kubernetes API.
- Helm installs and manages Kubernetes applications.
- An Ingress Controller routes incoming HTTP and HTTPS requests.
- A Kubernetes Dashboard provides a graphical interface for managing Kubernetes resources.
- cert-manager automates TLS certificate management.
- MetalLB provides LoadBalancer functionality in clusters that do not have a cloud load balancer.
- Prometheus and Grafana help monitor applications and cluster resources.

These tools do not all perform the same task.

## 1.1 Example architecture

Imagine you have three applications:

- React frontend
- Django backend
- MongoDB database

You want to access your applications through these domains:

```text
shop.local
api.shop.local
admin.shop.local
```

You can configure Kubernetes as follows:

```text
                    INTERNET / LOCAL COMPUTER
                              |
                              |
                        DNS / HOSTS FILE
                              |
                              |
                     INGRESS CONTROLLER
                         (Traefik)
                              |
                 -------------------------
                 |           |           |
                 |           |           |
             React        Django      Admin
             Service      Service     Service
                 |           |           |
              React        Django      Admin
               Pods         Pods        Pods
                             |
                             |
                       MongoDB Service
                             |
                         MongoDB Pod
```

The Ingress Controller receives HTTP requests and determines which Kubernetes Service should receive each request.

MongoDB is normally accessed internally by the backend, not exposed publicly.

---

# SECTION 2: UNDERSTANDING KUBERNETES NETWORKING

Before installing an Ingress Controller, understand these resources.

## 2.1 Pod

A Pod is the smallest deployable unit in Kubernetes.

It contains one or more containers.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

## 2.2 Service

A Service provides a stable network address for accessing Pods.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

The Service forwards requests to matching Pods.

Common Service types:

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Exposes a Service through a port on cluster nodes |
| LoadBalancer | Requests an external load balancer |
| ExternalName | Maps a Service name to an external DNS name |

## 2.3 Ingress

Ingress is a Kubernetes API resource that defines HTTP and HTTPS routing rules.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: shop.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

This rule means:

When somebody visits `shop.local`, route the request to `frontend-service` on port 80.

Important: Creating an Ingress resource does not automatically provide the software that handles incoming traffic.

You need an Ingress Controller.

---

# SECTION 3: WHAT IS AN INGRESS CONTROLLER?

An Ingress Controller is software running inside or alongside your Kubernetes cluster that watches Ingress resources and implements their routing rules.

Examples:

- Traefik
- Kong Gateway
- HAProxy Kubernetes Ingress Controller
- Envoy Gateway

Its responsibilities can include:

1. Receiving incoming HTTP requests.
2. Reading the hostname requested by the client.
3. Checking the configured routing rules.
4. Forwarding traffic to the correct Kubernetes Service.
5. Supporting HTTPS/TLS termination.
6. Applying authentication and routing policies where configured.
7. Providing logs and metrics.

### Example

Suppose you configure:

```text
shop.local       -> frontend-service
api.shop.local   -> backend-service
admin.shop.local -> admin-service
```

All three domains can use the same Ingress Controller.

The controller examines the hostname and selects the appropriate backend.

---

# SECTION 4: INGRESS VS INGRESS CONTROLLER VS GATEWAY API

These concepts are related, but they are not identical.

| Technology | Meaning |
|---|---|
| Ingress | Kubernetes resource containing HTTP routing rules |
| Ingress Controller | Software implementing those rules |
| Gateway API | Newer Kubernetes API for expressing network traffic routing |
| Gateway Controller | Software implementing Gateway API resources |

## 4.1 Ingress API

Ingress uses resources such as:

- Ingress
- IngressClass

It is suitable for traditional HTTP and HTTPS routing.

However, the Ingress API is frozen. Kubernetes is encouraging users to consider Gateway API for more advanced and extensible networking.

## 4.2 Gateway API

Gateway API introduces resources such as:

- GatewayClass
- Gateway
- HTTPRoute
- GRPCRoute
- TCPRoute
- TLSRoute

For example:

```text
GatewayClass
     |
     |
   Gateway
     |
     |
  HTTPRoute
     |
     |
 Kubernetes Service
```

You do not have to learn Gateway API before learning Ingress.

My recommendation:

1. Learn Services.
2. Learn Ingress.
3. Install an Ingress Controller.
4. Practise hostname-based routing.
5. Learn Gateway API afterward.

---

# SECTION 5: DIFFERENT INGRESS CONTROLLERS

There are several available implementations.

## 5.1 Traefik

Website:

https://traefik.io/traefik/

Documentation:

https://doc.traefik.io/traefik/

GitHub:

https://github.com/traefik/traefik

Purpose:

Traefik is a reverse proxy and cloud-native traffic router.

It can work with:

- Kubernetes Ingress
- Kubernetes Gateway API
- Docker
- HTTP and HTTPS
- TLS certificates
- Middleware
- Authentication
- Load balancing

Why use it?

- Good Kubernetes integration.
- Supports automatic service discovery.
- Supports routing through hostnames and paths.
- Provides a graphical dashboard.
- Supports middleware for authentication, redirects and other request processing.

Installation method:

Helm is the recommended method in this guide.

## 5.2 Kong Gateway

Website:

https://konghq.com/products/kong-gateway

Documentation:

https://developer.konghq.com/

GitHub:

https://github.com/Kong/kubernetes-ingress-controller

Purpose:

Kong is an API gateway and Kubernetes traffic management solution.

It provides:

- API routing
- Authentication
- Rate limiting
- API security
- Request transformation
- API management

Why use it?

Kong is particularly useful when your architecture contains many APIs and you need API gateway features.

For example:

```text
                   Kong Gateway
                        |
             ----------------------
             |          |         |
           Users      Orders    Payments
            API        API        API
```

Installation:

Kong provides Helm-based Kubernetes installation.

Documentation:

https://developer.konghq.com/kubernetes-ingress-controller/

## 5.3 HAProxy Kubernetes Ingress Controller

Website:

https://www.haproxy.com/

Documentation:

https://www.haproxy.com/documentation/kubernetes-ingress/

Purpose:

HAProxy is a high-performance load balancer and reverse proxy.

It supports:

- HTTP routing
- TCP routing
- TLS termination
- Load balancing
- Health checking

Why use it?

It is useful when you want to learn load balancing and reverse proxy technologies.

## 5.4 Envoy Gateway

Website:

https://gateway.envoyproxy.io/

GitHub:

https://github.com/envoyproxy/gateway

Purpose:

Envoy Gateway provides Kubernetes Gateway API functionality using Envoy Proxy.

It is useful for learning:

- Gateway API
- Advanced HTTP routing
- TLS
- Traffic policies
- Modern cloud-native networking

## 5.5 NGINX Ingress Controller

Website:

https://kubernetes.github.io/ingress-nginx/

Important:

The community Ingress-NGINX project was retired in March 2026. Its repository and documentation may still be available, but it is no longer maintained.

Do not select it for a new production deployment.

Also, NGINX as a web server and reverse proxy is not the same thing as the retired community Ingress-NGINX Kubernetes project.

---

# SECTION 6: SUPPORTING TOOLS REQUIRED

Before installing an Ingress Controller, you should understand these tools.

## 6.1 kubectl

Purpose:

kubectl is the command-line client used to communicate with the Kubernetes API server.

It allows you to:

- Create resources.
- Delete resources.
- Inspect Pods.
- View Deployments.
- Manage Services.
- Apply YAML files.
- Read application logs.
- Inspect cluster resources.

Example:

```powershell
kubectl get pods -A
kubectl get services -A
kubectl get deployments -A
kubectl get nodes
```

Official installation documentation:

https://kubernetes.io/docs/tasks/tools/

## 6.2 Helm

Purpose:

Helm is a package manager for Kubernetes.

Think of it like:

- pip for Python
- npm for Node.js
- apt for Debian/Ubuntu

Helm uses packages called Charts.

A Chart contains templates and configuration for installing Kubernetes resources.

For example, rather than manually creating all Traefik Deployments, Services, ConfigMaps and other resources, Helm can install them together.

Common Helm commands:

```powershell
helm repo add
helm repo update
helm search repo
helm install
helm upgrade
helm uninstall
helm list
helm get values
helm show values
```

Official website:

https://helm.sh/

Documentation:

https://helm.sh/docs/

## 6.3 Why do we need both kubectl and Helm?

They have different responsibilities.

| kubectl | Helm |
|---|---|
| Manages Kubernetes resources directly | Installs packaged Kubernetes applications |
| Applies YAML manifests | Installs Charts |
| Inspects Pods and Services | Manages releases |
| Deletes resources | Uninstalls releases |
| Communicates with the API server | Uses Kubernetes APIs to deploy chart resources |

You can install Traefik using Helm and then inspect it using kubectl.

---

# SECTION 7: INSTALLING KUBECTL

## 7.1 Windows installation

### Option A: Winget

Open PowerShell as Administrator:

```powershell
winget install -e --id Kubernetes.kubectl
```

Close and reopen PowerShell.

Verify:

```powershell
kubectl version --client
```

### Option B: Chocolatey

If you already use Chocolatey:

```powershell
choco install kubernetes-cli
```

Verify:

```powershell
kubectl version --client
```

### Option C: Download from the official website

Official documentation:

https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/

You can download the executable and place it in a directory included in your Windows PATH.

## 7.2 Linux installation

The following example is for Ubuntu and Debian-based Linux distributions.

Download the latest stable kubectl version:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Download its checksum:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
```

Verify the checksum:

```bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Install:

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
```

Note:

The example uses the AMD64 architecture. For ARM64 systems, select the appropriate architecture from the official Kubernetes documentation.

---

# SECTION 8: INSTALLING HELM

## 8.1 Windows installation

### Option A: Winget

```powershell
winget install -e --id Helm.Helm
```

Verify:

```powershell
helm version
```

### Option B: Chocolatey

```powershell
choco install kubernetes-helm
```

Verify:

```powershell
helm version
```

### Option C: Website download

Official website:

https://helm.sh/

GitHub releases:

https://github.com/helm/helm/releases

Download the Windows AMD64 archive if your computer uses an x64 processor.

Extract it and add the directory containing `helm.exe` to your PATH.

## 8.2 Linux installation

### Option A: Official installation script

Download and inspect the official Helm installation script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
```

Inspect the script before running it:

```bash
less get_helm.sh
```

Install:

```bash
chmod 700 get_helm.sh
./get_helm.sh
```

Verify:

```bash
helm version
```

### Option B: Snap

On a Linux distribution with Snap:

```bash
sudo snap install helm --classic
```

Verify:

```bash
helm version
```

Official installation documentation:

https://helm.sh/docs/intro/install/

---

# SECTION 9: INSTALLING TRAEFIK INGRESS CONTROLLER

This is the recommended first installation for your local Kubernetes learning environment.

Traefik will run inside your Kubernetes cluster.

It is not simply a Windows or Linux application installed alongside kubectl.

## 9.1 Requirements

You need:

- A running Kubernetes cluster.
- kubectl.
- Helm.
- Access to the Kubernetes API.
- Internet access to download the Helm Chart and container image.

Check your cluster:

```powershell
kubectl cluster-info
kubectl get nodes
kubectl config current-context
```

These commands are the same on Windows PowerShell and Linux terminals.

## 9.2 Install Traefik on Windows

Open PowerShell.

Add the official Traefik Helm repository:

```powershell
helm repo add traefik https://traefik.github.io/charts
```

Update repositories:

```powershell
helm repo update
```

Create a dedicated namespace:

```powershell
kubectl create namespace traefik
```

Install Traefik:

```powershell
helm upgrade --install traefik traefik/traefik `
  --namespace traefik `
  --set providers.kubernetesIngress.enabled=true `
  --wait
```

PowerShell uses the backtick character for multiline commands.

You can also execute it as one line:

```powershell
helm upgrade --install traefik traefik/traefik --namespace traefik --set providers.kubernetesIngress.enabled=true --wait
```

## 9.3 Install Traefik on Linux

The commands are almost identical.

Add the repository:

```bash
helm repo add traefik https://traefik.github.io/charts
```

Update:

```bash
helm repo update
```

Create namespace:

```bash
kubectl create namespace traefik
```

Install:

```bash
helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --set providers.kubernetesIngress.enabled=true \
  --wait
```

Linux uses the backslash for multiline commands.

## 9.4 Understand the installation command

```bash
helm upgrade --install traefik traefik/traefik
```

Meaning:

| Component | Meaning |
|---|---|
| helm | Execute Helm |
| upgrade | Upgrade an existing installation |
| --install | Install if it does not already exist |
| traefik | Name of the Helm release |
| traefik/traefik | Chart repository alias and Chart name |
| --namespace traefik | Installation namespace |
| --wait | Wait for resources to become ready |

## 9.5 Verify Traefik

```bash
kubectl get pods -n traefik
```

```bash
kubectl get services -n traefik
```

```bash
kubectl get deployments -n traefik
```

```bash
kubectl get ingressclass
```

You should see a Traefik Pod running and an IngressClass named `traefik`.

## 9.6 Access Traefik through port forwarding

First inspect the Service name:

```bash
kubectl get services -n traefik
```

The default Helm release normally creates a Service named `traefik`.

Forward local port 8080 to Traefik's HTTP port 80:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

Open:

```text
http://localhost:8080
```

This only proves that you can reach the HTTP entry point. You still need an application and an Ingress rule to get a meaningful application response.

Keep the terminal running while testing.

---

# SECTION 10: INSTALLING OTHER INGRESS CONTROLLERS

You should not install all these controllers simultaneously just to experiment.

Choose one controller for a cluster unless you deliberately want to compare multiple controllers and understand their separate IngressClasses, Services and ports.

## 10.1 Kong Gateway

Kong provides API gateway capabilities in addition to traffic routing.

Official documentation:

https://developer.konghq.com/kubernetes-ingress-controller/

Kong installation is available through Helm.

Follow its current official Kubernetes installation guide because its installation involves Kong-specific configuration, Gateway resources and database/deployment choices.

Useful when learning:

- API gateway architecture.
- API authentication.
- Rate limiting.
- API traffic management.
- API security.

## 10.2 HAProxy

Official documentation:

https://www.haproxy.com/documentation/kubernetes-ingress/

HAProxy is another reverse proxy and load balancing solution.

Use it when learning:

- Load balancing.
- Backend health checks.
- HTTP and TCP traffic routing.
- TLS termination.

Follow the official Kubernetes installation guide for the currently supported chart and configuration.

## 10.3 Envoy Gateway

Official documentation:

https://gateway.envoyproxy.io/

Envoy Gateway is especially relevant when learning Gateway API.

It uses Envoy Proxy to implement Gateway API functionality.

Its installation includes:

1. Installing Gateway API CRDs when required.
2. Installing Envoy Gateway.
3. Creating a GatewayClass.
4. Creating a Gateway.
5. Creating HTTPRoute resources.

Follow the current official installation instructions:

https://gateway.envoyproxy.io/docs/install/

## 10.4 Important recommendation

For your current learning stage:

| Controller | Recommendation |
|---|---|
| Traefik | Start here |
| Kong | Learn when studying API gateways |
| HAProxy | Learn when studying load balancing |
| Envoy Gateway | Learn when studying Gateway API |
| Community Ingress-NGINX | Avoid for new installations because it is retired |

---

# SECTION 11: INSTALLING A KUBERNETES DASHBOARD

A Kubernetes Dashboard is a graphical user interface for viewing and managing Kubernetes resources.

You can use a dashboard to:

- View Nodes.
- View Namespaces.
- View Pods.
- View Deployments.
- View Services.
- Inspect Events.
- Read application logs.
- View ConfigMaps and Secrets.
- Scale Deployments.
- Manage resources according to your permissions.

There are different ways to use a Kubernetes graphical interface.

The two main options are:

1. Desktop Kubernetes management application.
2. Dashboard deployed inside the Kubernetes cluster.

## 11.1 Recommended tool: Headlamp

Website:

https://headlamp.dev/

Documentation:

https://headlamp.dev/docs/latest/

GitHub:

https://github.com/kubernetes-sigs/headlamp

Headlamp is a Kubernetes graphical management application.

It can run as a desktop application or as an application deployed inside Kubernetes.

For your Windows and Docker Desktop setup, I recommend starting with the desktop version.

Why?

- It reads your existing kubeconfig.
- It uses your Kubernetes identity and permissions.
- It does not need to run a Pod inside your cluster.
- It does not consume your cluster's CPU and memory.
- You can manage different Kubernetes clusters from the same application.

---

# SECTION 12: INSTALLING HEADLAMP ON WINDOWS

## 12.1 Method 1: Winget

Open PowerShell:

```powershell
winget install headlamp
```

After installation, open the Start Menu.

Search for:

```text
Headlamp
```

Open it.

Headlamp should discover your Kubernetes configuration.

## 12.2 Method 2: Chocolatey

If you use Chocolatey:

```powershell
choco install headlamp
```

## 12.3 Method 3: Download from the website

Visit:

https://headlamp.dev/

You can also visit the official releases page:

https://github.com/kubernetes-sigs/headlamp/releases

Download the Windows installer available for your architecture.

Install it like an ordinary Windows application.

## 12.4 Verify Kubernetes connectivity

Before opening Headlamp, check:

```powershell
kubectl config current-context
```

```powershell
kubectl get nodes
```

```powershell
kubectl get pods -A
```

Headlamp should use the same Kubernetes configuration as kubectl.

The normal kubeconfig location on Windows is:

```text
C:\Users\YOUR_USERNAME\.kube\config
```

Do not share your entire kubeconfig publicly. It can contain credentials and certificates.

---

# SECTION 13: INSTALLING HEADLAMP ON LINUX

## 13.1 Method 1: Flatpak

If Flatpak is installed:

```bash
flatpak install flathub io.kinvolk.Headlamp
```

Launch:

```bash
flatpak run io.kinvolk.Headlamp
```

Update:

```bash
flatpak update io.kinvolk.Headlamp
```

## 13.2 Method 2: Download from the website

Visit:

https://headlamp.dev/

Or:

https://github.com/kubernetes-sigs/headlamp/releases

Depending on the available release, download the Linux package, AppImage or archive.

For an AppImage, make it executable:

```bash
chmod +x Headlamp*.AppImage
```

Run:

```bash
./Headlamp*.AppImage
```

The exact filename depends on the downloaded release.

## 13.3 Linux kubeconfig location

Normally:

```text
/home/YOUR_USERNAME/.kube/config
```

Check:

```bash
kubectl config current-context
kubectl get nodes
```

Headlamp should be able to discover the same cluster configuration.

---

# SECTION 14: INSTALLING HEADLAMP INSIDE KUBERNETES

Sometimes you want the dashboard to run as a Kubernetes application rather than as a desktop application.

For example:

```text
Browser
   |
   |
Headlamp URL
   |
   |
Ingress Controller
   |
   |
Headlamp Service
   |
   |
Headlamp Pod
   |
   |
Kubernetes API
```

This is useful when multiple authorized administrators need to access a shared dashboard.

## 14.1 Windows installation using Helm

Add the official repository:

```powershell
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
```

Update:

```powershell
helm repo update
```

Create namespace:

```powershell
kubectl create namespace headlamp
```

Install:

```powershell
helm upgrade --install headlamp headlamp/headlamp `
  --namespace headlamp `
  --wait
```

## 14.2 Linux installation using Helm

```bash
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
```

```bash
helm repo update
```

```bash
kubectl create namespace headlamp
```

```bash
helm upgrade --install headlamp headlamp/headlamp \
  --namespace headlamp \
  --wait
```

## 14.3 Verify

```bash
kubectl get pods -n headlamp
```

```bash
kubectl get services -n headlamp
```

## 14.4 Access Headlamp

Forward a local port:

```bash
kubectl port-forward -n headlamp svc/headlamp 8080:80
```

Open:

```text
http://localhost:8080
```

Important security considerations:

- Do not expose an administrative dashboard publicly without authentication and HTTPS.
- Configure appropriate Kubernetes RBAC.
- Do not automatically grant every dashboard user cluster-admin permissions.
- For shared access, configure an appropriate authentication method, such as OIDC, according to the Headlamp documentation.

---

# SECTION 15: KUBERNETES DASHBOARD (LEGACY)

The original Kubernetes Dashboard was a web-based interface for managing Kubernetes resources.

Official documentation:

https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

However, the Kubernetes Dashboard project is now deprecated, archived and unmaintained.

For new installations, Kubernetes recommends Headlamp.

Therefore, I recommend learning Headlamp rather than starting a new deployment of the old Kubernetes Dashboard.

If you encounter older tutorials, you may see commands such as:

```bash
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
```

These belong to the legacy Dashboard installation instructions.

Do not confuse the old Kubernetes Dashboard with Headlamp or Traefik's own dashboard.

---

# SECTION 16: TRAEFIK DASHBOARD

Traefik also has its own graphical dashboard.

This is different from Headlamp.

## 16.1 What does it display?

Traefik's dashboard focuses on traffic routing.

It can show information about:

- Routers
- Services
- Middleware
- Entry points
- Providers
- Routing configuration

For example:

```text
                   TRAEFIK DASHBOARD

                       Routers
                          |
             -------------------------
             |                       |
         shop.local             api.shop.local
             |                       |
       frontend-service        backend-service
```

## 16.2 Headlamp vs Traefik Dashboard

| Headlamp | Traefik Dashboard |
|---|---|
| Manages Kubernetes resources | Inspects Traefik routing |
| Shows Pods | Shows routers |
| Shows Deployments | Shows routing services |
| Shows Kubernetes Services | Shows middleware |
| Shows Nodes | Shows entry points |
| Shows Namespaces | Shows Traefik configuration |

You can use both.

## 16.3 Security

Do not expose Traefik's dashboard through an unauthenticated public URL.

Its API and dashboard can reveal sensitive routing and infrastructure information.

Use authentication, HTTPS and restricted access.

Official Traefik dashboard documentation:

https://doc.traefik.io/traefik/operations/dashboard/

---

# SECTION 17: OTHER KUBERNETES MANAGEMENT TOOLS

Besides Headlamp, there are other useful tools.

## 17.1 k9s

Website:

https://k9scli.io/

GitHub:

https://github.com/derailed/k9s

Purpose:

k9s is a terminal-based Kubernetes management interface.

It allows you to inspect and manage resources without repeatedly typing kubectl commands.

For example, you can:

- Browse Pods.
- View logs.
- Inspect Deployments.
- Delete resources.
- Inspect namespaces.
- View resource information.

Windows:

```powershell
winget install derailed.k9s
```

Linux:

Follow the installation instructions for your distribution:

https://k9scli.io/topics/install/

Why use it?

It is useful when you want a fast terminal interface rather than a graphical application.

## 17.2 OpenLens / Lens

Website:

https://k8slens.dev/

Purpose:

Lens is a graphical Kubernetes IDE.

It provides a graphical environment for managing Kubernetes clusters.

Features include:

- Cluster management.
- Workload inspection.
- Resource management.
- Logs.
- Terminal access.
- Metrics integrations.

Check the current edition, licensing and installation requirements on its official website.

## 17.3 kubectx

GitHub:

https://github.com/ahmetb/kubectx

Purpose:

kubectx helps you switch between Kubernetes contexts.

For example, imagine you have:

```text
docker-desktop
development-cluster
production-cluster
```

You can use kubectx to switch between them.

```bash
kubectx
```

Switch:

```bash
kubectx docker-desktop
```

## 17.4 kubens

kubens is distributed alongside kubectx.

Purpose:

It helps you switch between Kubernetes namespaces.

Example:

```bash
kubens
```

Switch:

```bash
kubens dashboard
```

Switch back:

```bash
kubens default
```

## 17.5 kustomize

Website:

https://kustomize.io/

Purpose:

Kustomize helps manage Kubernetes YAML configurations using reusable bases and overlays.

For example:

```text
kubernetes/
    base/
        deployment.yaml
        service.yaml
    overlays/
        development/
        production/
```

It is useful when the same application needs different configurations for development and production.

kubectl includes built-in Kustomize support:

```bash
kubectl apply -k ./kubernetes/overlays/development
```

---

# SECTION 18: SUPPORTING KUBERNETES TOOLS

These tools are not all Ingress Controllers, but they help build a complete Kubernetes environment.

## 18.1 cert-manager

Website:

https://cert-manager.io/

Purpose:

cert-manager automates TLS certificate management inside Kubernetes.

It can:

- Request certificates.
- Renew certificates.
- Store certificates as Kubernetes Secrets.
- Integrate with certificate authorities.
- Work with Let's Encrypt through supported ACME challenges.

Why install it?

Suppose you have:

```text
https://shop.example.com
https://api.example.com
```

You need valid TLS certificates to secure HTTPS traffic.

cert-manager can automate certificate issuance and renewal.

Official installation documentation:

https://cert-manager.io/docs/installation/

Helm installation:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

Create namespace:

```bash
kubectl create namespace cert-manager
```

Install the chart:

```bash
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --set crds.enabled=true \
  --wait
```

Verify:

```bash
kubectl get pods -n cert-manager
```

## 18.2 MetalLB

Website:

https://metallb.io/

Purpose:

MetalLB provides LoadBalancer functionality for Kubernetes clusters that do not have a cloud provider's load balancer.

Why is this important?

In a cloud environment, a Service of type LoadBalancer can request an external load balancer from the cloud provider.

In a local cluster, such as a self-managed Linux cluster, this functionality may not exist automatically.

MetalLB can provide it by allocating addresses from a configured IP address pool.

Important:

Do not install MetalLB blindly in Docker Desktop Kubernetes. Docker Desktop has its own networking integration, and MetalLB address allocation must be compatible with your cluster network.

Official installation:

https://metallb.io/installation/

## 18.3 Metrics Server

GitHub:

https://github.com/kubernetes-sigs/metrics-server

Purpose:

Metrics Server collects resource usage metrics from Kubernetes nodes and Pods.

For example:

```bash
kubectl top nodes
kubectl top pods -A
```

Why install it?

It helps Kubernetes obtain CPU and memory metrics used by tools such as the Horizontal Pod Autoscaler.

Installation instructions:

https://github.com/kubernetes-sigs/metrics-server#installation

## 18.4 Prometheus

Website:

https://prometheus.io/

Purpose:

Prometheus collects and stores time-series monitoring data.

Examples:

- CPU usage.
- Memory usage.
- Request counts.
- Application response times.
- Error rates.

## 18.5 Grafana

Website:

https://grafana.com/

Purpose:

Grafana provides dashboards for visualizing monitoring data.

Prometheus collects metrics, while Grafana helps you visualize them.

Example:

```text
Kubernetes
     |
     |
Prometheus
     |
     |
Grafana
     |
     |
Monitoring Dashboard
```

A common Kubernetes monitoring stack is:

- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- kube-state-metrics

---

# SECTION 19: CONFIGURING LOCAL DOMAINS

Now we connect your Ingress Controller to your Windows or Linux computer.

Suppose you want:

```text
dashboard.com
api.dashboard.com
shop.local
```

These are local development names. They do not need to be registered public domains.

## 19.1 Windows hosts file

Open PowerShell as Administrator:

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

Add:

```text
127.0.0.1 dashboard.com
127.0.0.1 api.dashboard.com
127.0.0.1 shop.local
```

Save.

## 19.2 Linux hosts file

Open a terminal:

```bash
sudo nano /etc/hosts
```

Add:

```text
127.0.0.1 dashboard.com
127.0.0.1 api.dashboard.com
127.0.0.1 shop.local
```

Save the file.

## 19.3 What does this do?

The hosts file provides local hostname-to-IP mappings.

For example:

```text
127.0.0.1 dashboard.com
```

means:

When your computer tries to resolve `dashboard.com`, use the loopback address `127.0.0.1`.

It does not register a public domain.

It does not configure Kubernetes.

It only controls name resolution on the computer where you edit the file.

## 19.4 Test hostname resolution

Windows:

```powershell
ping dashboard.com
```

Linux:

```bash
getent hosts dashboard.com
```

You should see the hostname resolve to `127.0.0.1`.

Note: A successful ping does not prove that your Ingress Controller is running.

---

# SECTION 20: TESTING AN INGRESS CONTROLLER

Once Traefik is installed, deploy a small application.

We will use Nginx as the example application.

## 20.1 Create a namespace

```bash
kubectl create namespace dashboard
```

## 20.2 Create a Deployment

Create a file named:

```text
nginx-deployment.yaml
```

Contents:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: dashboard
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check:

```bash
kubectl get pods -n dashboard
```

## 20.3 Create a Service

Create:

```text
nginx-service.yaml
```

Contents:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dashboard-service
  namespace: dashboard
spec:
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
  type: ClusterIP
```

Apply:

```bash
kubectl apply -f nginx-service.yaml
```

Check:

```bash
kubectl get services -n dashboard
```

## 20.4 Create an Ingress resource

Create:

```text
dashboard-ingress.yaml
```

Contents:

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
                name: dashboard-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f dashboard-ingress.yaml
```

Check:

```bash
kubectl get ingress -n dashboard
```

## 20.5 Access through Traefik

Start port forwarding:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

Keep it running.

Open your browser:

```text
http://dashboard.com:8080
```

You should see the Nginx welcome page.

The request flow is:

```text
Browser
   |
   | http://dashboard.com:8080
   |
Hosts file
   |
   | 127.0.0.1
   |
Windows local port 8080
   |
   |
Traefik
   |
   | Host: dashboard.com
   |
Ingress rule
   |
   |
dashboard-service
   |
   |
Nginx Pod
```

Note:

This example assumes Traefik's Service is named `traefik` and exposes HTTP on port 80. Check your actual Service if the command does not work.

---

# SECTION 21: MANAGING AND UPDATING INSTALLATIONS

## 21.1 List Helm installations

```bash
helm list -A
```

This displays Helm releases across namespaces.

## 21.2 Inspect Traefik

```bash
helm status traefik -n traefik
```

## 21.3 View configured Helm values

```bash
helm get values traefik -n traefik
```

## 21.4 View all values

```bash
helm get values traefik -n traefik --all
```

## 21.5 Upgrade Traefik

Update repository information:

```bash
helm repo update
```

Upgrade:

```bash
helm upgrade traefik traefik/traefik -n traefik
```

For production, inspect the Chart version and release notes before upgrading. Preserve your intended custom values when performing upgrades.

## 21.6 View Kubernetes events

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 21.7 View Pod logs

```bash
kubectl logs -n traefik deployment/traefik
```

## 21.8 Describe a Pod

```bash
kubectl describe pods -n traefik
```

---

# SECTION 22: REMOVING INSTALLED TOOLS

## 22.1 Uninstall Traefik

```bash
helm uninstall traefik -n traefik
```

Delete namespace if it is no longer needed:

```bash
kubectl delete namespace traefik
```

## 22.2 Uninstall Headlamp inside Kubernetes

```bash
helm uninstall headlamp -n headlamp
```

Then:

```bash
kubectl delete namespace headlamp
```

## 22.3 Remove the local test application

```bash
kubectl delete namespace dashboard
```

This removes the namespaced application resources in that namespace.

Be careful when deleting namespaces containing persistent storage or other important resources.

## 22.4 Uninstall Headlamp desktop on Windows

If installed using Winget:

```powershell
winget uninstall headlamp
```

If installed using Chocolatey:

```powershell
choco uninstall headlamp
```

## 22.5 Uninstall Headlamp on Linux

If installed through Flatpak:

```bash
flatpak uninstall io.kinvolk.Headlamp
```

If installed using an AppImage, remove the downloaded AppImage file.

---

# SECTION 23: TROUBLESHOOTING

## 23.1 kubectl cannot connect to Kubernetes

Error example:

```text
The connection to the server localhost:8080 was refused
```

Possible reasons:

- Kubernetes is not running.
- The wrong context is selected.
- Your kubeconfig is missing or incorrect.

Check:

```bash
kubectl config current-context
kubectl config get-contexts
kubectl cluster-info
kubectl get nodes
```

## 23.2 Traefik Pod is not running

Check:

```bash
kubectl get pods -n traefik
```

Describe:

```bash
kubectl describe pod -n traefik
```

Read logs:

```bash
kubectl logs -n traefik deployment/traefik
```

Possible causes:

- Container image cannot download.
- Insufficient resources.
- Configuration errors.
- Scheduling problems.

## 23.3 Ingress has no address

Check:

```bash
kubectl get ingress -A
```

Describe:

```bash
kubectl describe ingress dashboard-ingress -n dashboard
```

Check the IngressClass:

```bash
kubectl get ingressclass
```

Make sure:

```yaml
ingressClassName: traefik
```

matches your installed controller's IngressClass.

## 23.4 Domain does not open

Check hostname resolution:

Windows:

```powershell
ping dashboard.com
```

Linux:

```bash
getent hosts dashboard.com
```

Check the Ingress:

```bash
kubectl get ingress -n dashboard
```

Check the Service:

```bash
kubectl get service -n dashboard
```

Check the Pods:

```bash
kubectl get pods -n dashboard
```

Check the endpoint addresses:

```bash
kubectl get endpointslices -n dashboard
```

## 23.5 Service has no endpoints

The Service selector might not match the Pod labels.

For example, the Service uses:

```yaml
selector:
  app: nginx
```

The Pod must have:

```yaml
labels:
  app: nginx
```

Check:

```bash
kubectl get pods -n dashboard --show-labels
```

## 23.6 Port is already in use

For example, port 8080 might already be occupied.

Use another local port:

```bash
kubectl port-forward -n traefik svc/traefik 8081:80
```

Then open:

```text
http://dashboard.com:8081
```

## 23.7 Dashboard cannot access Kubernetes

For Headlamp desktop:

```bash
kubectl config current-context
kubectl get nodes
```

For Headlamp installed inside Kubernetes:

```bash
kubectl get pods -n headlamp
kubectl get services -n headlamp
```

Also inspect its authentication and RBAC configuration.

---

# SECTION 24: OFFICIAL DOWNLOAD WEBSITES AND DOCUMENTATION

Use these official websites when downloading tools or reading installation instructions.

| Tool | Official website |
|---|---|
| Kubernetes | https://kubernetes.io/ |
| kubectl | https://kubernetes.io/docs/tasks/tools/ |
| Helm | https://helm.sh/ |
| Traefik | https://traefik.io/ |
| Traefik Kubernetes docs | https://doc.traefik.io/traefik/ |
| Kong | https://konghq.com/ |
| HAProxy | https://www.haproxy.com/ |
| Envoy Gateway | https://gateway.envoyproxy.io/ |
| Headlamp | https://headlamp.dev/ |
| Headlamp releases | https://github.com/kubernetes-sigs/headlamp/releases |
| k9s | https://k9scli.io/ |
| Lens | https://k8slens.dev/ |
| kubectx | https://github.com/ahmetb/kubectx |
| Kustomize | https://kustomize.io/ |
| cert-manager | https://cert-manager.io/ |
| MetalLB | https://metallb.io/ |
| Metrics Server | https://github.com/kubernetes-sigs/metrics-server |
| Prometheus | https://prometheus.io/ |
| Grafana | https://grafana.com/ |

---

# SECTION 25: MY RECOMMENDED INSTALLATION ORDER

Do not install every tool at once. Learn them in a logical order.

## Stage 1: Basic Kubernetes tools

Install and understand:

1. kubectl
2. Helm
3. Docker Desktop Kubernetes

Practise:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
helm version
```

## Stage 2: Graphical management

Install:

1. Headlamp desktop
2. Optionally k9s

Practise viewing Pods, Services, Deployments, Namespaces and Events.

## Stage 3: Networking

Install:

1. Traefik
2. Deploy Nginx
3. Create a ClusterIP Service
4. Create an Ingress resource
5. Configure your hosts file
6. Test a local domain

## Stage 4: Security

Learn:

1. Kubernetes RBAC
2. ServiceAccounts
3. cert-manager
4. TLS certificates
5. Authentication
6. NetworkPolicies

## Stage 5: Monitoring

Learn:

1. Metrics Server
2. Prometheus
3. Grafana
4. Alertmanager

## Stage 6: Advanced networking

Learn:

1. Gateway API
2. Envoy Gateway
3. Kong
4. HAProxy
5. Advanced traffic management

---

# FINAL ARCHITECTURE FOR YOUR LEARNING ENVIRONMENT

For your React and Django applications, this is a useful target architecture:

```text
                     WINDOWS / LINUX
                           |
                           |
                     LOCAL DOMAINS
                           |
             ----------------------------
             |                          |
         shop.local                api.shop.local
             |                          |
             ----------------------------
                           |
                           |
                   TRAEFIK CONTROLLER
                           |
             ----------------------------
             |                          |
             |                          |
       FRONTEND SERVICE           BACKEND SERVICE
             |                          |
         React Pods                 Django Pods
                                        |
                                        |
                                  MONGODB SERVICE
                                        |
                                        |
                                   MongoDB Pod


                   KUBERNETES MANAGEMENT

                       HEADLAMP
                          |
                          |
                    KUBERNETES API
                          |
             ---------------------------
             |           |             |
           Nodes       Pods         Services
```

Remember these distinctions:

- **Traefik:** routes incoming application traffic.
- **Headlamp:** gives you a graphical view of Kubernetes.
- **kubectl:** lets you manage Kubernetes through commands.
- **Helm:** installs and manages packaged Kubernetes applications.
- **cert-manager:** automates TLS certificates.
- **MetalLB:** provides LoadBalancer IP allocation in supported bare-metal/local environments.
- **Prometheus:** collects monitoring metrics.
- **Grafana:** displays monitoring information.
- **k9s:** gives you a terminal-based Kubernetes interface.

You do not need to install all of them to run Kubernetes. Install tools when you understand the problem they solve.