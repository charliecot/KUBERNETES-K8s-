# Kubernetes Administration and Application Deployment Guide

## A Practical Guide to Deploying and Managing Applications in Kubernetes

**Learning environment:** Windows 11 + Docker Desktop Kubernetes  
**Example application:** React frontend + Django backend + MongoDB database  
**Optional web server/reverse proxy:** Apache HTTP Server  
**Example domain:** `nzeggecharles.org`

---

# PART 1: UNDERSTANDING THE KUBERNETES APPLICATION ARCHITECTURE

## 1. What is Kubernetes?

Kubernetes is a container orchestration platform. It helps you deploy, manage, scale, and maintain containerized applications.

Suppose you have developed an application containing:

- React frontend
- Django backend
- MongoDB database

You could run these components manually using Docker. However, as the application grows, you may need to:

- Restart containers when they crash.
- Run multiple backend instances.
- Distribute requests between instances.
- Expose your application to users.
- Store sensitive configuration securely.
- Monitor application performance.
- Restrict communication between application components.

Kubernetes provides resources and mechanisms to handle these responsibilities.

## 2. Basic architecture

A typical architecture for your application could look like this:

```text
                         INTERNET
                            |
                            |
                       DOMAIN NAME
                   nzeggecharles.org
                            |
                            |
                   PUBLIC IP ADDRESS
                            |
                            |
                    ENTRY POINT
                Ingress Controller
                            |
                 ---------------------
                 |                   |
                 |                   |
             React Service       Django Service
                 |                   |
                 |                   |
            React Pods          Django Pods
                                     |
                                     |
                                MongoDB Service
                                     |
                                     |
                                MongoDB Pod
                                     |
                                     |
                              Persistent Volume
```

The entry point receives incoming HTTP/HTTPS requests and directs them to the appropriate Kubernetes Service.

For example:

```text
https://nzeggecharles.org/
```

Goes to React.

```text
https://nzeggecharles.org/api/
```

Goes to Django.

MongoDB normally remains internal to the cluster. You should not expose its database port publicly without a specific, carefully secured requirement.

## 3. Important Kubernetes resources

| Resource | Purpose |
|---|---|
| Pod | Runs one or more containers |
| Deployment | Manages replicated Pods |
| ReplicaSet | Maintains the desired number of Pods |
| Service | Provides a stable network endpoint for Pods |
| Namespace | Organizes resources into separate logical environments |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| PersistentVolume | Represents storage resources |
| PersistentVolumeClaim | Requests storage |
| Ingress | Defines HTTP/HTTPS routing rules |
| ServiceAccount | Provides an identity for a Pod |
| Role | Defines namespace-level permissions |
| RoleBinding | Assigns permissions to identities |
| NetworkPolicy | Controls Pod network communication |
| HorizontalPodAutoscaler | Automatically adjusts Pod replicas |
| PodDisruptionBudget | Limits voluntary Pod disruptions |

---

# PART 2: KUBERNETES ENTRY POINTS

## 4. What is an entry point?

An entry point is the component through which external clients access your application.

For example, when someone visits:

```text
https://nzeggecharles.org
```

Their request must reach a component capable of accepting the connection and directing it to the correct application.

Possible entry points include:

1. Ingress Controller
2. Gateway API implementation
3. Apache HTTP Server
4. NGINX reverse proxy
5. LoadBalancer Service
6. NodePort Service

These options are not all equivalent. Some are Kubernetes networking resources, while others are actual servers or networking implementations.

## 5. What is Ingress?

Ingress is a Kubernetes API resource that defines HTTP and HTTPS routing rules.

It can specify:

- Which domain name should be handled.
- Which URL path should be matched.
- Which Kubernetes Service should receive the request.
- Which TLS Secret contains the certificate.

Example:

```text
nzeggecharles.org/       -> React Service
nzeggecharles.org/api/   -> Django Service
```

Important:

**Ingress is not itself a web server or reverse proxy.**

It defines routing rules. An Ingress Controller implements those rules.

## 6. What is an Ingress Controller?

An Ingress Controller is a running application that watches Kubernetes Ingress resources and configures network routing accordingly.

Examples of controller implementations include:

- Traefik
- NGINX-based controllers
- Envoy-based implementations
- HAProxy-based controllers

You need a compatible controller installed before ordinary Ingress resources can route traffic.

The controller typically:

1. Watches the Kubernetes API.
2. Detects Ingress resources.
3. Reads their routing rules.
4. Configures its proxy.
5. Receives incoming HTTP/HTTPS requests.
6. Forwards requests to the selected Kubernetes Services.

### Ingress versus Ingress Controller

| Ingress | Ingress Controller |
|---|---|
| Kubernetes configuration resource | Actual running application |
| Defines routing rules | Implements routing rules |
| Contains host and path information | Receives and forwards traffic |
| Does not independently proxy requests | Performs proxying |

## 7. Example Ingress configuration

Assume you have these Kubernetes Services:

```text
frontend-service:80
backend-service:8000
```

Create a file called:

```text
application-ingress.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress
  namespace: production

spec:
  ingressClassName: traefik

  rules:
    - host: nzeggecharles.org

      http:
        paths:
          - path: /api
            pathType: Prefix

            backend:
              service:
                name: backend-service
                port:
                  number: 8000

          - path: /
            pathType: Prefix

            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Apply it:

```bash
kubectl apply -f application-ingress.yaml
```

Check it:

```bash
kubectl get ingress -n production
```

Describe it:

```bash
kubectl describe ingress application-ingress -n production
```

### Understanding the configuration

`apiVersion` identifies the Kubernetes API version.

`kind` identifies the resource type.

`metadata.name` gives the Ingress its name.

`metadata.namespace` identifies the namespace containing the resource.

`ingressClassName` tells Kubernetes which Ingress Controller should handle it.

`rules` contains routing rules.

`host` identifies the domain.

`path` identifies the URL path to match.

`pathType` defines how Kubernetes interprets the path.

`backend.service.name` identifies the destination Service.

`backend.service.port.number` identifies the destination Service port.

### Understanding pathType

There are three important path types:

| Type | Meaning |
|---|---|
| Exact | Matches the complete path |
| Prefix | Matches a URL path prefix |
| ImplementationSpecific | Matching behavior depends on the controller |

For example:

```yaml
path: /api
pathType: Prefix
```

This can match:

```text
/api
/api/users
/api/products
/api/orders/10
```

## 8. Ingress routing and Django URL paths

One important issue is that Ingress does not automatically remove URL prefixes.

For example, if the client requests:

```text
/api/users/
```

Django may receive:

```text
/api/users/
```

This is appropriate if your Django application uses `/api/` as its URL prefix.

However, if you want the proxy to remove `/api` before forwarding the request, you need a controller-specific rewrite configuration.

Do not assume every Ingress Controller supports the same annotations.

## 9. Ingress versus Gateway API

Gateway API is a newer Kubernetes networking API designed to provide more expressive traffic management.

Important Gateway API resources include:

| Resource | Purpose |
|---|---|
| GatewayClass | Identifies a Gateway implementation |
| Gateway | Defines a network entry point |
| HTTPRoute | Defines HTTP routing rules |
| GRPCRoute | Defines gRPC routing rules |
| ReferenceGrant | Allows certain cross-namespace references |

Ingress is simpler for basic HTTP routing.

Gateway API provides more advanced traffic management, including more structured separation between infrastructure administrators and application developers.

For learning, understand Ingress first, then study Gateway API.

---

# PART 3: USING APACHE INSIDE KUBERNETES

## 10. What is Apache HTTP Server?

Apache HTTP Server is a web server that can also operate as a reverse proxy.

It can:

- Serve static HTML files.
- Serve React production build files.
- Forward requests to Django.
- Handle HTTP requests.
- Handle HTTPS when configured with TLS.
- Apply access restrictions.
- Add or modify HTTP headers.

Apache can run inside a Kubernetes Pod like any other containerized application.

## 11. Apache as a frontend web server

Suppose you build your React application:

```bash
npm run build
```

This generates static files, commonly in a directory such as:

```text
dist/
```

Apache can serve those files.

Example Dockerfile:

```dockerfile
FROM httpd:2.4

COPY dist/ /usr/local/apache2/htdocs/

EXPOSE 80
```

Build the image:

```bash
docker build -t my-react-apache:v1 .
```

This image contains Apache and your React production files.

## 12. Apache as a reverse proxy

Apache can also forward requests to Django.

For example:

```text
Browser
   |
   |
Apache
   |
   |---- /       -> React files
   |
   |---- /api/   -> Django Service
```

Enable the required Apache modules in your Apache configuration:

```apache
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
```

Example VirtualHost:

```apache
<VirtualHost *:80>

    ServerName nzeggecharles.org

    ProxyPreserveHost On

    # Django routes must appear before the catch-all frontend route.
    ProxyPass /api/ http://backend-service:8000/api/
    ProxyPassReverse /api/ http://backend-service:8000/api/

    # Serve the React application.
    DocumentRoot "/usr/local/apache2/htdocs"

    <Directory "/usr/local/apache2/htdocs">
        Require all granted
        AllowOverride None
    </Directory>

    # React client-side routing fallback.
    FallbackResource /index.html

</VirtualHost>
```

This configuration assumes the Django application uses `/api/` routes and Apache has the React files available locally.

For React applications using client-side routing, the fallback helps requests such as `/dashboard` return `index.html`.

## 13. How Apache communicates with Kubernetes Services

Suppose Apache is deployed in the `production` namespace.

Your backend Service is named:

```text
backend-service
```

Your frontend Service is named:

```text
frontend-service
```

Within the same namespace, Apache can communicate using:

```text
http://backend-service:8000
```

And:

```text
http://frontend-service:80
```

For a Service in another namespace, use:

```text
http://backend-service.backend.svc.cluster.local:8000
```

The general DNS format is:

```text
SERVICE_NAME.NAMESPACE.svc.cluster.local
```

Kubernetes DNS makes it possible for Pods to communicate using Service names instead of changing Pod IP addresses.

## 14. Apache versus Ingress Controller

| Apache | Ingress Controller |
|---|---|
| General-purpose web server | Kubernetes traffic-routing implementation |
| Serves static files | Usually routes traffic to Services |
| Can act as reverse proxy | Implements Kubernetes routing rules |
| Can run outside Kubernetes | Normally runs inside or integrates with the cluster |
| Configured using Apache configuration | Configured through Kubernetes networking resources |

### Should you use Apache or Ingress?

For a Kubernetes application, a good starting architecture is:

```text
Internet
   |
   |
Ingress Controller
   |
   |----------------------|
   |                      |
   |                      |
Frontend Service      Backend Service
   |                      |
   |                      |
React Pods            Django Pods
                          |
                          |
                     MongoDB Service
```

You can also deploy Apache as a separate application component if you specifically need its static-file serving or reverse-proxy capabilities.

Avoid placing multiple unnecessary reverse proxies in front of one another. Every additional proxy introduces configuration, troubleshooting, and security responsibilities.

---

# PART 4: RBAC — ROLE-BASED ACCESS CONTROL

## 15. What is RBAC?

RBAC means Role-Based Access Control.

It controls what users and application identities are allowed to do inside a Kubernetes cluster.

For example:

- A developer can view Pods.
- A deployment administrator can create and update Deployments.
- A database administrator can manage database resources.
- A monitoring application can read metrics-related resources.

RBAC answers:

**Who is allowed to perform which action on which Kubernetes resource?**

## 16. Main RBAC resources

| Resource | Purpose |
|---|---|
| Role | Defines permissions inside one namespace |
| RoleBinding | Assigns a Role or ClusterRole to an identity |
| ClusterRole | Defines cluster-wide or reusable permissions |
| ClusterRoleBinding | Assigns a ClusterRole across the cluster |

### Role

A Role defines permitted actions.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: production

rules:
  - apiGroups: [""]

    resources:
      - pods

    verbs:
      - get
      - list
      - watch
```

This Role permits reading Pods in the `production` namespace.

### Understanding apiGroups

Kubernetes API resources are organized into API groups.

For core resources such as Pods and Services, the API group is an empty string:

```yaml
apiGroups: [""]
```

For Deployments:

```yaml
apiGroups: ["apps"]
```

For Ingress:

```yaml
apiGroups: ["networking.k8s.io"]
```

### Understanding verbs

Common RBAC verbs include:

| Verb | Meaning |
|---|---|
| get | Read one resource |
| list | List resources |
| watch | Watch for changes |
| create | Create resources |
| update | Update existing resources |
| patch | Apply partial updates |
| delete | Delete resources |
| deletecollection | Delete multiple resources |

## 17. RoleBinding

A Role alone does not grant permissions to anyone.

You must bind it to a user, group, or ServiceAccount.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: pod-reader-binding
  namespace: production

subjects:
  - kind: User
    name: developer@example.com
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply both files:

```bash
kubectl apply -f pod-reader-role.yaml

kubectl apply -f pod-reader-binding.yaml
```

This example assumes your cluster's authentication mechanism identifies the user as `developer@example.com`.

Kubernetes does not create ordinary user accounts using a `User` resource.

## 18. ClusterRole and ClusterRoleBinding

A ClusterRole defines permissions that can apply across the cluster.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: node-reader

rules:
  - apiGroups: [""]

    resources:
      - nodes

    verbs:
      - get
      - list
      - watch
```

A ClusterRoleBinding can grant this permission across the cluster:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding

metadata:
  name: node-reader-binding

subjects:
  - kind: User
    name: developer@example.com
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

## 19. Useful RBAC commands

List Roles:

```bash
kubectl get roles -n production
```

List RoleBindings:

```bash
kubectl get rolebindings -n production
```

List ClusterRoles:

```bash
kubectl get clusterroles
```

List ClusterRoleBindings:

```bash
kubectl get clusterrolebindings
```

Check whether an identity can perform an action:

```bash
kubectl auth can-i get pods -n production
```

Check whether an identity can delete Deployments:

```bash
kubectl auth can-i delete deployments -n production
```

Check permissions as another identity, if your current authentication allows impersonation:

```bash
kubectl auth can-i get pods \
  --as=developer@example.com \
  -n production
```

Always follow the principle of least privilege: grant only the permissions needed.

---

# PART 5: SERVICEACCOUNTS

## 20. What is a ServiceAccount?

A ServiceAccount provides an identity for an application running inside Kubernetes.

Imagine a Django management application that needs to read certain Kubernetes resources.

Instead of giving it administrator credentials, you can create a dedicated ServiceAccount and grant it limited permissions.

ServiceAccounts are commonly used by:

- Applications communicating with the Kubernetes API.
- Controllers.
- Monitoring systems.
- Automation tools.
- Kubernetes Jobs and CronJobs.

## 21. Create a ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: application-account
  namespace: production
```

Apply:

```bash
kubectl apply -f service-account.yaml
```

View ServiceAccounts:

```bash
kubectl get serviceaccounts -n production
```

## 22. Assign a ServiceAccount to a Pod

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: application-pod
  namespace: production

spec:
  serviceAccountName: application-account

  containers:
    - name: application
      image: nginx:stable
      ports:
        - containerPort: 80
```

The important configuration is:

```yaml
serviceAccountName: application-account
```

It tells Kubernetes which ServiceAccount identity the Pod should use.

## 23. Automounting ServiceAccount credentials

Kubernetes can provide ServiceAccount credentials to Pods so applications can authenticate to the Kubernetes API.

You can disable automatic mounting when the application does not need API access:

```yaml
spec:
  automountServiceAccountToken: false
```

This is a useful security practice for ordinary application Pods.

Modern Kubernetes uses short-lived, projected ServiceAccount tokens in common configurations. Avoid manually creating long-lived ServiceAccount token Secrets unless you have a specific compatibility requirement.

---

# PART 6: NETWORKPOLICIES

## 24. What is a NetworkPolicy?

A NetworkPolicy controls network communication involving selected Pods.

By default, Pods can generally communicate with one another unless network policies restrict that communication.

Imagine your architecture:

```text
React Pods
    |
    |
Django Pods
    |
    |
MongoDB Pods
```

You may want:

- Users to access React.
- React to access Django.
- Django to access MongoDB.
- React not to communicate directly with MongoDB.
- External clients not to access MongoDB.

NetworkPolicy helps enforce these communication rules.

Important: NetworkPolicies require a network plugin that supports policy enforcement. Creating a NetworkPolicy does not guarantee enforcement if the installed networking implementation does not support it.

## 25. NetworkPolicy basics

A NetworkPolicy can control:

- Ingress: incoming traffic to selected Pods.
- Egress: outgoing traffic from selected Pods.

Example: allow Django Pods to receive traffic only from React Pods.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-frontend-to-backend
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: django

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: react

      ports:
        - protocol: TCP
          port: 8000
```

### Explanation

`podSelector` identifies the Pods protected by the policy.

Here:

```yaml
app: django
```

means the policy applies to Django Pods.

`policyTypes` tells Kubernetes which traffic direction is controlled.

`Ingress` means incoming traffic.

`from` identifies allowed sources.

`ports` specifies the allowed destination port.

## 26. Allow Django to access MongoDB

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-django-to-mongodb
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: mongodb

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: django

      ports:
        - protocol: TCP
          port: 27017
```

This permits incoming TCP traffic to MongoDB Pods on port `27017` from Django Pods in the same namespace.

## 27. Default-deny policy

A default-deny ingress policy blocks incoming connections to all Pods in the namespace unless another policy permits them.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-ingress
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

Be careful: applying a default-deny policy can break DNS, monitoring, application communication, and other dependencies if you do not add the necessary allow policies.

NetworkPolicy rules are additive. An allowed connection can be permitted by any applicable policy.

---

# PART 7: HELM

## 28. What is Helm?

Helm is a package manager for Kubernetes.

You can think of Helm as a tool that helps you install and manage applications in Kubernetes using reusable configuration packages called Charts.

Without Helm, you might need to manage many YAML files manually.

For example, installing a monitoring stack may require:

- Deployments
- Services
- ConfigMaps
- ServiceAccounts
- RBAC resources
- PersistentVolumeClaims
- Additional configuration

Helm packages these resources into a Chart.

## 29. Important Helm terminology

| Term | Meaning |
|---|---|
| Chart | A package containing Kubernetes application templates |
| Release | An installed instance of a Chart |
| Repository | A location containing Charts |
| values.yaml | Default configuration values |
| Template | A Kubernetes manifest template |
| Revision | A particular revision of a Release |

## 30. Helm commands

Check Helm:

```bash
helm version
```

Add a repository:

```bash
helm repo add example-repo https://example.com/charts
```

Update repository information:

```bash
helm repo update
```

Search for Charts:

```bash
helm search repo nginx
```

Install a Chart:

```bash
helm install my-release example-repo/example-chart
```

List Releases:

```bash
helm list -A
```

Upgrade a Release:

```bash
helm upgrade my-release example-repo/example-chart
```

Uninstall:

```bash
helm uninstall my-release
```

Show Chart values:

```bash
helm show values example-repo/example-chart
```

## 31. Helm values.yaml

A Chart often contains a `values.yaml` file.

It allows you to customize the application without editing all the underlying Kubernetes manifests.

Example:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: stable

service:
  type: ClusterIP
  port: 80
```

The Chart templates use these values to generate Kubernetes resources.

For example, `replicaCount: 2` may configure a Deployment to run two Pods.

## 32. Create your own Helm Chart

```bash
helm create my-application
```

Typical structure:

```text
my-application/
│
├── Chart.yaml
│
├── values.yaml
│
├── charts/
│
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    └── _helpers.tpl
```

### Important files

`Chart.yaml` contains Chart metadata.

`values.yaml` contains default configuration values.

`templates/` contains Kubernetes YAML templates.

`charts/` can contain dependent Charts.

`_helpers.tpl` contains reusable template definitions.

Helm is especially useful when you deploy the same application into development, testing, and production environments with different configurations.

---

# PART 8: KUSTOMIZE

## 33. What is Kustomize?

Kustomize is a Kubernetes configuration management tool.

It allows you to customize Kubernetes YAML files without using a template language.

For example, you may have one application configuration but want:

- One replica in development.
- Two replicas in testing.
- Five replicas in production.

Kustomize allows you to maintain a shared base configuration and environment-specific changes.

Kustomize is integrated into `kubectl`.

## 34. Kustomize directory structure

Example:

```text
kubernetes/
│
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
│
└── overlays/
    │
    ├── development/
    │   └── kustomization.yaml
    │
    └── production/
        ├── kustomization.yaml
        └── replica-patch.yaml
```

## 35. Base configuration

`base/deployment.yaml`:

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
          image: my-django:v1
          ports:
            - containerPort: 8000
```

`base/service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  selector:
    app: django

  ports:
    - port: 8000
      targetPort: 8000

  type: ClusterIP
```

`base/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
```

## 36. Production overlay

`overlays/production/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - path: replica-patch.yaml
```

`overlays/production/replica-patch.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: django

spec:
  replicas: 3
```

Preview the final configuration:

```bash
kubectl kustomize overlays/production
```

Apply it:

```bash
kubectl apply -k overlays/production
```

### Helm versus Kustomize

| Helm | Kustomize |
|---|---|
| Uses Charts | Uses base and overlays |
| Uses templates | Uses patches and transformations |
| Supports release management | Does not manage Helm-style releases |
| Good for packaging reusable applications | Good for customizing existing YAML |
| Has its own CLI | Integrated into kubectl |

You can use either tool, or use both when your deployment workflow requires them.

---

# PART 9: HORIZONTAL POD AUTOSCALER (HPA)

## 37. What is HPA?

HPA stands for Horizontal Pod Autoscaler.

It automatically increases or decreases the number of Pod replicas based on observed metrics.

Imagine your Django application normally needs two Pods.

During a period of heavy traffic, CPU usage increases.

HPA can increase the number of Django Pods to handle the additional load.

When demand decreases, it can reduce the number of Pods.

```text
Low traffic:
Django Pod 1
Django Pod 2

High traffic:
Django Pod 1
Django Pod 2
Django Pod 3
Django Pod 4
Django Pod 5
```

HPA changes the number of Pods, not the size of the containers.

## 38. Requirements for CPU-based HPA

For CPU-based autoscaling, you generally need:

1. A Deployment with resource requests.
2. A Metrics API provider, commonly Metrics Server.
3. An HPA resource.

Example container resources:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi
```

`100m` means 0.1 CPU core.

CPU requests are particularly important because HPA calculates CPU utilization relative to requested CPU.

## 39. HPA YAML example

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: django-hpa
  namespace: production

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: django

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

This configuration targets an average CPU utilization of 70% of the requested CPU.

It permits between two and six Django Pods.

## 40. HPA commands

```bash
kubectl get hpa -n production
```

Describe:

```bash
kubectl describe hpa django-hpa -n production
```

Watch the Pods:

```bash
kubectl get pods -n production -w
```

Check metrics:

```bash
kubectl top pods -n production
```

On Docker Desktop, verify that the required metrics provider is installed and working before expecting HPA to scale based on CPU.

HPA is not a substitute for setting sensible CPU and memory requests and limits.

---

# PART 10: POD DISRUPTION BUDGET (PDB)

## 41. What is PDB?

PDB stands for Pod Disruption Budget.

It helps maintain application availability during certain voluntary disruptions.

Examples include:

- Draining a node for maintenance.
- Upgrading a cluster.
- Moving workloads away from a node.

Suppose your Django Deployment has four replicas.

You want at least three to remain available during voluntary disruptions.

A PDB can express this requirement.

## 42. PDB example

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: django-pdb
  namespace: production

spec:
  minAvailable: 3

  selector:
    matchLabels:
      app: django
```

This means Kubernetes should preserve at least three available matching Pods during supported voluntary disruptions.

You can also specify:

```yaml
maxUnavailable: 1
```

This allows at most one matching Pod to be unavailable due to a voluntary disruption at a time.

Use either `minAvailable` or `maxUnavailable` in a PDB, not both.

## 43. PDB limitations

A PDB does not guarantee that your application will never experience downtime.

It does not prevent every possible disruption.

For example, it does not stop:

- Hardware failures.
- Unexpected Pod crashes.
- Application bugs.
- Every involuntary disruption.

A PDB is most useful when combined with:

- Multiple replicas.
- Readiness probes.
- Proper resource allocation.
- Application-level fault tolerance.

---

# PART 11: TLS AND CERTIFICATES

## 44. What is TLS?

TLS stands for Transport Layer Security.

It protects communication between a client and a server.

For example:

```text
http://nzeggecharles.org
```

does not provide TLS encryption.

Whereas:

```text
https://nzeggecharles.org
```

uses HTTPS, which normally runs HTTP over TLS.

TLS helps provide:

- Confidentiality.
- Integrity.
- Server authentication.

## 45. What is a certificate?

A TLS certificate is a digital document that associates a public key with an identity, such as a domain name.

A certificate commonly contains:

- Domain or subject information.
- Public key.
- Issuer information.
- Validity period.
- Digital signature from the issuing authority.

The server also has a corresponding private key.

The private key must remain protected.

## 46. TLS in Kubernetes

Kubernetes can store TLS certificate information in a Secret.

Example:

```bash
kubectl create secret tls application-tls \
  --cert=fullchain.pem \
  --key=privkey.pem \
  -n production
```

This creates a Secret containing the certificate and private key.

Check it:

```bash
kubectl get secrets -n production
```

Inspect its metadata:

```bash
kubectl describe secret application-tls -n production
```

Do not print private key contents into public logs or commit them to Git.

## 47. Ingress TLS example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress
  namespace: production

spec:
  ingressClassName: traefik

  tls:
    - hosts:
        - nzeggecharles.org

      secretName: application-tls

  rules:
    - host: nzeggecharles.org

      http:
        paths:
          - path: /api
            pathType: Prefix

            backend:
              service:
                name: backend-service
                port:
                  number: 8000

          - path: /
            pathType: Prefix

            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

The Ingress Controller must support TLS termination and have access to the Secret.

## 48. Certificate automation

Manually renewing certificates can become difficult.

Cert-manager is a Kubernetes certificate-management project that can automate certificate issuance and renewal through supported certificate authorities and issuers.

Important concepts:

| Concept | Meaning |
|---|---|
| Issuer | Certificate issuer scoped to a namespace |
| ClusterIssuer | Certificate issuer available cluster-wide |
| Certificate | Describes a certificate request |
| CertificateRequest | Represents a request for a certificate |
| Secret | Stores the resulting certificate and key |

For a public domain, certificate issuance also depends on DNS and successful validation by the certificate authority.

For local Docker Desktop testing, you can use a locally trusted development certificate, but it is not equivalent to a publicly trusted production certificate.

---

# PART 12: MONITORING

## 49. What is monitoring?

Monitoring is the process of observing the health and performance of your applications and infrastructure.

It helps answer questions such as:

- Is my Django application running?
- How much CPU is it consuming?
- How much memory is it using?
- How many HTTP requests are being received?
- Are requests failing?
- Is MongoDB consuming too much memory?
- Are Pods restarting frequently?

## 50. Important monitoring metrics

| Metric | Meaning |
|---|---|
| CPU usage | Processor resources consumed |
| Memory usage | RAM consumed |
| Pod restarts | Number of container restarts |
| Request count | Number of incoming requests |
| Error rate | Percentage of failed requests |
| Request latency | Time taken to process requests |
| Disk usage | Storage consumption |
| Network traffic | Incoming and outgoing data |

## 51. Prometheus

Prometheus is a monitoring and metrics collection system.

It collects metrics from configured targets and stores time-series data.

For example:

```text
Prometheus
    |
    |---- Django metrics endpoint
    |
    |---- Node metrics exporter
    |
    |---- Kubernetes metrics targets
    |
    |---- MongoDB exporter
```

Prometheus can collect metrics at regular intervals.

Applications commonly expose metrics through HTTP endpoints.

Example:

```text
/metrics
```

This endpoint may expose information about:

- Request count.
- Request duration.
- Error count.
- Application performance.

## 52. Grafana

Grafana is a visualization and dashboard platform.

It can use Prometheus as a data source.

Example:

```text
Prometheus -> Grafana -> Dashboard
```

A Grafana dashboard can display:

- CPU usage.
- Memory usage.
- Pod status.
- Application latency.
- HTTP request rate.
- Error rate.

Prometheus collects metrics; Grafana visualizes them.

They are complementary tools.

## 53. Basic monitoring commands

Check Nodes:

```bash
kubectl get nodes
```

Check Pods:

```bash
kubectl get pods -A
```

Check CPU and memory:

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

Check Pod details:

```bash
kubectl describe pod POD_NAME -n production
```

Check events:

```bash
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

---

# PART 13: LOGGING

## 54. What is logging?

Logging is the process of recording events that happen inside an application or infrastructure component.

For example, Django may record:

```text
User authenticated successfully
Request received
Database connection failed
Internal server error
```

Logs help you understand what happened before or during an error.

## 55. Kubernetes logging

Kubernetes does not automatically provide a complete long-term centralized logging system for every application.

Containers normally write logs to standard output and standard error.

You can inspect them using:

```bash
kubectl logs POD_NAME -n production
```

For a Deployment:

```bash
kubectl logs deployment/django -n production
```

Follow logs continuously:

```bash
kubectl logs -f deployment/django -n production
```

If a Pod has multiple containers:

```bash
kubectl logs POD_NAME -c CONTAINER_NAME -n production
```

View logs from a previous crashed container:

```bash
kubectl logs POD_NAME --previous -n production
```

## 56. Centralized logging

For a larger environment, you may want logs collected from different Pods and stored in one place.

A typical architecture:

```text
React Pods
Django Pods
MongoDB Pods
Apache Pods
       |
       |
Log Collector
       |
       |
Central Log Storage
       |
       |
Log Search and Dashboard
```

Common technologies include:

- Fluent Bit
- Fluentd
- Grafana Loki
- OpenSearch

For example, Fluent Bit can collect container logs and forward them to a central logging backend.

Grafana can be used to explore logs stored in Loki.

Remember: logs can contain sensitive information. Avoid recording passwords, private keys, access tokens, or unnecessary personal data.

---

# PART 14: BACKUPS AND DATA PERSISTENCE

## 57. Why are backups important?

Kubernetes can restart Pods, replace failed containers, and reschedule workloads.

However, restarting a Pod does not automatically guarantee that application data is safely backed up.

Consider MongoDB:

```text
MongoDB Pod
    |
    |
PersistentVolumeClaim
    |
    |
PersistentVolume
    |
    |
Storage
```

Persistent storage helps data survive Pod replacement, depending on the storage implementation.

But persistent storage is not the same as a backup.

If the underlying storage is corrupted or deleted, the data may still be lost.

## 58. PersistentVolume and PersistentVolumeClaim

A PersistentVolume (PV) represents a storage resource.

A PersistentVolumeClaim (PVC) requests storage.

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: mongodb-data
  namespace: production

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

A Deployment or StatefulSet can mount the claim into a container.

Example:

```yaml
volumeMounts:
  - name: mongodb-storage
    mountPath: /data/db

volumes:
  - name: mongodb-storage

    persistentVolumeClaim:
      claimName: mongodb-data
```

For MongoDB, use a suitable StatefulSet and storage configuration when designing a production deployment.

## 59. MongoDB backups

A common MongoDB logical backup tool is `mongodump`.

Example:

```bash
mongodump \
  --host mongodb-service \
  --port 27017 \
  --out /backup/mongodb
```

Restore:

```bash
mongorestore \
  --host mongodb-service \
  --port 27017 \
  /backup/mongodb
```

These are illustrative commands. In a real deployment, configure authentication, backup storage, and database consistency appropriately.

A production backup strategy should consider:

- Scheduled backups.
- Backup retention.
- Encryption.
- Off-cluster storage.
- Restore testing.
- Recovery time objectives.
- Recovery point objectives.

## 60. Important backup distinction

| Technology | Main responsibility |
|---|---|
| PersistentVolume | Provides persistent storage |
| PersistentVolumeClaim | Requests storage |
| StorageClass | Defines storage provisioning behavior |
| Database backup | Protects database contents |
| Snapshot | Captures a storage state when supported |
| Off-site backup | Protects against local storage or infrastructure loss |

A backup is useful only if you can restore it successfully.

Test restoration regularly.

---

# PART 15: CI/CD

## 61. What is CI/CD?

CI/CD describes automated software building, testing, and delivery processes.

CI means Continuous Integration.

CD can mean Continuous Delivery or Continuous Deployment, depending on the workflow.

A simple workflow:

```text
Developer writes code
        |
        |
Pushes code to Git
        |
        |
CI pipeline starts
        |
        |
Run automated tests
        |
        |
Build Docker image
        |
        |
Push image to registry
        |
        |
Deploy to Kubernetes
        |
        |
Application becomes available
```

## 62. CI/CD stages

### Stage 1: Source code

Your application code is stored in Git.

Examples:

- GitHub
- GitLab
- Bitbucket

### Stage 2: Automated testing

The pipeline runs tests.

For Django:

```bash
python manage.py test
```

For React:

```bash
npm test
```

The actual command depends on your project's configured testing scripts.

### Stage 3: Build Docker image

Example:

```bash
docker build -t my-django:v1 .
```

### Stage 4: Push image to registry

Example:

```bash
docker push myregistry/my-django:v1
```

A registry stores container images.

Examples include:

- Docker Hub
- GitHub Container Registry
- GitLab Container Registry
- Private container registries

### Stage 5: Deploy to Kubernetes

Example:

```bash
kubectl set image deployment/django \
  django=myregistry/my-django:v1 \
  -n production
```

Check rollout:

```bash
kubectl rollout status deployment/django -n production
```

## 63. CI/CD tools

| Tool | Purpose |
|---|---|
| GitHub Actions | Automates workflows in GitHub |
| GitLab CI/CD | Automates GitLab pipelines |
| Jenkins | Automation server |
| Argo CD | GitOps-based Kubernetes delivery |
| Flux | GitOps-based continuous delivery |

### What is GitOps?

GitOps is a deployment approach where Git contains the desired application configuration.

A GitOps controller watches the repository and reconciles the Kubernetes cluster to match the desired configuration.

For example:

```text
Git Repository
      |
      |
   Argo CD
      |
      |
Kubernetes Cluster
```

Instead of manually running deployment commands for every change, the controller applies approved configuration changes from Git.

Never commit passwords, private keys, or unencrypted production Secrets to a public repository.

---

# PART 16: CLUSTER UPGRADES

## 64. What is a Kubernetes cluster upgrade?

Kubernetes releases new versions containing improvements, bug fixes, security updates, and sometimes API changes.

A cluster upgrade moves its components to a newer supported version.

Examples of components that may need upgrading include:

- Control plane
- Worker nodes
- Kubelet
- Kube-proxy, where used
- Container runtime
- Networking components
- Add-ons

## 65. Important upgrade considerations

Before upgrading:

1. Read the release notes.
2. Check version compatibility.
3. Check deprecated and removed APIs.
4. Back up important data.
5. Back up important cluster configuration.
6. Verify storage compatibility.
7. Plan a maintenance window.
8. Test in a non-production environment.

## 66. Check Kubernetes version

```bash
kubectl version
```

Check Nodes:

```bash
kubectl get nodes
```

Check component images:

```bash
kubectl get pods -n kube-system
```

Check API resources:

```bash
kubectl api-resources
```

## 67. Upgrade caution for Docker Desktop

Docker Desktop manages its Kubernetes environment.

You should not treat its internal control-plane container like a manually managed production cluster.

For Docker Desktop:

- Use Docker Desktop's supported Kubernetes configuration and upgrade workflow.
- Check the Kubernetes version offered by your installed Docker Desktop release.
- Back up important workloads and data first.
- Recheck application compatibility after an upgrade.

For production clusters, use the upgrade procedures supported by the platform managing that cluster.

---

# PART 17: HEALTH CHECKS AND PROBES

## 68. What are Kubernetes probes?

Probes allow Kubernetes to check the health and readiness of containers.

There are three important probes:

1. Liveness probe.
2. Readiness probe.
3. Startup probe.

### Liveness probe

Checks whether the application is still functioning.

If a liveness probe repeatedly fails, Kubernetes can restart the container.

### Readiness probe

Checks whether the application is ready to receive traffic.

A container that is not ready is normally removed from the Service's ready endpoints.

### Startup probe

Allows slow-starting applications time to initialize before liveness and readiness checks take effect.

## 69. Probe example

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: django
  namespace: production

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
          image: my-django:v1

          ports:
            - containerPort: 8000

          startupProbe:
            httpGet:
              path: /health/
              port: 8000

            periodSeconds: 10
            failureThreshold: 30

          readinessProbe:
            httpGet:
              path: /health/
              port: 8000

            periodSeconds: 5
            failureThreshold: 3

          livenessProbe:
            httpGet:
              path: /health/
              port: 8000

            periodSeconds: 10
            failureThreshold: 3
```

Your Django application must actually implement the `/health/` endpoint.

A readiness check should indicate whether the application can serve requests.

A liveness check should detect whether the application is unhealthy enough to require a restart.

Do not make a liveness check depend on every external service. For example, a temporary MongoDB outage should not necessarily cause every Django Pod to restart repeatedly.

---

# PART 18: RESOURCE REQUESTS AND LIMITS

## 70. What are resource requests?

A request describes the amount of CPU or memory Kubernetes should use when scheduling a container.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

This requests:

- 0.1 CPU core.
- 128 MiB of memory.

## 71. What are resource limits?

Limits define the maximum CPU and memory resources a container can use under the configured resource constraints.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi
```

This means:

- CPU request: 100 millicores.
- CPU limit: 500 millicores.
- Memory request: 128 MiB.
- Memory limit: 512 MiB.

CPU usage can be throttled when a container reaches its CPU limit.

A container that exceeds its memory limit may be terminated with an out-of-memory condition.

Check:

```bash
kubectl describe pod POD_NAME -n production
```

---

# PART 19: CONFIGMAPS AND SECRETS

## 72. ConfigMap

A ConfigMap stores non-sensitive configuration.

Examples:

- Application environment.
- Debug mode.
- Database host.
- Database port.
- Feature flags.

Example:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: django-config
  namespace: production

data:
  DEBUG: "False"
  DATABASE_HOST: "mongodb-service"
  DATABASE_PORT: "27017"
```

## 73. Secret

A Secret stores sensitive configuration, such as:

- Database passwords.
- API credentials.
- Private certificates.
- Authentication tokens.

Example:

```bash
kubectl create secret generic django-secret \
  --from-literal=DATABASE_PASSWORD='replace-with-a-strong-password' \
  -n production
```

Reference it in a Pod:

```yaml
env:
  - name: DATABASE_PASSWORD

    valueFrom:
      secretKeyRef:
        name: django-secret
        key: DATABASE_PASSWORD
```

Important: Kubernetes Secrets are not automatically encrypted just because they are stored as Secrets. Configure encryption at rest, restrict RBAC permissions, and protect backups and access to the API server.

---

# PART 20: A PRACTICAL PROJECT STRUCTURE

## 74. Organizing your Kubernetes files

For your React + Django + MongoDB application, you can organize the project like this:

```text
my-application/
│
├── frontend/
│   ├── Dockerfile
│   └── React source code
│
├── backend/
│   ├── Dockerfile
│   └── Django source code
│
├── apache/
│   ├── Dockerfile
│   └── httpd.conf
│
└── kubernetes/
    │
    ├── namespaces/
    │   └── production.yaml
    │
    ├── frontend/
    │   ├── deployment.yaml
    │   └── service.yaml
    │
    ├── backend/
    │   ├── deployment.yaml
    │   └── service.yaml
    │
    ├── database/
    │   ├── statefulset.yaml
    │   ├── service.yaml
    │   └── pvc.yaml
    │
    ├── networking/
    │   ├── ingress.yaml
    │   └── network-policy.yaml
    │
    ├── security/
    │   ├── service-account.yaml
    │   ├── role.yaml
    │   └── role-binding.yaml
    │
    ├── autoscaling/
    │   ├── hpa.yaml
    │   └── pdb.yaml
    │
    └── monitoring/
        └── monitoring-config.yaml
```

This is an example organization. You do not have to use every directory for every project.

## 75. Suggested deployment order

A practical order is:

1. Create the namespace.
2. Create ConfigMaps and Secrets.
3. Configure persistent storage.
4. Deploy MongoDB.
5. Create the MongoDB Service.
6. Deploy Django.
7. Create the Django Service.
8. Deploy React.
9. Create the React Service.
10. Deploy Apache if your architecture requires it.
11. Install and configure the Ingress Controller.
12. Create Ingress routing rules.
13. Configure TLS.
14. Configure NetworkPolicies.
15. Configure RBAC and ServiceAccounts.
16. Add resource requests and limits.
17. Configure probes.
18. Configure HPA and PDB where appropriate.
19. Configure monitoring and logging.
20. Establish and test backups.

Some infrastructure components, such as an Ingress Controller, must be installed before the Ingress resources can be used.

---

# PART 21: IMPORTANT KUBECTL COMMANDS

## 76. Cluster information

```bash
kubectl cluster-info

kubectl get nodes

kubectl describe node desktop-control-plane

kubectl version
```

## 77. Pods

```bash
kubectl get pods

kubectl get pods -A

kubectl get pods -n production

kubectl describe pod POD_NAME -n production

kubectl logs POD_NAME -n production

kubectl logs -f POD_NAME -n production

kubectl delete pod POD_NAME -n production
```

## 78. Deployments

```bash
kubectl get deployments -A

kubectl describe deployment django -n production

kubectl scale deployment django --replicas=3 -n production

kubectl rollout status deployment/django -n production

kubectl rollout history deployment/django -n production

kubectl rollout undo deployment/django -n production
```

## 79. Services

```bash
kubectl get services -A

kubectl describe service backend-service -n production

kubectl get endpointslices -n production
```

## 80. Ingress

```bash
kubectl get ingress -A

kubectl describe ingress application-ingress -n production

kubectl get ingressclasses
```

## 81. Configuration

```bash
kubectl get configmaps -n production

kubectl get secrets -n production

kubectl describe configmap django-config -n production

kubectl describe secret django-secret -n production
```

## 82. Networking

```bash
kubectl get networkpolicies -A

kubectl describe networkpolicy allow-django-to-mongodb -n production
```

## 83. Security

```bash
kubectl get serviceaccounts -A

kubectl get roles -A

kubectl get rolebindings -A

kubectl get clusterroles

kubectl get clusterrolebindings
```

## 84. Autoscaling and availability

```bash
kubectl get hpa -A

kubectl get pdb -A

kubectl top nodes

kubectl top pods -A
```

---

# PART 22: IMPORTANT DOCKER DESKTOP LIMITATIONS

## 85. Docker Desktop Kubernetes is a learning environment

Docker Desktop provides a convenient Kubernetes environment for learning and testing.

However, it is not the same as a production cluster running on dedicated infrastructure.

For example:

- Kubernetes nodes run inside Docker Desktop's managed environment.
- Node IP addresses may not be directly reachable from Windows.
- Pod IP addresses are normally internal to the cluster.
- A LoadBalancer IP does not automatically become a public IP.
- A NodePort does not automatically become accessible from the Internet.
- Persistent storage behavior depends on Docker Desktop's storage implementation.

## 86. Accessing your application locally

For local testing, you can use port forwarding.

Example:

```bash
kubectl port-forward service/frontend-service 8080:80 -n production
```

Then visit:

```text
http://localhost:8080
```

For Django:

```bash
kubectl port-forward service/backend-service 8000:8000 -n production
```

Then visit:

```text
http://localhost:8000
```

These commands keep the port-forwarding session active while the terminal remains open.

For an Ingress Controller, configure a supported local access method and verify which ports it exposes.

## 87. Making an application publicly accessible

For a public deployment, you generally need:

1. A reachable server or cloud load balancer.
2. A public IP address.
3. DNS records pointing to the public endpoint.
4. Firewall rules allowing the necessary traffic.
5. An Ingress Controller or Gateway implementation.
6. TLS certificates.
7. Proper authentication and security controls.
8. Monitoring and backups.

Your domain `nzeggecharles.org` can point to the public endpoint once your hosting infrastructure is configured.

A public IP alone does not make a Docker Desktop Kubernetes Service publicly reachable.

Do not expose Mongo Express, MongoDB, or other administrative interfaces directly to the public Internet without strong security controls.

---

# PART 23: WHAT TO LEARN FIRST

## 88. Recommended learning sequence

Avoid trying to master every Kubernetes feature at once.

Learn them in this order:

### Stage 1: Core Kubernetes

- Pods
- Deployments
- ReplicaSets
- Services
- Namespaces
- ConfigMaps
- Secrets
- PersistentVolumes
- PersistentVolumeClaims

### Stage 2: Networking and application access

- ClusterIP
- NodePort
- LoadBalancer
- DNS
- Ingress
- Ingress Controller
- Apache reverse proxy
- TLS

### Stage 3: Security

- RBAC
- Roles
- RoleBindings
- ClusterRoles
- ServiceAccounts
- NetworkPolicies
- Secrets security

### Stage 4: Application management

- Helm
- Kustomize
- Resource requests and limits
- Liveness probes
- Readiness probes
- Startup probes

### Stage 5: Scaling and availability

- HPA
- PDB
- Replicas
- Rolling updates
- Rollbacks

### Stage 6: Operations

- Prometheus
- Grafana
- Logging
- Backups
- CI/CD
- GitOps
- Cluster upgrades

---

# FINAL SUMMARY

Kubernetes is not simply a tool for running Docker containers. It provides a complete environment for deploying, networking, securing, scaling, and maintaining applications.

The most important distinctions to remember are:

- **Ingress:** Defines HTTP/HTTPS routing rules.
- **Ingress Controller:** Implements those rules and forwards requests.
- **Apache:** Can serve files and act as a reverse proxy.
- **Service:** Provides a stable network address for Pods.
- **RBAC:** Controls who can perform actions in Kubernetes.
- **ServiceAccount:** Gives an application running in a Pod an identity.
- **NetworkPolicy:** Controls communication between Pods.
- **Helm:** Packages and manages Kubernetes applications.
- **Kustomize:** Customizes Kubernetes YAML configurations.
- **HPA:** Automatically changes the number of Pod replicas.
- **PDB:** Helps preserve availability during voluntary disruptions.
- **TLS:** Protects network communication.
- **Prometheus:** Collects metrics.
- **Grafana:** Visualizes metrics and other data.
- **Logging:** Records application and infrastructure events.
- **Backups:** Protect data so it can be recovered.
- **CI/CD:** Automates building, testing, and deployment.
- **Cluster upgrades:** Move Kubernetes infrastructure to supported newer versions.

**My recommended architecture for your learning project:**

Use an Ingress Controller as the Kubernetes entry point, React and Django as separate Deployments, Services for internal communication, and MongoDB with persistent storage. Add Apache only when you have a specific reason to use it as a web server or reverse proxy. Keep the database internal and introduce TLS, RBAC, NetworkPolicies, monitoring, and backups as you progress.