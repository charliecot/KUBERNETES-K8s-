
# KUBERNETES, APACHE, INGRESS AND PRODUCTION DEPLOYMENT
## Complete Beginner-to-Intermediate Reference Guide

---

# TABLE OF CONTENTS

1. Introduction to Kubernetes Architecture
2. Understanding Dockerfile, Images, Pods and Containers
3. Kubernetes Deployments
4. Kubernetes Services
5. Kubernetes DNS and Service Names
6. Apache HTTP Server
7. Using Apache Inside Kubernetes
8. Apache Configuration and Modules
9. Apache as a Reverse Proxy
10. Kubernetes Ingress
11. Ingress Controllers
12. Ingress Classes
13. Ingress Routing Rules
14. Ingress TLS and HTTPS
15. Ingress vs Service vs Apache
16. Gateway API
17. ConfigMaps
18. Secrets
19. Persistent Volumes and Storage
20. RBAC
21. ServiceAccounts
22. NetworkPolicies
23. Helm
24. Kustomize
25. Horizontal Pod Autoscaler (HPA)
26. PodDisruptionBudget (PDB)
27. TLS and Certificates
28. Monitoring
29. Logging
30. Backups and Recovery
31. CI/CD
32. Cluster Upgrades
33. Health Checks and Probes
34. Resource Requests and Limits
35. Kubernetes Security Best Practices
36. Recommended Project Structure
37. Practical React + Django + Apache Architecture
38. Important kubectl Commands
39. Troubleshooting
40. Final Revision

---

# SECTION 1: INTRODUCTION TO KUBERNETES ARCHITECTURE

## 1.1 What is Kubernetes?

Kubernetes is a container orchestration platform.

It helps you deploy, manage, scale and maintain containerized applications.

Imagine you have these applications:

- React frontend
- Django backend
- PostgreSQL database
- Redis
- Apache HTTP Server

You can package each application into a Docker image and run the containers using Kubernetes.

Kubernetes helps manage those containers.

## 1.2 Important Kubernetes components

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests |
| Scheduler | Selects which node should run a Pod |
| Controller Manager | Runs controllers that maintain desired state |
| etcd | Stores Kubernetes cluster state |
| Kubelet | Manages Pods on a node |
| kube-proxy | Implements Service networking rules in clusters that use it |
| Container Runtime | Runs containers, such as containerd |

## 1.3 Control plane and worker nodes

The control plane manages the cluster.

Worker nodes run application workloads.

A simplified architecture:

```text
KUBERNETES CLUSTER
|
|--- CONTROL PLANE
|      |
|      |--- API Server
|      |--- Scheduler
|      |--- Controller Manager
|      |--- etcd
|
|--- WORKER NODE
       |
       |--- Kubelet
       |--- Container Runtime
       |
       |--- Pod
       |     |
       |     |--- Container
       |
       |--- Pod
             |
             |--- Container
```

In a small development cluster, a node may perform both control-plane and workload duties.

---

# SECTION 2: DOCKERFILE, IMAGES, PODS AND CONTAINERS

These concepts are related but are not the same.

## 2.1 Dockerfile

A Dockerfile contains instructions for building a container image.

Example:

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "main.py"]
```

Build the image:

```powershell
docker build -t django-app:v1 .
```

## 2.2 Docker image

An image is a packaged application containing the files, dependencies and instructions required to start a container.

List images:

```powershell
docker images
```

## 2.3 Container

A container is a running instance of an image.

Run an image directly with Docker:

```powershell
docker run -d -p 8000:8000 django-app:v1
```

## 2.4 Pod

A Pod is the smallest deployable unit in Kubernetes.

A Pod can contain one or more containers.

Example:

```text
Pod
|
|--- Django container
|--- Sidecar container (optional)
```

Containers inside one Pod share the same network namespace and can communicate using localhost.

## 2.5 Deployment

A Deployment manages replicated Pods.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: django-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: django

  template:
    metadata:
      labels:
        app: django

    spec:
      containers:
        - name: django
          image: django-app:v1

          ports:
            - containerPort: 8000
```

Apply:

```powershell
kubectl apply -f deployment.yaml
```

Check:

```powershell
kubectl get deployments
kubectl get pods
```

IMPORTANT:

A Dockerfile builds an image.

A Kubernetes Deployment tells Kubernetes how to run and manage Pods using that image.

Kubernetes does not normally build the Dockerfile automatically.

---

# SECTION 3: KUBERNETES DEPLOYMENTS

A Deployment manages application Pods.

## 3.1 Why use Deployments?

Suppose you want three copies of your Django application.

Instead of manually creating three Pods, define:

```yaml
spec:
  replicas: 3
```

Kubernetes tries to maintain three replicas.

If one Pod crashes, the Deployment's ReplicaSet helps create a replacement.

## 3.2 Important Deployment options

| Option | Purpose |
|---|---|
| replicas | Desired number of Pods |
| selector | Identifies Pods managed by the Deployment |
| template | Defines the Pod specification |
| strategy | Controls how updates happen |
| revisionHistoryLimit | Number of old ReplicaSet revisions to retain |
| minReadySeconds | Time a Pod must remain ready before being considered available |
| progressDeadlineSeconds | Maximum time for Deployment progress |

## 3.3 Deployment strategies

### RollingUpdate

Updates Pods gradually.

```yaml
strategy:
  type: RollingUpdate

  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

`maxSurge`:

Maximum number of additional Pods that may be created during an update.

`maxUnavailable`:

Maximum number of unavailable Pods allowed during an update.

### Recreate

Stops old Pods before creating replacement Pods.

```yaml
strategy:
  type: Recreate
```

Useful when an application cannot safely run old and new versions simultaneously.

## 3.4 Update an application

Change the image:

```powershell
kubectl set image deployment/django-deployment django=django-app:v2
```

Watch the rollout:

```powershell
kubectl rollout status deployment/django-deployment
```

View history:

```powershell
kubectl rollout history deployment/django-deployment
```

Undo the latest rollout:

```powershell
kubectl rollout undo deployment/django-deployment
```

---

# SECTION 4: KUBERNETES SERVICES

## 4.1 What is a Service?

A Kubernetes Service provides a stable network endpoint for accessing a group of Pods.

Why do we need it?

Pod IP addresses can change when Pods are recreated.

For example:

```text
First Pod:
10.244.0.10

Replacement Pod:
10.244.0.20
```

If another application communicates directly with the Pod IP, the address may become invalid.

A Service gives the application a stable address.

## 4.2 Service types

Kubernetes provides these main Service types:

### ClusterIP

Default Service type.

Makes an application reachable inside the cluster.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: django-service

spec:
  type: ClusterIP

  selector:
    app: django

  ports:
    - port: 8000
      targetPort: 8000
```

Communication:

```text
http://django-service:8000
```

Use ClusterIP for internal applications such as:

- Django
- PostgreSQL
- Redis
- Internal microservices

### NodePort

Exposes a Service through a port on each node.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: django-service

spec:
  type: NodePort

  selector:
    app: django

  ports:
    - port: 8000
      targetPort: 8000
      nodePort: 30080
```

Access format:

```text
http://NODE_IP:30080
```

The node IP must be reachable from the client.

NodePort normally uses the range 30000–32767 unless the cluster has been configured differently.

### LoadBalancer

Requests an external load balancer from the cluster's infrastructure provider.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: django-service

spec:
  type: LoadBalancer

  selector:
    app: django

  ports:
    - port: 80
      targetPort: 8000
```

On a cloud provider, this may provision an external load balancer.

On Docker Desktop, behavior depends on its Kubernetes networking implementation.

A LoadBalancer Service does not automatically mean that the application has a public Internet IP.

### ExternalName

Maps a Service name to an external DNS name.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-api

spec:
  type: ExternalName
  externalName: api.example.com
```

This does not create a proxy or load balancer. It provides a DNS alias.

## 4.3 Important Service fields

| Field | Meaning |
|---|---|
| type | Service type |
| selector | Identifies matching Pods |
| ports | Service ports |
| port | Port exposed by the Service |
| targetPort | Port on the Pod/container |
| nodePort | Port exposed on nodes |
| protocol | TCP or UDP |
| sessionAffinity | Controls client session affinity |
| clusterIP | Internal Service IP |

---

# SECTION 5: KUBERNETES DNS AND SERVICE NAMES

This section is particularly important for your Apache configuration.

## 5.1 How Service DNS works

Kubernetes normally provides DNS through CoreDNS.

Suppose you have a Service:

```yaml
metadata:
  name: django-service
```

And it belongs to the namespace:

```text
backend
```

If Apache is in the same namespace, it can use:

```text
http://django-service:8000
```

If Apache is in another namespace, use:

```text
http://django-service.backend.svc.cluster.local:8000
```

The general DNS format is:

```text
SERVICE_NAME.NAMESPACE.svc.CLUSTER_DOMAIN
```

The common default cluster domain is:

```text
cluster.local
```

It can be different if your cluster was configured differently.

## 5.2 Examples

Django Service:

```text
django-service.backend.svc.cluster.local
```

React Service:

```text
react-service.frontend.svc.cluster.local
```

Redis Service:

```text
redis-service.database.svc.cluster.local
```

PostgreSQL Service:

```text
postgres-service.database.svc.cluster.local
```

## 5.3 Test Service DNS

Create a temporary diagnostic Pod:

```powershell
kubectl run dns-test `
  --image=busybox:1.36 `
  --restart=Never `
  --command -- sleep 3600
```

Open a shell:

```powershell
kubectl exec -it dns-test -- sh
```

Test DNS:

```sh
nslookup django-service.backend.svc.cluster.local
```

Test HTTP if the application supports it:

```sh
wget -qO- http://django-service.backend.svc.cluster.local:8000
```

Exit:

```sh
exit
```

Delete the test Pod:

```powershell
kubectl delete pod dns-test
```

IMPORTANT:

A Service DNS name works inside the Kubernetes cluster.

It is not normally a public Internet address.

---

# SECTION 6: APACHE HTTP SERVER

## 6.1 What is Apache?

Apache HTTP Server is a web server.

It can:

- Serve HTML files.
- Serve CSS files.
- Serve JavaScript files.
- Serve images and documents.
- Host multiple websites.
- Handle HTTP and HTTPS.
- Redirect requests.
- Act as a reverse proxy.
- Provide authentication and access control.
- Work with application servers.

Official documentation:

https://httpd.apache.org/docs/2.4/

## 6.2 Install Apache using Docker

You can practise Apache without installing it directly on Windows.

```powershell
docker run -d `
  --name apache-server `
  -p 8080:80 `
  httpd:2.4
```

Open:

```text
http://localhost:8080
```

View the container:

```powershell
docker ps
```

View logs:

```powershell
docker logs apache-server
```

Open a shell:

```powershell
docker exec -it apache-server sh
```

Stop:

```powershell
docker stop apache-server
```

Remove:

```powershell
docker rm apache-server
```

## 6.3 Apache's default directories

For the official Apache HTTP Server Docker image, common paths include:

```text
/usr/local/apache2/
|
|--- conf/
|     |
|     |--- httpd.conf
|
|--- htdocs/
|     |
|     |--- index.html
|
|--- logs/
```

| Directory/file | Purpose |
|---|---|
| conf/ | Configuration files |
| conf/httpd.conf | Main Apache configuration |
| htdocs/ | Default document root |
| logs/ | Access and error logs |
| modules/ | Apache modules |

The layout can differ between Linux distributions and Apache images.

For example, Debian-based installations often use:

```text
/etc/apache2/
|
|--- apache2.conf
|--- ports.conf
|--- sites-available/
|--- sites-enabled/
|--- mods-available/
|--- mods-enabled/
```

Do not assume the paths are identical across Apache images.

---

# SECTION 7: USING APACHE INSIDE KUBERNETES

You can run Apache as a container inside a Kubernetes Pod.

## 7.1 Project structure

Create a directory:

```text
apache-kubernetes/
|
|--- Dockerfile
|--- index.html
|--- apache-deployment.yaml
|--- apache-service.yaml
```

## 7.2 Create index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Apache on Kubernetes</title>
</head>

<body>
    <h1>Apache is running inside Kubernetes!</h1>
</body>
</html>
```

## 7.3 Create Dockerfile

```dockerfile
FROM httpd:2.4

COPY ./index.html /usr/local/apache2/htdocs/index.html

EXPOSE 80
```

## 7.4 Build the image

```powershell
docker build -t apache-k8s:v1 .
```

Make sure the image is available to your Docker Desktop Kubernetes nodes.

If the image is not available to the Kubernetes runtime, use an image registry and push it:

```powershell
docker tag apache-k8s:v1 YOUR_USERNAME/apache-k8s:v1

docker push YOUR_USERNAME/apache-k8s:v1
```

Then use the pushed image name in the Deployment.

For a locally available image, `imagePullPolicy: IfNotPresent` can prevent unnecessary registry pulls.

## 7.5 Create Apache Deployment

File: apache-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: apache-deployment
  namespace: edge

spec:
  replicas: 2

  selector:
    matchLabels:
      app: apache

  template:
    metadata:
      labels:
        app: apache

    spec:
      containers:
        - name: apache
          image: apache-k8s:v1

          imagePullPolicy: IfNotPresent

          ports:
            - name: http
              containerPort: 80
```

Create the namespace first:

```powershell
kubectl create namespace edge
```

Apply:

```powershell
kubectl apply -f apache-deployment.yaml
```

Check:

```powershell
kubectl get pods -n edge
```

## 7.6 Create Apache Service

File: apache-service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: apache-service
  namespace: edge

spec:
  type: ClusterIP

  selector:
    app: apache

  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```powershell
kubectl apply -f apache-service.yaml
```

Check:

```powershell
kubectl get services -n edge
```

Apache is now reachable inside the cluster through:

```text
apache-service.edge.svc.cluster.local
```

---

# SECTION 8: APACHE CONFIGURATION AND MODULES

Apache uses configuration directives.

A directive is an instruction telling Apache how to behave.

Example:

```apache
ServerName localhost
```

This configures the server name.

## 8.1 Important Apache directives

### ServerRoot

Specifies the main Apache configuration directory.

```apache
ServerRoot "/usr/local/apache2"
```

### Listen

Specifies which address and port Apache listens on.

```apache
Listen 80
```

### ServerName

Defines the server's hostname.

```apache
ServerName example.com
```

### DocumentRoot

Specifies the directory containing website files.

```apache
DocumentRoot "/usr/local/apache2/htdocs"
```

### Directory

Controls access and behavior for a filesystem directory.

```apache
<Directory "/usr/local/apache2/htdocs">
    Require all granted
    AllowOverride None
</Directory>
```

### DirectoryIndex

Specifies the default file Apache looks for.

```apache
DirectoryIndex index.html index.php
```

### ErrorLog

Defines where Apache writes error logs.

```apache
ErrorLog /proc/self/fd/2
```

### CustomLog

Defines where access logs are written.

```apache
CustomLog /proc/self/fd/1 combined
```

These file descriptor paths are useful in containers because logs are written to standard output and standard error.

## 8.2 Apache modules

Apache uses modules to add features.

Important modules include:

| Module | Responsibility |
|---|---|
| mod_rewrite | URL rewriting |
| mod_proxy | Proxy functionality |
| mod_proxy_http | HTTP reverse proxy support |
| mod_ssl | TLS/SSL support |
| mod_headers | Request and response headers |
| mod_deflate | Compression |
| mod_expires | Cache expiration headers |
| mod_auth_basic | Basic authentication |
| mod_authn_file | File-based authentication |
| mod_authz_core | Authorization |
| mod_alias | URL aliases and redirects |
| mod_dir | Directory handling |
| mod_mime | MIME type handling |
| mod_status | Server status information |
| mod_proxy_balancer | Proxy load balancing |

## 8.3 Enable modules in the official Apache Docker image

The official image may already include some modules.

Check loaded modules:

```powershell
docker exec apache-server httpd -M
```

Check configuration syntax:

```powershell
docker exec apache-server httpd -t
```

For modules compiled as shared modules, enable them in the Apache configuration using the appropriate LoadModule directive.

Example:

```apache
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule headers_module modules/mod_headers.so
```

Do not load a module twice.

Also verify that the module file exists in the image.

---

# SECTION 9: APACHE AS A REVERSE PROXY

## 9.1 What is a reverse proxy?

A reverse proxy receives a request from a client and forwards that request to another server.

Example:

```text
Browser
   |
   |
   v
Apache
   |
   |------> React application
   |
   |------> Django API
   |
   |------> Another internal service
```

The user communicates with Apache rather than connecting directly to every backend application.

## 9.2 Why use a reverse proxy?

- Provide one entry point.
- Route different URL paths to different applications.
- Hide internal application addresses.
- Apply selected security headers.
- Terminate TLS when configured.
- Forward requests to multiple backend services.
- Centralize some web-server configuration.

A reverse proxy is not automatically a firewall or a complete security solution.

## 9.3 ProxyPass

`ProxyPass` maps a local URL path to a remote server.

Example:

```apache
ProxyPass /api/ http://django-service.backend.svc.cluster.local:8000/api/
```

Meaning:

When a request reaches Apache at `/api/`, Apache forwards it to the Django Service.

## 9.4 ProxyPassReverse

Example:

```apache
ProxyPassReverse /api/ http://django-service.backend.svc.cluster.local:8000/api/
```

This adjusts certain redirect response headers returned by the backend so that they refer to the public-facing proxy address.

## 9.5 ProxyPreserveHost

```apache
ProxyPreserveHost On
```

This tells Apache to preserve the incoming Host header when forwarding requests.

The backend may need the original hostname for URL generation or host validation.

## 9.6 Complete reverse proxy example

Suppose:

- React Service is in namespace frontend.
- Django Service is in namespace backend.
- Apache is in namespace edge.

Apache configuration:

```apache
ServerName example.com

ProxyRequests Off
ProxyPreserveHost On

ProxyPass /api/ http://django-service.backend.svc.cluster.local:8000/api/
ProxyPassReverse /api/ http://django-service.backend.svc.cluster.local:8000/api/

ProxyPass / http://react-service.frontend.svc.cluster.local:80/
ProxyPassReverse / http://react-service.frontend.svc.cluster.local:80/
```

IMPORTANT:

`ProxyRequests Off` disables ordinary forward proxying. Do not create an unsecured open proxy.

Put specific routes before general routes.

For example, `/api/` must come before `/`.

## 9.7 Reverse proxy versus forward proxy

| Forward Proxy | Reverse Proxy |
|---|---|
| Represents clients | Represents backend servers |
| Often controls outbound client traffic | Receives inbound traffic |
| Client connects through proxy | Client connects to proxy |
| Example: organizational web proxy | Example: Apache in front of Django |

---

# SECTION 10: KUBERNETES INGRESS

## 10.1 What is Ingress?

Ingress is a Kubernetes API resource used to define HTTP and HTTPS routing rules from outside the cluster to Services inside the cluster.

It can route requests using:

- Hostnames
- URL paths
- Backend Services

Example:

```text
https://example.com/
```

Routes to the frontend.

```text
https://example.com/api/
```

Routes to the backend.

## 10.2 Why do we need Ingress?

Imagine you have three applications:

```text
React
Django
Admin Dashboard
```

Without an Ingress or another shared entry point, you might expose each application separately.

For example:

```text
example.com:30001
example.com:30002
example.com:30003
```

With Ingress, you can use one hostname:

```text
example.com/
example.com/api/
example.com/admin/
```

Ingress provides routing rules.

## 10.3 Important: Ingress is not the Ingress Controller

These two concepts are different.

### Ingress

A Kubernetes resource containing routing rules.

### Ingress Controller

A running implementation that reads Ingress resources and configures the actual traffic-handling proxy or load balancer.

Examples of implementations include:

- Traefik
- HAProxy-based controllers
- Apache-based controller implementations
- NGINX-based controllers
- Cloud-provider-specific controllers

Creating an Ingress YAML file alone does not make routing work.

You need a compatible controller running in your cluster.

## 10.4 How Ingress works

```text
                  INTERNET
                     |
                     |
                     v
              External Entry
                     |
                     v
              Ingress Controller
                     |
             Reads Ingress rules
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Frontend    Backend    Admin
       Service     Service    Service
          |          |          |
          v          v          v
        React      Django     Admin App
         Pods       Pods       Pods
```

## 10.5 Ingress request flow

1. A user visits `https://example.com/api/`.
2. DNS resolves the domain to the external entry point.
3. Traffic reaches the Ingress Controller.
4. The controller examines the hostname and URL path.
5. It finds the matching Ingress rule.
6. It forwards the request to the selected Kubernetes Service.
7. The Service forwards traffic to an appropriate ready Pod.
8. The application processes the request and returns a response.

---

# SECTION 11: INGRESS CONTROLLERS

## 11.1 Why is an Ingress Controller necessary?

Kubernetes stores the Ingress routing rules.

The controller implements those rules.

Think of it this way:

- Ingress = instructions.
- Ingress Controller = software that performs the instructions.

## 11.2 Examples

### Traefik

A reverse proxy and load balancer that can integrate with Kubernetes.

It supports Kubernetes Ingress resources and Gateway API depending on the installed version and configuration.

Official site:

https://traefik.io/traefik/

### HAProxy

A reverse proxy and load balancer.

It has Kubernetes integrations.

Official site:

https://www.haproxy.com/

### NGINX-based controllers

NGINX-based controllers can implement Kubernetes Ingress routing.

Check the current maintenance status and documentation of the specific controller before choosing it.

### Apache

Apache can act as a reverse proxy and web server.

It can be deployed inside Kubernetes.

However, simply running an Apache Deployment does not automatically make it an Ingress Controller.

You can use Apache as an ordinary application-level entry point, or use a specifically designed Apache-based Kubernetes controller if its implementation supports your requirements.

## 11.3 Install an Ingress Controller

There is no universal installation command.

The installation depends on the controller and your cluster.

For example, a controller may be installed using:

- Helm
- Kubernetes YAML manifests
- A cloud-provider integration
- A supported Kubernetes add-on

Before installing one, verify:

1. Kubernetes version compatibility.
2. Controller maintenance status.
3. Supported Ingress API versions.
4. Gateway API support, if needed.
5. TLS support.
6. Load-balancer requirements.
7. Installation and upgrade instructions.

For Docker Desktop, check whether an Ingress Controller is already installed:

```powershell
kubectl get pods -A
kubectl get ingressclass
kubectl get services -A
```

Do not assume Docker Desktop has an Ingress Controller just because Kubernetes is enabled.

---

# SECTION 12: INGRESS CLASSES

## 12.1 What is IngressClass?

IngressClass identifies which Ingress Controller should handle an Ingress resource.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass

metadata:
  name: example-controller

spec:
  controller: example.com/ingress-controller
```

The controller string must match the controller implementation.

This example is illustrative, not a ready-to-install controller.

## 12.2 Referencing an IngressClass

```yaml
spec:
  ingressClassName: example-controller
```

This tells Kubernetes which IngressClass the Ingress should use.

The controller must actually be installed and configured to handle that class.

---

# SECTION 13: INGRESS ROUTING RULES

## 13.1 Path-based routing

Suppose you want:

```text
example.com/       -> React
example.com/api/   -> Django
example.com/admin/ -> Admin application
```

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress
  namespace: frontend

spec:
  ingressClassName: example-controller

  rules:
    - host: example.com

      http:
        paths:
          - path: /api
            pathType: Prefix

            backend:
              service:
                name: django-service
                port:
                  number: 8000

          - path: /
            pathType: Prefix

            backend:
              service:
                name: react-service
                port:
                  number: 80
```

IMPORTANT:

A standard Ingress backend Service must be in the same namespace as the Ingress resource.

Therefore, if Django and React Services are in different namespaces, you cannot directly reference both from this one Ingress resource.

Possible approaches:

1. Place the relevant Services in the same namespace.
2. Create separate Ingress resources in the respective application namespaces, using the same hostname and a compatible controller.
3. Use another routing architecture supported by your controller.

Do not assume an Ingress in namespace frontend can directly refer to a Service in namespace backend.

## 13.2 PathType

Kubernetes provides three path types.

### Exact

Matches the exact URL path.

```yaml
path: /login
pathType: Exact
```

Matches:

```text
/login
```

Does not match:

```text
/login/
/login/user
```

### Prefix

Matches a URL path prefix using path-element boundaries.

```yaml
path: /api
pathType: Prefix
```

Matches:

```text
/api
/api/
/api/users
/api/users/1
```

### ImplementationSpecific

The controller decides how to interpret the path.

```yaml
path: /something
pathType: ImplementationSpecific
```

Use it only when you understand the controller-specific behavior.

## 13.3 Host-based routing

You can route different domains to different Services.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: host-ingress

spec:
  ingressClassName: example-controller

  rules:

    - host: frontend.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

    - host: api.example.com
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

## 13.4 Default backend

A default backend handles requests that do not match the defined routing rules, depending on the controller configuration.

Example:

```yaml
spec:
  defaultBackend:
    service:
      name: default-service
      port:
        number: 80
```

## 13.5 Ingress annotations

Annotations are metadata used by controllers to support additional features.

Examples of features commonly configured through controller-specific annotations:

- Request body size.
- Timeouts.
- Redirect behavior.
- Authentication.
- Rate limiting.
- URL rewriting.

Example format:

```yaml
metadata:
  annotations:
    example.com/setting: "value"
```

This is only illustrative.

Annotations are not universally interchangeable. Always consult the documentation for your selected controller.

---

# SECTION 14: INGRESS TLS AND HTTPS

## 14.1 What is TLS?

TLS encrypts network communication.

HTTP:

```text
http://example.com
```

HTTPS:

```text
https://example.com
```

HTTPS uses HTTP over TLS.

TLS helps protect:

- Passwords
- Authentication tokens
- Cookies
- API requests
- User information

## 14.2 Create a TLS Secret

You need a certificate and its corresponding private key.

Suppose you have:

```text
tls.crt
tls.key
```

Create a Secret:

```powershell
kubectl create secret tls example-tls `
  --cert=tls.crt `
  --key=tls.key `
  -n frontend
```

Check:

```powershell
kubectl get secrets -n frontend
```

## 14.3 Configure TLS in Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: secure-ingress
  namespace: frontend

spec:
  ingressClassName: example-controller

  tls:
    - hosts:
        - example.com
      secretName: example-tls

  rules:
    - host: example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: react-service
                port:
                  number: 80
```

The TLS Secret must be in the same namespace as the Ingress.

The certificate must be valid for the hostname.

The selected controller must support the configured TLS behavior.

## 14.4 Certificate automation

In production, manually renewing certificates is inconvenient.

cert-manager is a popular Kubernetes certificate-management solution.

It can:

- Request certificates.
- Renew certificates.
- Integrate with certificate issuers.
- Store certificates in Kubernetes Secrets.

Official documentation:

https://cert-manager.io/docs/

A typical architecture:

```text
Ingress
   |
   v
TLS Secret
   |
   v
Certificate managed by cert-manager
   |
   v
Certificate issuer
```

---

# SECTION 15: INGRESS VS SERVICE VS APACHE

These concepts solve different problems.

| Component | Main responsibility |
|---|---|
| Service | Stable endpoint for Pods |
| Ingress | HTTP/HTTPS routing rules |
| Ingress Controller | Implements Ingress routing |
| Apache | Web server and reverse proxy |
| Deployment | Manages Pods |
| Pod | Runs one or more containers |

## Example architecture

```text
User Browser
     |
     v
External Load Balancer
     |
     v
Ingress Controller
     |
     v
Apache Service
     |
     v
Apache Pods
     |
     +------> React Service
     |
     +------> Django Service
```

This architecture is possible, but you do not always need both Ingress and Apache.

## When should you use Apache?

Use Apache when you want:

- Apache to serve React build files.
- Apache to proxy requests to Django.
- Apache Virtual Hosts.
- Apache-specific authentication or rewrite rules.
- Apache web-server functionality.

## When should you use Ingress?

Use Ingress when you want:

- One external entry point.
- Routing to multiple Kubernetes Services.
- Host-based routing.
- Path-based routing.
- Centralized TLS termination.

## Important architectural advice

Avoid adding components without a reason.

For a simple React + Django application, you might choose:

### Option A: Apache is the entry point

```text
Browser
   |
   v
Apache Service
   |
   +----> Django Service
   |
   +----> React files served directly by Apache
```

### Option B: Ingress is the entry point

```text
Browser
   |
   v
Ingress Controller
   |
   +----> React Service
   |
   +----> Django Service
```

### Option C: Ingress forwards to Apache

```text
Browser
   |
   v
Ingress Controller
   |
   v
Apache Service
   |
   +----> Django Service
   |
   +----> React Service
```

Option C is valid when you need Apache's additional reverse-proxy or web-server features.

It also introduces an additional network hop.

---

# SECTION 16: GATEWAY API

## 16.1 What is Gateway API?

Gateway API is a Kubernetes networking API designed to provide more expressive and role-oriented traffic management.

It is considered the newer direction for Kubernetes traffic routing.

The Ingress API remains supported, but it is frozen: Kubernetes is not planning further feature development for that API.

For new advanced routing projects, study Gateway API as well.

## 16.2 Important Gateway API resources

| Resource | Responsibility |
|---|---|
| GatewayClass | Defines a class of Gateway implementations |
| Gateway | Defines a traffic-handling entry point |
| HTTPRoute | Defines HTTP routing rules |
| GRPCRoute | Defines gRPC routing rules |
| TCPRoute | Defines TCP routing rules, where supported |
| TLSRoute | Defines TLS routing rules, where supported |

The available route types depend on the Gateway API version and implementation.

## 16.3 Gateway API architecture

```text
External User
     |
     v
Gateway
     |
     v
HTTPRoute
     |
     +------> Frontend Service
     |
     +------> Backend Service
```

## 16.4 GatewayClass example

This is an illustrative resource. The controller name must match an installed Gateway implementation.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass

metadata:
  name: example-gateway-class

spec:
  controllerName: example.com/gateway-controller
```

## 16.5 Gateway example

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway

metadata:
  name: application-gateway
  namespace: frontend

spec:
  gatewayClassName: example-gateway-class

  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
```

## 16.6 HTTPRoute example

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: frontend-route
  namespace: frontend

spec:
  parentRefs:
    - name: application-gateway

  hostnames:
    - example.com

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /

      backendRefs:
        - name: react-service
          port: 80
```

Gateway API requires a compatible implementation and the necessary CRDs.

Check the implementation documentation before applying examples.

---

# SECTION 17: CONFIGMAPS

## 17.1 What is a ConfigMap?

A ConfigMap stores non-sensitive configuration data.

Examples:

- Application environment settings.
- Configuration files.
- Feature flags.
- URLs.
- Application mode.

Do not use ConfigMaps to store passwords or private keys.

## 17.2 Create ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: django-config
  namespace: backend

data:
  DEBUG: "False"
  APP_NAME: "My Django Application"
  LOG_LEVEL: "INFO"
```

Apply:

```powershell
kubectl apply -f configmap.yaml
```

## 17.3 Use ConfigMap as environment variables

```yaml
spec:
  containers:
    - name: django

      image: django-app:v1

      envFrom:
        - configMapRef:
            name: django-config
```

## 17.4 Use individual environment variables

```yaml
env:
  - name: DEBUG
    valueFrom:
      configMapKeyRef:
        name: django-config
        key: DEBUG
```

## 17.5 Mount ConfigMap as a file

```yaml
volumes:
  - name: config-volume
    configMap:
      name: django-config

containers:
  - name: django
    image: django-app:v1

    volumeMounts:
      - name: config-volume
        mountPath: /app/config
```

The ConfigMap's keys become files in the mounted directory.

---

# SECTION 18: SECRETS

## 18.1 What is a Secret?

A Kubernetes Secret stores sensitive configuration data.

Examples:

- Database passwords.
- API tokens.
- TLS private keys.
- Application credentials.

A Secret is not automatically a complete security solution.

Base64 encoding is not encryption.

Protect access to Secrets using RBAC and appropriate cluster security settings.

## 18.2 Create a Secret

```powershell
kubectl create secret generic django-secret `
  --from-literal=SECRET_KEY='replace-with-a-secure-value' `
  --from-literal=DB_PASSWORD='replace-with-a-secure-password' `
  -n backend
```

## 18.3 Use a Secret as environment variables

```yaml
containers:
  - name: django
    image: django-app:v1

    env:
      - name: SECRET_KEY
        valueFrom:
          secretKeyRef:
            name: django-secret
            key: SECRET_KEY

      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: django-secret
            key: DB_PASSWORD
```

## 18.4 Use a Secret as a volume

```yaml
volumes:
  - name: credentials
    secret:
      secretName: django-secret

containers:
  - name: django
    image: django-app:v1

    volumeMounts:
      - name: credentials
        mountPath: /app/credentials
        readOnly: true
```

---

# SECTION 19: PERSISTENT VOLUMES AND STORAGE

## 19.1 Why do we need persistent storage?

A container's writable filesystem is not a reliable place to keep important application data.

When a Pod is replaced, its container filesystem may be lost.

For databases and file storage, use persistent storage.

## 19.2 Storage concepts

| Component | Meaning |
|---|---|
| Volume | Storage mounted into a Pod |
| PersistentVolume (PV) | Cluster storage resource |
| PersistentVolumeClaim (PVC) | Request for storage |
| StorageClass | Defines how storage is provisioned |
| CSI | Container Storage Interface |

## 19.3 Create a PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: postgres-pvc
  namespace: database

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

Apply:

```powershell
kubectl apply -f postgres-pvc.yaml
```

## 19.4 Mount PVC into a Pod

```yaml
spec:
  containers:
    - name: postgres
      image: postgres:17

      volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data

  volumes:
    - name: postgres-storage
      persistentVolumeClaim:
        claimName: postgres-pvc
```

Use a PostgreSQL image version compatible with your application.

## 19.5 Access modes

| Mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read/write mounting by one node at a time |
| ReadOnlyMany (ROX) | Read-only mounting by many nodes |
| ReadWriteMany (RWX) | Read/write mounting by many nodes |
| ReadWriteOncePod (RWOP) | Read/write mounting by one Pod, where supported |

These access modes describe storage mounting capabilities. Actual behavior depends on the storage driver.

## 19.6 Reclaim policies

Common policies:

- Retain
- Delete

Retain generally keeps the underlying storage after the claim is released.

Delete may remove the underlying storage, depending on the provisioner.

Always understand your storage class and reclaim policy before deleting PVCs.

---

# SECTION 20: RBAC

## 20.1 What is RBAC?

RBAC means Role-Based Access Control.

It controls who can perform which actions on Kubernetes resources.

For example:

- A developer can view Pods.
- A deployment automation account can update Deployments.
- An administrator can manage cluster resources.
- A monitoring account can read selected resources.

RBAC answers:

WHO can do WHAT to WHICH RESOURCE?

## 20.2 Important RBAC components

| Resource | Responsibility |
|---|---|
| Role | Defines permissions inside one namespace |
| ClusterRole | Defines permissions at cluster scope or reusable permissions |
| RoleBinding | Grants a Role or ClusterRole to subjects in one namespace |
| ClusterRoleBinding | Grants a ClusterRole across the cluster |

## 20.3 RBAC example

Suppose you want a ServiceAccount to read Pods in the backend namespace.

First create the namespace:

```powershell
kubectl create namespace backend
```

Create a ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: pod-reader
  namespace: backend
```

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader-role
  namespace: backend

rules:
  - apiGroups: [""]
    resources:
      - pods

    verbs:
      - get
      - list
      - watch
```

## 20.4 Understanding RBAC verbs

| Verb | Meaning |
|---|---|
| get | Read one resource |
| list | List resources |
| watch | Watch resource changes |
| create | Create resources |
| update | Replace/update a resource |
| patch | Partially modify a resource |
| delete | Delete a resource |
| deletecollection | Delete collections of resources |

## 20.5 Create RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: pod-reader-binding
  namespace: backend

subjects:
  - kind: ServiceAccount
    name: pod-reader
    namespace: backend

roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader-role
```

Apply:

```powershell
kubectl apply -f service-account.yaml
kubectl apply -f role.yaml
kubectl apply -f rolebinding.yaml
```

## 20.6 Test permissions

```powershell
kubectl auth can-i list pods `
  --as=system:serviceaccount:backend:pod-reader `
  -n backend
```

Expected:

```text
yes
```

Test deleting Pods:

```powershell
kubectl auth can-i delete pods `
  --as=system:serviceaccount:backend:pod-reader `
  -n backend
```

Expected:

```text
no
```

The ServiceAccount has only the permissions you granted.

IMPORTANT:

Use the principle of least privilege.

Do not grant cluster-admin to an application simply because it needs to read a few resources.

---

# SECTION 21: SERVICEACCOUNTS

## 21.1 What is a ServiceAccount?

A ServiceAccount provides an identity for a workload or automation process inside Kubernetes.

For example:

- A Pod that needs to communicate with the Kubernetes API.
- A monitoring application.
- An automation process.
- A controller.

A ServiceAccount is not the same as an ordinary human user identity.

## 21.2 Create ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: django-service-account
  namespace: backend
```

## 21.3 Assign ServiceAccount to a Deployment

```yaml
spec:
  template:
    spec:
      serviceAccountName: django-service-account

      containers:
        - name: django
          image: django-app:v1
```

## 21.4 Important security consideration

Do not give an application Kubernetes API permissions unless it needs them.

For applications that do not need Kubernetes API access, consider:

```yaml
automountServiceAccountToken: false
```

This can be set on a Pod or ServiceAccount.

Modern Kubernetes commonly uses projected, short-lived ServiceAccount tokens rather than automatically creating long-lived token Secrets.

## 21.5 ServiceAccount versus RBAC

A ServiceAccount provides identity.

RBAC grants permissions to that identity.

Example:

```text
Pod
 |
 | uses
 v
ServiceAccount
 |
 | receives permissions through
 v
RoleBinding
 |
 v
Role
 |
 v
Allowed Kubernetes actions
```

---

# SECTION 22: NETWORKPOLICIES

## 22.1 What is a NetworkPolicy?

A NetworkPolicy controls which network traffic is allowed to and from selected Pods.

It can control:

- Ingress traffic: traffic entering Pods.
- Egress traffic: traffic leaving Pods.

NetworkPolicies are useful for isolating applications.

Example:

You may want Django to receive traffic only from Apache, rather than from every Pod in the cluster.

IMPORTANT:

NetworkPolicy enforcement depends on the cluster's networking plugin.

Creating a NetworkPolicy does not guarantee that traffic will be restricted if the CNI does not support enforcement.

## 22.2 Default deny ingress

This policy blocks ingress traffic to selected Pods unless another policy allows it.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-ingress
  namespace: backend

spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

## 22.3 Allow Apache to access Django

Assume:

- Apache Pods have label `app: apache`.
- Apache is in namespace `edge`.
- Django Pods are in namespace `backend`.
- Django listens on TCP port 8000.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-apache-to-django
  namespace: backend

spec:
  podSelector:
    matchLabels:
      app: django

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge

          podSelector:
            matchLabels:
              app: apache

      ports:
        - protocol: TCP
          port: 8000
```

This allows traffic from Pods labelled `app: apache` in the `edge` namespace to Django Pods labelled `app: django` on TCP 8000.

## 22.4 Allow DNS egress

If you create a default-deny egress policy, DNS queries may also be blocked.

You may need a policy allowing DNS traffic to your cluster's DNS Pods.

Example for a typical CoreDNS deployment:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-dns
  namespace: backend

spec:
  podSelector: {}

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system

          podSelector:
            matchLabels:
              k8s-app: kube-dns

      ports:
        - protocol: UDP
          port: 53

        - protocol: TCP
          port: 53
```

The labels and DNS Pod location must match your actual cluster.

## 22.5 NetworkPolicy directions

| Direction | Meaning |
|---|---|
| Ingress | Incoming traffic to selected Pods |
| Egress | Outgoing traffic from selected Pods |

## 22.6 Important limitation

NetworkPolicies are not a replacement for:

- Firewalls.
- Application authentication.
- TLS.
- RBAC.
- Web application security.

Use multiple security layers.

---

# SECTION 23: HELM

## 23.1 What is Helm?

Helm is a Kubernetes package manager.

It helps you install, configure, upgrade and remove Kubernetes applications.

Imagine installing a database.

Without Helm, you might need multiple YAML files:

```text
mongodb-deployment.yaml
mongodb-service.yaml
mongodb-secret.yaml
mongodb-pvc.yaml
```

Helm can package these resources into one reusable chart.

## 23.2 What is a Helm Chart?

A Chart is a package containing Kubernetes templates and configuration.

Typical structure:

```text
my-chart/
|
|--- Chart.yaml
|
|--- values.yaml
|
|--- charts/
|
|--- templates/
|     |
|     |--- deployment.yaml
|     |--- service.yaml
|     |--- ingress.yaml
|     |--- secret.yaml
|
|--- .helmignore
```

## 23.3 Chart.yaml

Contains chart metadata.

```yaml
apiVersion: v2

name: django-app

description: Django Kubernetes application

type: application

version: 0.1.0

appVersion: "1.0.0"
```

## 23.4 values.yaml

Contains configurable values.

```yaml
replicaCount: 2

image:
  repository: myusername/django-app
  tag: "v1"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8000
```

## 23.5 Deployment template

File:

```text
templates/deployment.yaml
```

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ .Release.Name }}-django

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app: django

  template:
    metadata:
      labels:
        app: django

    spec:
      containers:
        - name: django

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - containerPort: 8000
```

Helm replaces template expressions with configured values.

## 23.6 Important Helm commands

Check Helm version:

```powershell
helm version
```

Create a chart:

```powershell
helm create django-app
```

List installed releases:

```powershell
helm list -A
```

Install a chart:

```powershell
helm install django-release ./django-app -n backend --create-namespace
```

Upgrade a release:

```powershell
helm upgrade django-release ./django-app -n backend
```

Override values:

```powershell
helm upgrade django-release ./django-app `
  -n backend `
  --set replicaCount=3
```

Uninstall:

```powershell
helm uninstall django-release -n backend
```

View chart values:

```powershell
helm show values ./django-app
```

Render templates without installing:

```powershell
helm template django-release ./django-app
```

## 23.7 What is a Helm release?

A release is an installed instance of a Helm chart.

You can install the same chart multiple times with different release names and values.

For example:

```powershell
helm install django-dev ./django-app -n development

helm install django-prod ./django-app -n production
```

---

# SECTION 24: KUSTOMIZE

## 24.1 What is Kustomize?

Kustomize customizes Kubernetes YAML files without requiring a template engine.

It helps maintain common configuration and environment-specific differences.

For example, your application might have:

- Development environment.
- Testing environment.
- Production environment.

The application is the same, but the number of replicas, image tags and configuration may differ.

## 24.2 Kustomize directory structure

```text
kubernetes/
|
|--- base/
|     |
|     |--- deployment.yaml
|     |--- service.yaml
|     |--- kustomization.yaml
|
|--- overlays/
      |
      |--- development/
      |     |
      |     |--- kustomization.yaml
      |
      |--- production/
            |
            |--- kustomization.yaml
```

## 24.3 Base deployment

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: django

spec:
  replicas: 1

  selector:
    matchLabels:
      app: django

  template:
    metadata:
      labels:
        app: django

    spec:
      containers:
        - name: django
          image: django-app:v1
          ports:
            - containerPort: 8000
```

## 24.4 Base Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: django-service

spec:
  selector:
    app: django

  ports:
    - port: 8000
      targetPort: 8000
```

## 24.5 Base kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

## 24.6 Production overlay

File:

```text
overlays/production/kustomization.yaml
```

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

replicas:
  - name: django
    count: 3

images:
  - name: django-app
    newName: myusername/django-app
    newTag: v2
```

## 24.7 Kustomize commands

View generated YAML:

```powershell
kubectl kustomize overlays/production
```

Apply:

```powershell
kubectl apply -k overlays/production
```

Delete:

```powershell
kubectl delete -k overlays/production
```

## 24.8 Helm versus Kustomize

| Helm | Kustomize |
|---|---|
| Uses templates and values | Uses base YAML and overlays |
| Packages applications as charts | Customizes existing Kubernetes resources |
| Supports releases | Does not manage Helm-style releases |
| Useful for distributing applications | Useful for environment-specific configuration |

You can use both tools in one project.

---

# SECTION 25: HORIZONTAL POD AUTOSCALER (HPA)

## 25.1 What is HPA?

HPA means Horizontal Pod Autoscaler.

It automatically adjusts the number of Pod replicas according to configured metrics.

For example:

- Normal traffic: 2 Pods.
- Higher traffic: 4 Pods.
- Very high traffic: 6 Pods.

HPA changes the desired replica count of a scalable workload such as a Deployment.

## 25.2 Important HPA metrics

Common metrics include:

- CPU utilization.
- Memory utilization.
- Custom application metrics.
- External metrics.

For CPU and memory resource metrics, the cluster needs an appropriate metrics API provider, commonly metrics-server.

## 25.3 Configure resource requests first

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: django-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: django

  template:
    metadata:
      labels:
        app: django

    spec:
      containers:
        - name: django
          image: django-app:v1

          resources:
            requests:
              cpu: 100m
              memory: 128Mi

            limits:
              cpu: 500m
              memory: 512Mi
```

CPU request:

```text
100m = 0.1 CPU core
```

Memory request:

```text
128Mi = 128 mebibytes
```

## 25.4 Create HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: django-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: django-deployment

  minReplicas: 2
  maxReplicas: 6

  metrics:
    - type: Resource

      resource:
        name: cpu

        target:
          type: Utilization
          averageUtilization: 70
```

This aims to maintain average CPU utilization around 70% of the relevant resource requests.

## 25.5 Apply and inspect

```powershell
kubectl apply -f django-hpa.yaml
```

Check:

```powershell
kubectl get hpa
```

Detailed information:

```powershell
kubectl describe hpa django-hpa
```

View resource metrics:

```powershell
kubectl top pods
kubectl top nodes
```

If metrics are unavailable, check metrics-server installation and configuration.

IMPORTANT:

HPA cannot create more physical CPU or memory.

Your cluster must have enough resources to schedule additional Pods.

---

# SECTION 26: PODDISRUPTIONBUDGET (PDB)

## 26.1 What is PDB?

PodDisruptionBudget controls how many Pods of an application may be voluntarily disrupted at a given time.

It helps maintain application availability during certain maintenance activities.

For example, you have four Django replicas.

You may want at least three available during a voluntary node drain.

## 26.2 Create PDB

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: django-pdb

spec:
  minAvailable: 3

  selector:
    matchLabels:
      app: django
```

This requires at least three selected Pods to remain available during supported voluntary disruptions.

Alternatively:

```yaml
spec:
  maxUnavailable: 1

  selector:
    matchLabels:
      app: django
```

Do not specify both `minAvailable` and `maxUnavailable`.

## 26.3 Important PDB concepts

| Field | Meaning |
|---|---|
| minAvailable | Minimum number or percentage that must remain available |
| maxUnavailable | Maximum number or percentage that may be unavailable |
| selector | Identifies the Pods covered by the budget |

A PDB does not prevent every type of Pod failure.

It does not guarantee availability during hardware failures, crashes or all involuntary disruptions.

It is especially useful for voluntary disruptions such as certain node maintenance operations.

---

# SECTION 27: TLS AND CERTIFICATES

## 27.1 What is a certificate?

A TLS certificate helps establish the identity of a server.

It contains information such as:

- The domain name.
- The certificate issuer.
- Validity dates.
- Public key information.
- Digital signature.

## 27.2 Private key and public key

TLS uses public-key cryptography as part of establishing secure connections.

The private key must remain protected.

Never commit private keys into public source repositories.

## 27.3 TLS termination

TLS termination means decrypting incoming HTTPS traffic at a proxy or load balancer.

Example:

```text
Browser
   |
   | HTTPS
   v
Ingress Controller
   |
   | HTTP inside cluster
   v
Backend Service
```

This protects the browser-to-Ingress connection, but the internal connection is HTTP.

For stronger protection, use TLS between internal components too, where appropriate.

## 27.4 Certificate renewal

Certificates expire.

You must monitor their expiry and renew them before they become invalid.

cert-manager can automate certificate issuance and renewal when configured with an appropriate issuer.

---

# SECTION 28: MONITORING

## 28.1 What is monitoring?

Monitoring means collecting and examining information about the health and performance of your cluster and applications.

You should monitor:

- CPU utilization.
- Memory utilization.
- Disk utilization.
- Network traffic.
- Request latency.
- Error rates.
- Pod restarts.
- Application availability.

## 28.2 Metrics Server

Metrics Server provides resource usage metrics used by tools such as:

```powershell
kubectl top nodes
kubectl top pods
```

It is also commonly used by HPA for CPU and memory metrics.

Metrics Server is not a complete historical monitoring platform.

## 28.3 Prometheus

Prometheus collects and stores time-series metrics.

It can scrape metrics endpoints from applications and infrastructure components.

Example metrics:

```text
http_requests_total
http_request_duration_seconds
process_cpu_seconds_total
```

Applications need to expose suitable metrics endpoints or use appropriate exporters.

Official website:

https://prometheus.io/

## 28.4 Grafana

Grafana visualizes metrics through dashboards.

Example dashboard information:

- CPU usage per Pod.
- Memory usage per node.
- HTTP requests per second.
- HTTP 500 errors.
- API response times.
- Database performance.

Official website:

https://grafana.com/

## 28.5 Monitoring architecture

```text
Applications
     |
     v
Metrics Endpoints
     |
     v
Prometheus
     |
     v
Grafana
     |
     v
Dashboards and Alerts
```

## 28.6 Useful commands

```powershell
kubectl top nodes

kubectl top pods -A

kubectl get pods -A

kubectl describe node NODE_NAME

kubectl get events -A
```

---

# SECTION 29: LOGGING

## 29.1 What is logging?

Logging records events that happen inside applications and infrastructure.

Examples:

- User login.
- Failed authentication.
- Database connection failure.
- HTTP 500 error.
- Application startup.
- Pod termination.

## 29.2 View Pod logs

```powershell
kubectl logs POD_NAME
```

Follow logs:

```powershell
kubectl logs -f POD_NAME
```

View logs from a specific container:

```powershell
kubectl logs POD_NAME -c CONTAINER_NAME
```

View logs from the previous crashed container:

```powershell
kubectl logs POD_NAME --previous
```

View logs for a Deployment:

```powershell
kubectl logs deployment/django-deployment
```

## 29.3 Why centralize logs?

A Pod may disappear or be replaced.

If you only depend on its local container logs, investigating old failures becomes difficult.

Centralized logging collects logs from multiple Pods and nodes.

Popular logging technologies include:

- Loki
- Fluent Bit
- Elasticsearch
- OpenSearch
- Fluentd

## 29.4 Logging architecture

```text
Django Pods
Apache Pods
Database Pods
     |
     v
Log Collector
     |
     v
Central Log Storage
     |
     v
Log Dashboard
```

Do not log passwords, access tokens, private keys or unnecessary personal data.

---

# SECTION 30: BACKUPS AND RECOVERY

## 30.1 Why do backups matter?

Kubernetes does not automatically guarantee that your application data is backed up.

You must protect:

- Database data.
- Uploaded files.
- Persistent volumes.
- Application configuration.
- Important Secrets.
- Kubernetes manifests.
- Certificate and encryption key material.

## 30.2 Database backups

For PostgreSQL, a logical backup can be created using `pg_dump`.

Example:

```powershell
pg_dump -U postgres -d mydatabase -F c -f backup.dump
```

Restore:

```powershell
pg_restore -U postgres -d mydatabase backup.dump
```

Run these commands from an environment that has the PostgreSQL client installed and can connect to the database.

## 30.3 Persistent volume backups

Depending on your storage provider, backups may use:

- Volume snapshots.
- Storage-level backups.
- CSI snapshots.
- Backup applications.
- File-level backup tools.

## 30.4 Kubernetes configuration backups

Keep your YAML manifests and deployment configuration in version control.

Do not assume that backing up YAML alone protects database contents.

## 30.5 Important backup principles

1. Automate backups.
2. Store backups outside the original failure domain.
3. Protect backups with access control and encryption.
4. Define retention periods.
5. Monitor backup jobs.
6. Test restoration regularly.
7. Document recovery procedures.

A backup that has never been restored in a test is not a proven recovery strategy.

## 30.6 Recovery testing

Practise:

- Restoring a database.
- Recreating a Deployment.
- Recreating Services.
- Restoring persistent files.
- Reapplying configuration.
- Verifying that the application works after restoration.

---

# SECTION 31: CI/CD

## 31.1 What is CI/CD?

CI/CD automates the process of building, testing, packaging and deploying applications.

CI means Continuous Integration.

CD can mean Continuous Delivery or Continuous Deployment.

A typical workflow:

```text
Developer pushes code
        |
        v
Git repository
        |
        v
Automated tests
        |
        v
Build Docker image
        |
        v
Scan Docker image
        |
        v
Push image to registry
        |
        v
Update Kubernetes Deployment
        |
        v
Check rollout
```

## 31.2 Important pipeline stages

### Stage 1: Checkout

Retrieve source code from the repository.

### Stage 2: Testing

Run automated tests.

Examples:

```powershell
python manage.py test
```

For React:

```powershell
npm test
```

The exact commands depend on your project.

### Stage 3: Build image

```powershell
docker build -t myusername/django-app:v2 .
```

### Stage 4: Scan image

Use a container image security scanner to check for known vulnerabilities.

### Stage 5: Push image

```powershell
docker push myusername/django-app:v2
```

### Stage 6: Deploy

```powershell
kubectl set image deployment/django-deployment `
  django=myusername/django-app:v2
```

### Stage 7: Verify

```powershell
kubectl rollout status deployment/django-deployment
```

## 31.3 Popular CI/CD tools

- GitHub Actions
- GitLab CI/CD
- Jenkins
- Azure DevOps
- Argo CD
- Flux

## 31.4 Important deployment practices

- Use versioned image tags.
- Avoid relying on the `latest` tag.
- Scan images.
- Store credentials securely.
- Use separate development and production environments.
- Require approval for sensitive production deployments.
- Verify deployments after updates.
- Have a rollback strategy.

---

# SECTION 32: CLUSTER UPGRADES

## 32.1 What is a Kubernetes upgrade?

A cluster upgrade means moving the Kubernetes control plane and nodes to newer supported versions.

Example:

```text
Old Kubernetes version
        |
        v
New Kubernetes version
```

Upgrades can improve:

- Security.
- Performance.
- Stability.
- Compatibility.
- Features.

## 32.2 What should you check before upgrading?

1. Current Kubernetes version.
2. Target version.
3. Supported upgrade path.
4. API versions used by applications.
5. Ingress Controller compatibility.
6. CNI compatibility.
7. CSI/storage compatibility.
8. Helm chart compatibility.
9. Backup availability.
10. Application readiness.

## 32.3 Check version

```powershell
kubectl version
```

Check nodes:

```powershell
kubectl get nodes
```

## 32.4 Check deprecated APIs

Inspect your manifests and installed controllers for API versions that are no longer supported by your target Kubernetes release.

Use the official Kubernetes release documentation.

## 32.5 Important upgrade principle

Do not upgrade a production cluster without a tested recovery plan.

For managed Kubernetes services, follow the cloud provider's upgrade procedure.

For Docker Desktop, Kubernetes version management is tied to Docker Desktop's supported configuration.

---

# SECTION 33: HEALTH CHECKS AND PROBES

## 33.1 What is a Kubernetes probe?

A probe allows Kubernetes to check the condition of a container.

Three important probes:

| Probe | Purpose |
|---|---|
| Liveness | Determines whether a container should be restarted |
| Readiness | Determines whether a Pod should receive normal Service traffic |
| Startup | Gives slow-starting applications time to initialize |

## 33.2 Liveness probe

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health/
    port: 8000

  initialDelaySeconds: 20
  periodSeconds: 10
```

If the liveness probe repeatedly fails, Kubernetes may restart the container.

## 33.3 Readiness probe

```yaml
readinessProbe:
  httpGet:
    path: /ready/
    port: 8000

  initialDelaySeconds: 5
  periodSeconds: 5
```

If readiness fails, the Pod is normally removed from the ready endpoints used for Service traffic.

## 33.4 Startup probe

```yaml
startupProbe:
  httpGet:
    path: /health/
    port: 8000

  failureThreshold: 30
  periodSeconds: 10
```

This allows a slow-starting application more time to become healthy.

## 33.5 Important difference

A liveness probe failure can trigger a container restart.

A readiness probe failure does not normally restart the container.

A startup probe protects slow-starting applications from premature liveness checks.

Your application must actually implement the health endpoints you configure.

---

# SECTION 34: RESOURCE REQUESTS AND LIMITS

## 34.1 What are resource requests?

Requests tell Kubernetes how much CPU and memory a container needs for scheduling purposes.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

## 34.2 What are resource limits?

Limits define resource usage ceilings.

```yaml
resources:
  limits:
    cpu: 500m
    memory: 512Mi
```

## 34.3 CPU units

Examples:

```text
1000m = 1 CPU core
500m  = 0.5 CPU core
100m  = 0.1 CPU core
```

## 34.4 Memory units

Examples:

```text
128Mi
256Mi
512Mi
1Gi
```

## 34.5 Why are they important?

They help:

- Prevent one application from consuming all available resources.
- Improve scheduling.
- Support HPA calculations.
- Make capacity planning easier.

Memory limits can cause a container to be terminated if it exceeds its allowed memory.

CPU limits generally cause CPU throttling rather than an immediate container restart.

---

# SECTION 35: KUBERNETES SECURITY BEST PRACTICES

Important practices:

## 35.1 Use least privilege

Give each workload only the permissions it requires.

Use RBAC.

## 35.2 Avoid privileged containers

Do not use privileged mode unless there is a specific and justified requirement.

## 35.3 Use non-root containers

Where possible, run applications as non-root users.

Example:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
```

The image must support the configured user.

## 35.4 Use read-only root filesystem

Where supported by the application:

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

The application may need writable mounted volumes for temporary files or runtime data.

## 35.5 Protect Secrets

- Restrict Secret access.
- Enable appropriate encryption at rest.
- Avoid storing credentials in source control.
- Rotate credentials.
- Use external secret-management systems when appropriate.

## 35.6 Restrict network traffic

Use NetworkPolicies where supported.

## 35.7 Scan images

Use tools that detect:

- Vulnerable operating system packages.
- Vulnerable libraries.
- Known image vulnerabilities.
- Misconfigurations.

## 35.8 Keep software updated

Update:

- Kubernetes.
- Container images.
- Apache.
- Django.
- React dependencies.
- Database versions.
- Ingress or Gateway controllers.

## 35.9 Avoid exposing databases

Do not expose PostgreSQL, MongoDB or Redis publicly without a strong and justified security design.

Keep databases on internal Services wherever possible.

---

# SECTION 36: RECOMMENDED PROJECT STRUCTURE

For a React + Django + Apache Kubernetes deployment:

```text
my-project/
|
|--- frontend/
|     |
|     |--- Dockerfile
|     |--- package.json
|     |--- src/
|
|--- backend/
|     |
|     |--- Dockerfile
|     |--- requirements.txt
|     |--- manage.py
|
|--- apache/
|     |
|     |--- Dockerfile
|     |--- httpd.conf
|
|--- kubernetes/
      |
      |--- namespaces/
      |     |
      |     |--- frontend.yaml
      |     |--- backend.yaml
      |     |--- edge.yaml
      |
      |--- frontend/
      |     |
      |     |--- deployment.yaml
      |     |--- service.yaml
      |
      |--- backend/
      |     |
      |     |--- deployment.yaml
      |     |--- service.yaml
      |     |--- configmap.yaml
      |     |--- secret.yaml
      |
      |--- apache/
      |     |
      |     |--- deployment.yaml
      |     |--- service.yaml
      |     |--- configmap.yaml
      |
      |--- ingress/
      |     |
      |     |--- ingress.yaml
      |     |--- tls-secret.yaml
      |
      |--- security/
      |     |
      |     |--- service-account.yaml
      |     |--- role.yaml
      |     |--- rolebinding.yaml
      |     |--- network-policy.yaml
      |
      |--- autoscaling/
      |     |
      |     |--- hpa.yaml
      |     |--- pdb.yaml
      |
      |--- kustomization.yaml
```

This is an organizational example. You can adapt it as the project grows.

---

# SECTION 37: PRACTICAL REACT + DJANGO + APACHE ARCHITECTURE

This section brings the concepts together.

Assume:

- React serves the frontend.
- Django provides the API.
- Apache serves as the entry point and reverse proxy.
- Kubernetes runs all applications.
- Services provide stable internal networking.

## 37.1 Architecture

```text
                  USER
                    |
                    v
               example.com
                    |
                    v
             APACHE SERVICE
                    |
                    v
              APACHE PODS
                    |
          +---------+---------+
          |                   |
          v                   v
    REACT SERVICE        DJANGO SERVICE
          |                   |
          v                   v
     REACT PODS           DJANGO PODS
                              |
                              v
                       POSTGRES SERVICE
                              |
                              v
                        POSTGRES PODS
```

In this example, Apache serves as the external application entry point.

An Ingress Controller could optionally be placed in front of Apache if you need cluster-level external routing.

## 37.2 Apache configuration using Service names

Assume:

```text
Apache namespace: edge
React namespace: frontend
Django namespace: backend
```

Apache can reach React using:

```text
http://react-service.frontend.svc.cluster.local:80
```

Apache can reach Django using:

```text
http://django-service.backend.svc.cluster.local:8000
```

Example Apache configuration:

```apache
ServerName example.com

ProxyRequests Off
ProxyPreserveHost On

# Django API
ProxyPass /api/ http://django-service.backend.svc.cluster.local:8000/api/
ProxyPassReverse /api/ http://django-service.backend.svc.cluster.local:8000/api/

# React frontend
ProxyPass / http://react-service.frontend.svc.cluster.local:80/
ProxyPassReverse / http://react-service.frontend.svc.cluster.local:80/
```

If Django expects `/api/` to be removed or transformed, configure the proxy path and Django URL routing accordingly.

The frontend and backend must agree on their API URL structure.

## 37.3 React Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: react-service
  namespace: frontend

spec:
  type: ClusterIP

  selector:
    app: react

  ports:
    - port: 80
      targetPort: 80
```

## 37.4 Django Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: django-service
  namespace: backend

spec:
  type: ClusterIP

  selector:
    app: django

  ports:
    - port: 8000
      targetPort: 8000
```

## 37.5 Apache Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: apache-service
  namespace: edge

spec:
  type: NodePort

  selector:
    app: apache

  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
```

This example uses NodePort for learning.

For real production access, choose an appropriate external entry point, such as a supported LoadBalancer, Ingress Controller or Gateway implementation.

On Docker Desktop, do not assume the NodePort is directly reachable from the Internet.

## 37.6 Important Django configuration

Your Django application must allow the correct hostname.

Example:

```python
ALLOWED_HOSTS = [
    "example.com",
]
```

Configure trusted origins where required for CSRF protection:

```python
CSRF_TRUSTED_ORIGINS = [
    "https://example.com",
]
```

If Apache terminates HTTPS and communicates with Django using HTTP, configure Django's proxy/HTTPS handling carefully.

For example, `SECURE_PROXY_SSL_HEADER` should only be configured when the proxy is trusted and overwrites the relevant header rather than accepting arbitrary client-supplied values.

Also configure secure cookies and HTTPS redirects appropriately.

---

# SECTION 38: IMPORTANT KUBECTL COMMANDS

## Pods

```powershell
kubectl get pods

kubectl get pods -A

kubectl describe pod POD_NAME

kubectl logs POD_NAME

kubectl logs -f POD_NAME

kubectl exec -it POD_NAME -- sh

kubectl delete pod POD_NAME
```

## Deployments

```powershell
kubectl get deployments

kubectl describe deployment DEPLOYMENT_NAME

kubectl rollout status deployment/DEPLOYMENT_NAME

kubectl rollout history deployment/DEPLOYMENT_NAME

kubectl rollout undo deployment/DEPLOYMENT_NAME

kubectl scale deployment DEPLOYMENT_NAME --replicas=3
```

## Services

```powershell
kubectl get services

kubectl get svc -A

kubectl describe service SERVICE_NAME

kubectl get endpointslices
```

## Ingress

```powershell
kubectl get ingress -A

kubectl describe ingress INGRESS_NAME

kubectl get ingressclass

kubectl get pods -A
```

## Namespaces

```powershell
kubectl get namespaces

kubectl create namespace NAME

kubectl delete namespace NAME

kubectl get all -n NAME
```

## ConfigMaps and Secrets

```powershell
kubectl get configmaps -A

kubectl get secrets -A

kubectl describe configmap CONFIGMAP_NAME

kubectl describe secret SECRET_NAME
```

Avoid printing Secret contents into terminals or logs unnecessarily.

## RBAC

```powershell
kubectl get roles -A

kubectl get rolebindings -A

kubectl get clusterroles

kubectl get clusterrolebindings

kubectl auth can-i get pods -n backend
```

## NetworkPolicies

```powershell
kubectl get networkpolicies -A

kubectl describe networkpolicy POLICY_NAME -n NAMESPACE
```

## HPA and PDB

```powershell
kubectl get hpa -A

kubectl describe hpa HPA_NAME -n NAMESPACE

kubectl get pdb -A
```

## Resources

```powershell
kubectl top nodes

kubectl top pods -A

kubectl get events -A
```

## Apply YAML

```powershell
kubectl apply -f deployment.yaml

kubectl apply -f ./kubernetes/

kubectl delete -f deployment.yaml
```

---

# SECTION 39: TROUBLESHOOTING

## 39.1 Pod is not starting

Check:

```powershell
kubectl get pods -A
```

Describe:

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
```

Look for:

- ImagePullBackOff
- ErrImagePull
- CrashLoopBackOff
- Pending
- FailedMount
- Insufficient CPU
- Insufficient memory

## 39.2 Service cannot reach a Pod

Check Service:

```powershell
kubectl get svc -n NAMESPACE
```

Check labels:

```powershell
kubectl get pods --show-labels -n NAMESPACE
```

Check EndpointSlices:

```powershell
kubectl get endpointslices -n NAMESPACE
```

A Service selector must match the labels on the intended Pods.

## 39.3 Apache cannot reach Django

Check:

1. Is Django Pod running?
2. Is Django Service created?
3. Does the Service selector match Django Pods?
4. Is the correct Service port used?
5. Is Django listening on the expected interface and port?
6. Are Apache and Django in the correct namespaces?
7. Is DNS working?
8. Is a NetworkPolicy blocking traffic?

Test from an Apache Pod:

```powershell
kubectl exec -it APACHE_POD_NAME -n edge -- sh
```

Then, if curl is available:

```sh
curl -v http://django-service.backend.svc.cluster.local:8000/
```

## 39.4 Ingress does not work

Check:

```powershell
kubectl get ingress -A

kubectl get ingressclass

kubectl get pods -A

kubectl describe ingress INGRESS_NAME -n NAMESPACE
```

Investigate:

- Is an Ingress Controller installed?
- Does the IngressClass match the controller?
- Does the backend Service exist in the same namespace?
- Is the Service port correct?
- Are ready Pod endpoints available?
- Does DNS point to the correct external entry point?
- Is the firewall allowing traffic?
- Is the TLS Secret correct?

## 39.5 HPA does not scale

Check:

```powershell
kubectl get hpa

kubectl describe hpa HPA_NAME

kubectl top pods
```

Possible causes:

- Metrics Server is missing.
- Metrics are unavailable.
- Resource requests are missing.
- Cluster capacity is insufficient.
- The application is not experiencing the expected load.

## 39.6 NetworkPolicy blocks application traffic

Check:

```powershell
kubectl get networkpolicies -A
```

Verify:

- Pod selectors.
- Namespace selectors.
- Ports.
- Ingress rules.
- Egress rules.
- DNS access.
- CNI NetworkPolicy support.

---

# SECTION 40: FINAL REVISION

## Main concepts

| Concept | What it does |
|---|---|
| Dockerfile | Defines how to build an image |
| Docker Image | Packages an application |
| Container | Runs an image |
| Pod | Smallest deployable Kubernetes unit |
| Deployment | Manages replicated Pods |
| Service | Provides a stable network endpoint |
| Namespace | Separates resources logically |
| DNS | Resolves Service names |
| Apache | Web server and reverse proxy |
| Ingress | Defines HTTP/HTTPS routing rules |
| Ingress Controller | Implements Ingress routing |
| Gateway API | Modern, extensible Kubernetes traffic-routing API |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| PV | Represents persistent storage |
| PVC | Requests persistent storage |
| RBAC | Controls Kubernetes permissions |
| ServiceAccount | Provides workload identity |
| NetworkPolicy | Controls Pod network traffic |
| Helm | Packages Kubernetes applications |
| Kustomize | Customizes Kubernetes YAML |
| HPA | Adjusts Pod replicas based on metrics |
| PDB | Limits certain voluntary disruptions |
| TLS | Protects network communication |
| Monitoring | Measures application and cluster health |
| Logging | Records application and platform events |
| Backups | Protect data against loss |
| CI/CD | Automates building, testing and deployment |
| Cluster upgrades | Updates Kubernetes and its components |

## Recommended learning order

Do not try to learn every concept simultaneously.

Follow this order:

1. Dockerfile and Docker images.
2. Pods and Deployments.
3. Services and Service DNS.
4. Namespaces.
5. Apache installation and configuration.
6. Apache Virtual Hosts.
7. Apache reverse proxy.
8. ConfigMaps and Secrets.
9. Ingress and Ingress Controllers.
10. TLS and certificates.
11. RBAC and ServiceAccounts.
12. NetworkPolicies.
13. Persistent storage.
14. Helm.
15. Kustomize.
16. Health checks and resource requests.
17. HPA and PDB.
18. Monitoring and logging.
19. Backups and recovery.
20. CI/CD.
21. Cluster upgrades.

## Official documentation

Kubernetes:

https://kubernetes.io/docs/

Kubernetes Services:

https://kubernetes.io/docs/concepts/services-networking/service/

Kubernetes Ingress:

https://kubernetes.io/docs/concepts/services-networking/ingress/

Kubernetes Gateway API:

https://kubernetes.io/docs/concepts/services-networking/gateway/

Kubernetes RBAC:

https://kubernetes.io/docs/reference/access-authn-authz/rbac/

Kubernetes ServiceAccounts:

https://kubernetes.io/docs/concepts/security/service-accounts/

Kubernetes NetworkPolicies:

https://kubernetes.io/docs/concepts/services-networking/network-policies/

Kubernetes HPA:

https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

Kubernetes PDB:

https://kubernetes.io/docs/tasks/run-application/configure-pdb/

Helm:

https://helm.sh/docs/

Kustomize:

https://kubectl.docs.kubernetes.io/references/kustomize/

Apache:

https://httpd.apache.org/docs/2.4/

Prometheus:

https://prometheus.io/docs/

Grafana:

https://grafana.com/docs/

cert-manager:

https://cert-manager.io/docs/

---

END OF DOCUMENT