
# KUBERNETES NAMESPACES — COMPLETE GUIDE

## Table of Contents

1. Introduction to Kubernetes Namespaces
2. Why Namespaces Are Important
3. How Namespaces Work
4. Default Kubernetes Namespaces
5. Namespace Scope
6. Creating Namespaces
7. Managing Namespaces
8. Working with Resources Inside Namespaces
9. Specifying Namespaces in YAML
10. Specifying Namespaces from the Command Line
11. Switching the Current Namespace
12. Listing Resources Across Namespaces
13. Resource Naming and Uniqueness
14. Namespace DNS and Service Discovery
15. Communication Between Namespaces
16. Namespace Network Isolation
17. Resource Quotas
18. LimitRanges
19. Service Accounts and Permissions
20. Namespace Labels and Annotations
21. Namespace Lifecycle and Termination
22. Deleting Namespaces
23. Namespace Configuration with YAML
24. Namespaces and Kubernetes Architecture
25. Namespaces in Docker Desktop Kubernetes
26. Practical Project
27. Troubleshooting Commands
28. Common Mistakes
29. Best Practices
30. Quick Command Reference
31. Exercises

---

# 1. Introduction to Kubernetes Namespaces

A Kubernetes Namespace is a mechanism used to divide a Kubernetes cluster into multiple logical environments.

It helps organize Kubernetes resources such as:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- PersistentVolumeClaims
- ServiceAccounts
- Jobs
- CronJobs

Think of a Namespace as a folder inside your Kubernetes cluster.

For example, imagine you have a computer containing different project folders:

    Computer
    |
    +-- Project 1
    |
    +-- Project 2
    |
    +-- Project 3

Kubernetes allows you to organize applications similarly:

    Kubernetes Cluster
    |
    +-- database
    |     |
    |     +-- MongoDB Pod
    |     +-- MongoDB Service
    |
    +-- frontend
    |     |
    |     +-- React Pod
    |     +-- React Service
    |
    +-- backend
    |     |
    |     +-- Django Pod
    |     +-- Django Service
    |
    +-- monitoring
          |
          +-- Monitoring applications

Each namespace provides a logical boundary for organizing resources.

IMPORTANT:

A Namespace does not create another Kubernetes cluster.

All namespaces still belong to the same Kubernetes cluster.

---

# 2. Why Namespaces Are Important

Imagine you have a cluster hosting several applications.

Without namespaces, you might place everything in the default namespace.

As the number of applications increases, management becomes difficult.

Namespaces help solve this problem.

## 2.1 Application organization

You can organize resources according to their responsibilities.

Example:

    database
        MongoDB
        PostgreSQL
        Redis

    frontend
        React
        Vue

    backend
        Django
        FastAPI

    monitoring
        Prometheus
        Grafana

## 2.2 Development, testing and production

Namespaces can also represent different environments.

Example:

    development
        Django development application
        MongoDB development database

    testing
        Django testing application
        MongoDB testing database

    production
        Django production application
        MongoDB production database

This allows you to use similar resource names in different environments.

For example:

    development/mongodb
    testing/mongodb
    production/mongodb

These are three different Deployments, even though they all have the name mongodb.

## 2.3 Resource management

Namespaces allow administrators to apply resource quotas and limits.

For example:

- Development can use a maximum of 2 GB memory.
- Testing can use a maximum of 4 GB memory.
- Production can use a maximum of 8 GB memory.

This helps prevent one environment from consuming all cluster resources.

## 2.4 Access control

You can configure Kubernetes Role-Based Access Control (RBAC) to give different users different permissions in different namespaces.

For example:

- Developer A can manage resources in development.
- Developer B can view resources in testing.
- Administrator can manage all namespaces.

## 2.5 Resource separation

Namespaces allow you to separate resource names and management.

However, they do not automatically provide complete security or network isolation.

We will examine this later.

---

# 3. How Namespaces Work

A Kubernetes cluster contains multiple API resources.

Some resources are namespaced, while others are cluster-scoped.

A namespaced resource belongs to a particular namespace.

Example:

    namespace: database
        deployment: mongodb
        service: mongodb-service
        pod: mongodb-abc123

A cluster-scoped resource belongs to the cluster itself, not an individual namespace.

Example:

    Cluster
       |
       +-- Node
       +-- PersistentVolume
       +-- StorageClass
       +-- Namespace

## Important distinction

A Namespace does not contain a separate Kubernetes control plane.

The Kubernetes API server manages resources across namespaces.

Namespaces mainly provide logical separation and organizational boundaries.

---

# 4. Default Kubernetes Namespaces

Kubernetes normally creates several namespaces when a cluster is initialized.

Run:

    kubectl get namespaces

Or:

    kubectl get ns

You may see:

    NAME              STATUS   AGE
    default           Active   2d
    kube-system       Active   2d
    kube-public       Active   2d
    kube-node-lease   Active   2d

Let's understand each one.

## 4.1 default

This is the default namespace.

When you create a resource without specifying a namespace, Kubernetes normally places it in default.

Example:

    kubectl create deployment nginx --image=nginx

This creates the Deployment in the default namespace, assuming your current context has not been configured to use another namespace.

## 4.2 kube-system

This namespace contains Kubernetes system components.

Examples include:

- CoreDNS
- Kubernetes networking components
- Other cluster system workloads

Check its resources:

    kubectl get pods -n kube-system

## 4.3 kube-public

This namespace is intended for resources that should be publicly readable within the cluster.

It is generally not where you deploy your normal applications.

## 4.4 kube-node-lease

This namespace contains Lease objects associated with Kubernetes nodes.

Kubernetes uses these objects to help track node heartbeats.

A heartbeat helps the control plane determine whether a node is still communicating.

---

# 5. Namespace Scope

Not every Kubernetes resource belongs to a namespace.

There are two important categories.

## 5.1 Namespaced resources

These resources belong to a particular namespace.

Examples:

- Pods
- Deployments
- ReplicaSets
- Services
- ConfigMaps
- Secrets
- Jobs
- CronJobs
- ServiceAccounts
- PersistentVolumeClaims
- Roles
- RoleBindings
- NetworkPolicies
- ResourceQuotas
- LimitRanges

Example:

    database/mongodb

The Deployment mongodb belongs to the database namespace.

## 5.2 Cluster-scoped resources

These resources belong to the entire cluster.

Examples:

- Nodes
- Namespaces
- PersistentVolumes
- StorageClasses
- ClusterRoles
- ClusterRoleBindings
- CustomResourceDefinitions
- Storage-related cluster configuration

For example:

    kubectl get nodes

You do not need to specify a namespace because Nodes are cluster-scoped.

## 5.3 How to check whether a resource is namespaced

Run:

    kubectl api-resources

This displays available API resources.

To display only namespaced resources:

    kubectl api-resources --namespaced=true

To display only cluster-scoped resources:

    kubectl api-resources --namespaced=false

To search for a particular resource:

    kubectl api-resources | findstr deployments

On PowerShell, you can also use:

    kubectl api-resources | Select-String deployments

---

# 6. Creating Namespaces

There are two common ways to create a Namespace.

## 6.1 Using kubectl create

Syntax:

    kubectl create namespace NAMESPACE_NAME

Example:

    kubectl create namespace database

Create additional namespaces:

    kubectl create namespace frontend
    kubectl create namespace backend
    kubectl create namespace monitoring

Verify:

    kubectl get namespaces

## 6.2 Using kubectl apply with YAML

Create a file called:

    database-namespace.yaml

Contents:

    apiVersion: v1
    kind: Namespace

    metadata:
      name: database

Apply it:

    kubectl apply -f database-namespace.yaml

Explanation:

### apiVersion

    apiVersion: v1

Namespace belongs to the Kubernetes core API group.

### kind

    kind: Namespace

This tells Kubernetes which resource you want to create.

### metadata

    metadata:
      name: database

Metadata contains identifying information about the resource.

The name is database.

## 6.3 Difference between create and apply

Create:

    kubectl create namespace database

This creates the resource directly.

If the resource already exists, the command normally returns an error.

Apply:

    kubectl apply -f database-namespace.yaml

This creates or updates the resource based on the YAML configuration.

Apply is commonly used for declarative Kubernetes management.

---

# 7. Managing Namespaces

## 7.1 List all namespaces

    kubectl get namespaces

Short form:

    kubectl get ns

## 7.2 Display detailed information

    kubectl describe namespace database

This displays information such as:

- Namespace name
- Status
- Labels
- Annotations
- Resource quotas
- Limit ranges
- Events

## 7.3 Get a namespace in YAML format

    kubectl get namespace database -o yaml

## 7.4 Get a namespace in JSON format

    kubectl get namespace database -o json

## 7.5 Display only namespace names

    kubectl get namespaces -o name

## 7.6 Watch namespace changes

    kubectl get namespaces --watch

This continuously watches for changes.

Press Ctrl+C to stop watching.

---

# 8. Working with Resources Inside Namespaces

Once a namespace exists, you can create resources inside it.

Example:

    kubectl create namespace database

Create a MongoDB Deployment inside database:

    kubectl create deployment mongodb --image=mongo:4.4.30 -n database

The -n option means --namespace.

List its Pods:

    kubectl get pods -n database

List its Deployments:

    kubectl get deployments -n database

List its Services:

    kubectl get services -n database

## 8.1 Creating a Service in a namespace

Example:

    kubectl expose deployment mongodb \
      --name=mongodb-service \
      --port=27017 \
      --target-port=27017 \
      --type=ClusterIP \
      -n database

This creates a Service inside the database namespace.

Verify:

    kubectl get services -n database

## 8.2 Display all common resources in a namespace

    kubectl get all -n database

IMPORTANT:

The command kubectl get all does not literally display every Kubernetes resource.

It displays a selected collection of common workload and service resources.

For example, it does not necessarily show Secrets, ConfigMaps, PersistentVolumeClaims, or NetworkPolicies.

Check those separately:

    kubectl get configmaps -n database
    kubectl get secrets -n database
    kubectl get pvc -n database
    kubectl get networkpolicies -n database

---

# 9. Specifying Namespaces in YAML

You can specify a namespace directly in the metadata section of a resource.

Example Deployment:

    apiVersion: apps/v1
    kind: Deployment

    metadata:
      name: mongodb
      namespace: database

    spec:
      replicas: 1

      selector:
        matchLabels:
          app: mongodb

      template:
        metadata:
          labels:
            app: mongodb

        spec:
          containers:
            - name: mongodb
              image: mongo:4.4.30

              ports:
                - containerPort: 27017

The important part is:

    metadata:
      name: mongodb
      namespace: database

It tells Kubernetes that the Deployment belongs to database.

## 9.1 What happens if namespace is omitted?

Example:

    metadata:
      name: mongodb

If you apply this manifest without specifying a namespace through the command line, the resource is created in the namespace associated with your current context.

Initially, this is usually default.

---

# 10. Specifying Namespaces from the Command Line

You can specify a namespace without modifying your YAML file.

Example:

    kubectl apply -f mongodb-deployment.yaml -n database

Other examples:

    kubectl get pods -n database

    kubectl describe pod mongodb-abc123 -n database

    kubectl delete deployment mongodb -n database

    kubectl logs mongodb-abc123 -n database

The long form is:

    --namespace=database

Both are valid:

    kubectl get pods -n database

    kubectl get pods --namespace=database

## Which should you use?

Use -n when working interactively because it is shorter.

Use namespace in YAML when you want the resource's intended namespace to be explicit in its configuration file.

Avoid specifying conflicting namespaces in YAML and on the command line.

---

# 11. Switching the Current Namespace

Normally, if you run:

    kubectl get pods

Kubernetes displays resources from the namespace configured in your current context.

You can change that namespace.

## 11.1 Set the current namespace

    kubectl config set-context --current --namespace=database

Now:

    kubectl get pods

will display Pods in database.

You no longer need:

    kubectl get pods -n database

## 11.2 Switch to frontend

    kubectl config set-context --current --namespace=frontend

## 11.3 Switch back to default

    kubectl config set-context --current --namespace=default

## 11.4 Display your current context

    kubectl config current-context

## 11.5 Display the current namespace configuration

    kubectl config view --minify

Look for:

    namespace: database

IMPORTANT:

Changing the namespace does not move existing resources.

It only changes the default namespace used by kubectl for commands that do not specify one.

---

# 12. Listing Resources Across Namespaces

Normally:

    kubectl get pods

Displays Pods in your current namespace.

To display Pods across all namespaces:

    kubectl get pods -A

The long form:

    kubectl get pods --all-namespaces

Other examples:

    kubectl get deployments -A

    kubectl get services -A

    kubectl get configmaps -A

    kubectl get secrets -A

    kubectl get pvc -A

    kubectl get networkpolicies -A

You can also display several resource types together:

    kubectl get pods,services,deployments -A

For a more detailed view:

    kubectl get pods -A -o wide

The wide output includes additional information such as Pod IP addresses and node assignments.

---

# 13. Resource Naming and Uniqueness

A resource name must be unique within its namespace.

However, two resources in different namespaces can have the same name.

Example:

    development:
        deployment/mongodb

    testing:
        deployment/mongodb

    production:
        deployment/mongodb

These are separate Deployments.

Their full identities are effectively:

    development/mongodb
    testing/mongodb
    production/mongodb

This is useful when separating development, testing and production.

---

# 14. Namespace DNS and Service Discovery

This is one of the most important concepts when working with namespaces.

Kubernetes provides internal DNS so applications can discover Services.

Suppose you have:

    Namespace: database

    Service: mongodb-service

Kubernetes gives the Service a DNS name.

The full format is:

    SERVICE_NAME.NAMESPACE.svc.cluster.local

Therefore:

    mongodb-service.database.svc.cluster.local

Let's break it down.

    mongodb-service = Service name

    database = Namespace

    svc = Indicates a Kubernetes Service DNS record

    cluster.local = Default cluster DNS domain

IMPORTANT:

The cluster DNS domain is configurable. cluster.local is the common default.

## 14.1 Accessing a Service from the same namespace

Suppose Django is also running inside database.

It can access MongoDB using:

    mongodb-service

You can usually use the short Service name within the same namespace.

## 14.2 Accessing a Service from another namespace

Suppose:

    Django namespace: backend

    MongoDB namespace: database

Django can access MongoDB using:

    mongodb-service.database

Or the complete DNS name:

    mongodb-service.database.svc.cluster.local

This allows applications in different namespaces to discover each other's Services.

## 14.3 Example Django database connection

Suppose MongoDB is running in database namespace.

Your application can use:

    mongodb://mongodb-service.database.svc.cluster.local:27017

The actual connection must also include the required credentials and database settings.

## 14.4 DNS troubleshooting

Run:

    kubectl get pods -n kube-system

Check CoreDNS.

You can test DNS from a temporary Pod:

    kubectl run dns-test \
      --image=busybox:1.36 \
      --restart=Never \
      -it \
      --rm \
      -- nslookup mongodb-service.database.svc.cluster.local

If DNS resolution fails, investigate:

- CoreDNS Pods
- Service name
- Namespace name
- Service existence
- Cluster DNS configuration
- Network connectivity

---

# 15. Communication Between Namespaces

Namespaces do not automatically block network communication.

For example:

    Namespace: frontend
        React Pod

    Namespace: backend
        Django Pod

    Namespace: database
        MongoDB Pod

These applications can communicate across namespaces if their network configuration allows it.

Example communication:

    React
      |
      v
    Django Service
      |
      v
    Django Pod
      |
      v
    MongoDB Service
      |
      v
    MongoDB Pod

The important point is that namespaces organize resources, while Kubernetes networking controls how Pods communicate.

---

# 16. Namespace Network Isolation

If you want to restrict communication between namespaces, you can use NetworkPolicies.

A NetworkPolicy controls allowed network traffic to or from selected Pods.

IMPORTANT:

NetworkPolicy enforcement depends on your Kubernetes network plugin supporting NetworkPolicies.

## 16.1 Example: Deny all ingress traffic in a namespace

Create:

    deny-ingress.yaml

Contents:

    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy

    metadata:
      name: deny-all-ingress
      namespace: database

    spec:
      podSelector: {}

      policyTypes:
        - Ingress

Explanation:

    podSelector: {}

Selects all Pods in the database namespace.

    policyTypes:
      - Ingress

Applies the policy to incoming traffic.

Because no ingress rules are defined, incoming connections are denied for selected Pods.

This is a basic isolation starting point.

IMPORTANT:

This does not automatically block egress traffic.

It also does not necessarily block traffic from every source in every possible networking configuration. Check your CNI's NetworkPolicy support.

Apply:

    kubectl apply -f deny-ingress.yaml

Verify:

    kubectl get networkpolicies -n database

---

# 17. ResourceQuotas

A ResourceQuota allows you to restrict the total resource consumption of a namespace.

For example, you may want your development namespace to use no more than:

- 4 CPU cores in aggregate resource requests
- 4 GiB of aggregate memory requests
- 10 Pods

Create:

    development-quota.yaml

Contents:

    apiVersion: v1
    kind: ResourceQuota

    metadata:
      name: development-quota
      namespace: development

    spec:
      hard:
        requests.cpu: "4"
        requests.memory: 4Gi
        limits.cpu: "6"
        limits.memory: 6Gi
        pods: "10"

Apply:

    kubectl apply -f development-quota.yaml

Check:

    kubectl get resourcequota -n development

Detailed information:

    kubectl describe resourcequota development-quota -n development

## 17.1 Common ResourceQuota fields

    requests.cpu

Maximum total requested CPU across the namespace.

    requests.memory

Maximum total requested memory.

    limits.cpu

Maximum total configured CPU limits.

    limits.memory

Maximum total configured memory limits.

    pods

Maximum number of Pods.

Other supported quota dimensions include:

    services
    secrets
    configmaps
    persistentvolumeclaims

Quota enforcement depends on the resource and its configuration.

For example, a Pod may be rejected if creating it would exceed the applicable quota.

---

# 18. LimitRanges

A LimitRange defines minimum, maximum and default resource requests or limits for containers in a namespace.

ResourceQuota controls the overall namespace consumption.

LimitRange controls individual resource settings and defaults.

Example:

    apiVersion: v1
    kind: LimitRange

    metadata:
      name: container-limits
      namespace: development

    spec:
      limits:
        - type: Container

          default:
            cpu: "500m"
            memory: "512Mi"

          defaultRequest:
            cpu: "100m"
            memory: "128Mi"

          max:
            cpu: "2"
            memory: "2Gi"

          min:
            cpu: "50m"
            memory: "64Mi"

Apply:

    kubectl apply -f limit-range.yaml

Check:

    kubectl get limitrange -n development

Describe:

    kubectl describe limitrange container-limits -n development

## 18.1 Understanding CPU units

    1 CPU = 1 full CPU core

    500m = 0.5 CPU core

    100m = 0.1 CPU core

The letter m means millicores.

## 18.2 Understanding memory units

Examples:

    128Mi = 128 mebibytes

    512Mi = 512 mebibytes

    1Gi = 1 gibibyte

---

# 19. ServiceAccounts and Permissions

A ServiceAccount represents an identity used by applications or workloads when interacting with the Kubernetes API.

ServiceAccounts are namespaced.

Example:

    database
        mongodb-service-account

Create:

    kubectl create serviceaccount mongodb-service-account -n database

List:

    kubectl get serviceaccounts -n database

Describe:

    kubectl describe serviceaccount mongodb-service-account -n database

## 19.1 Assign a ServiceAccount to a Pod

Example:

    apiVersion: v1
    kind: Pod

    metadata:
      name: example-pod
      namespace: database

    spec:
      serviceAccountName: mongodb-service-account

      containers:
        - name: example
          image: nginx

The important field is:

    serviceAccountName: mongodb-service-account

This assigns the ServiceAccount identity to the Pod.

## 19.2 Roles and RoleBindings

A Role defines permissions within a particular namespace.

A RoleBinding connects a Role to a user, group or ServiceAccount.

Example Role:

    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role

    metadata:
      name: pod-reader
      namespace: database

    rules:
      - apiGroups: [""]
        resources: ["pods"]
        verbs: ["get", "list", "watch"]

This Role permits reading Pods.

It does not grant permission to create or delete Pods.

Create a RoleBinding:

    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding

    metadata:
      name: pod-reader-binding
      namespace: database

    subjects:
      - kind: ServiceAccount
        name: mongodb-service-account
        namespace: database

    roleRef:
      kind: Role
      name: pod-reader
      apiGroup: rbac.authorization.k8s.io

Apply both manifests:

    kubectl apply -f pod-reader-role.yaml
    kubectl apply -f pod-reader-binding.yaml

IMPORTANT:

A Role and RoleBinding are namespaced resources.

ClusterRole and ClusterRoleBinding provide cluster-level permission definitions and bindings.

Follow the principle of least privilege: only grant the permissions required.

---

# 20. Namespace Labels and Annotations

Labels and annotations are metadata that can be attached to Kubernetes resources.

They help identify, organize and describe resources.

## 20.1 Labels

Labels are key-value pairs used for identification and selection.

Example:

    apiVersion: v1
    kind: Namespace

    metadata:
      name: development

      labels:
        environment: development
        team: engineering
        project: ecommerce

You can query namespaces using labels.

    kubectl get namespaces --show-labels

Filter by label:

    kubectl get namespaces -l environment=development

Add a label:

    kubectl label namespace development owner=charles

Update an existing label:

    kubectl label namespace development owner=engineering --overwrite

Remove a label:

    kubectl label namespace development owner-

## 20.2 Annotations

Annotations store additional descriptive metadata.

Example:

    apiVersion: v1
    kind: Namespace

    metadata:
      name: development

      annotations:
        description: "Namespace for development workloads"
        contact: "Development team"

Annotations are useful for descriptions and automation metadata.

Unlike labels, annotations are not normally used for resource selection.

---

# 21. Namespace Lifecycle and Termination

A namespace normally has these important lifecycle states:

    Active
    Terminating

## Active

The namespace is available for normal resource management.

## Terminating

The namespace is being deleted.

Kubernetes attempts to remove namespaced resources and finalize the namespace.

Check status:

    kubectl get namespaces

Example:

    NAME          STATUS
    database      Active
    old-project   Terminating

If a namespace remains Terminating for a long time, possible reasons include:

- Resources that cannot be deleted.
- Finalizers that have not completed.
- API discovery problems.
- Custom resources that cannot be processed.
- Unavailable API services.

Inspect it:

    kubectl describe namespace old-project

Inspect YAML:

    kubectl get namespace old-project -o yaml

Look for:

    metadata:
      finalizers:

And:

    status:
      conditions:

Do not remove finalizers blindly. They can protect resources that need cleanup.

---

# 22. Deleting Namespaces

Delete a namespace:

    kubectl delete namespace database

This is a destructive operation.

IMPORTANT:

Deleting a namespace also deletes the namespaced resources it contains.

For example, deleting database may delete:

- MongoDB Deployments
- MongoDB Pods
- MongoDB Services
- ConfigMaps
- Secrets
- PersistentVolumeClaims
- Other namespaced resources

PersistentVolumes are cluster-scoped and are not deleted merely because their namespace is deleted.

However, deleting a PersistentVolumeClaim may trigger deletion of its backing storage depending on the PersistentVolume reclaim policy and storage provisioner.

Always inspect your storage before deleting a namespace.

## 22.1 Preview resources before deletion

    kubectl get all -n database

Also check:

    kubectl get pvc -n database
    kubectl get secrets -n database
    kubectl get configmaps -n database
    kubectl get networkpolicies -n database

## 22.2 Delete a specific resource instead

Delete only the MongoDB Deployment:

    kubectl delete deployment mongodb -n database

Delete only the MongoDB Service:

    kubectl delete service mongodb-service -n database

Delete a specific Pod:

    kubectl delete pod mongodb-pod -n database

This is safer when you do not intend to remove the entire namespace.

---

# 23. Namespace Configuration with YAML

Here is a more complete namespace manifest.

    apiVersion: v1
    kind: Namespace

    metadata:
      name: development

      labels:
        environment: development
        team: backend
        project: ecommerce

      annotations:
        description: "Development environment for ecommerce"

You can apply it using:

    kubectl apply -f development-namespace.yaml

You can also create multiple namespaces in one YAML file.

    apiVersion: v1
    kind: Namespace

    metadata:
      name: frontend

    ---
    apiVersion: v1
    kind: Namespace

    metadata:
      name: backend

    ---
    apiVersion: v1
    kind: Namespace

    metadata:
      name: database

The three hyphens separate multiple YAML documents.

Apply:

    kubectl apply -f namespaces.yaml

Verify:

    kubectl get namespaces

---

# 24. Namespaces and Kubernetes Architecture

It is important to understand how namespaces relate to other Kubernetes concepts.

## 24.1 Namespace vs Pod

A Pod is the smallest deployable unit in Kubernetes.

A Namespace is a logical environment where Pods and other namespaced resources are organized.

## 24.2 Namespace vs Deployment

A Deployment manages ReplicaSets and Pods.

A Deployment belongs to a namespace.

Example:

    namespace: backend

        deployment: django

            replica set: django-abc123

                pod: django-abc123-xyz

## 24.3 Namespace vs Service

A Service provides a stable network endpoint for accessing Pods.

A Service is namespaced.

Example:

    Service:
        django-service

    Namespace:
        backend

Full DNS name:

    django-service.backend.svc.cluster.local

## 24.4 Namespace vs Node

A Node is a machine that runs Kubernetes workloads.

Nodes are cluster-scoped, not namespaced.

A Pod belonging to a namespace can run on a Node.

Example:

    Cluster
       |
       +-- Node 1
       |     |
       |     +-- database/mongodb Pod
       |     +-- backend/django Pod
       |
       +-- Node 2
             |
             +-- frontend/react Pod

Different namespaces can have Pods running on the same Node.

## 24.5 Namespace vs Cluster

A cluster is the entire Kubernetes environment.

A namespace is a logical partition within that cluster.

You can have many namespaces in one cluster.

Namespaces do not provide the same level of isolation as separate Kubernetes clusters.

---

# 25. Namespaces in Docker Desktop Kubernetes

You are practising Kubernetes through Docker Desktop.

You can inspect your existing namespaces:

    kubectl get namespaces

Inspect your Pods:

    kubectl get pods -A -o wide

You previously deployed MongoDB and Mongo Express in the default namespace.

You can verify:

    kubectl get deployments -n default

    kubectl get services -n default

    kubectl get pods -n default

The MongoDB and Mongo Express resources currently belong to default unless you have moved or recreated them elsewhere.

## 25.1 Important: Namespaces do not move existing resources

Creating a database namespace does not automatically move MongoDB from default into database.

Kubernetes does not provide a simple move command for namespaced resources.

You generally recreate or reapply the resource configuration in the destination namespace.

For stateful workloads, plan carefully:

- Preserve persistent data.
- Recreate the required Services.
- Reconfigure application DNS.
- Recreate Secrets and ConfigMaps.
- Check storage and access permissions.

---

# 26. Practical Project: Organizing a Multi-Application System

Let's create a small environment similar to a real deployment.

We will create:

    frontend
    backend
    database

## Step 1: Create the namespaces

    kubectl create namespace frontend

    kubectl create namespace backend

    kubectl create namespace database

Verify:

    kubectl get namespaces

## Step 2: Create a React-like frontend test workload

For this basic exercise, use Nginx as a placeholder web server.

    kubectl create deployment frontend-app \
      --image=nginx \
      -n frontend

## Step 3: Create a backend test workload

Use Nginx as a placeholder for now.

    kubectl create deployment backend-app \
      --image=nginx \
      -n backend

## Step 4: Create a database test workload

    kubectl create deployment database-app \
      --image=mongo:4.4.30 \
      -n database

NOTE:

The MongoDB image is used for learning the namespace structure. This exercise does not configure database authentication or persistent storage.

## Step 5: Expose the backend

    kubectl expose deployment backend-app \
      --name=backend-service \
      --port=80 \
      --target-port=80 \
      --type=ClusterIP \
      -n backend

## Step 6: Expose the database

    kubectl expose deployment database-app \
      --name=database-service \
      --port=27017 \
      --target-port=27017 \
      --type=ClusterIP \
      -n database

## Step 7: Check the resources

    kubectl get pods -A

    kubectl get deployments -A

    kubectl get services -A

## Step 8: Inspect each namespace

    kubectl get all -n frontend

    kubectl get all -n backend

    kubectl get all -n database

## Step 9: Test DNS from another namespace

Create a temporary Pod in frontend:

    kubectl run dns-test \
      --image=busybox:1.36 \
      --restart=Never \
      -n frontend \
      -- sleep 3600

Execute DNS lookup:

    kubectl exec -it dns-test -n frontend -- \
      nslookup database-service.database.svc.cluster.local

You should see DNS resolution for the database Service.

This demonstrates how a workload in frontend can discover a Service in database.

## Step 10: Clean up the exercise

After completing the exercise:

    kubectl delete namespace frontend

    kubectl delete namespace backend

    kubectl delete namespace database

WARNING:

These commands delete everything inside those namespaces, including the test resources.

Do not run them against namespaces containing applications or data you want to keep.

---

# 27. Troubleshooting Commands

## 27.1 Namespace does not exist

Error:

    Error from server (NotFound): namespaces "database" not found

Check:

    kubectl get namespaces

Create it:

    kubectl create namespace database

## 27.2 Pod not found

Check all namespaces:

    kubectl get pods -A

Perhaps the Pod exists in another namespace.

Then:

    kubectl get pod POD_NAME -n NAMESPACE

## 27.3 Deployment not found

    kubectl get deployments -A

## 27.4 Service not found

    kubectl get services -A

## 27.5 Pod is stuck in Pending

    kubectl describe pod POD_NAME -n NAMESPACE

Check:

- Events
- ResourceQuota
- LimitRange
- Available CPU and memory
- PersistentVolumeClaims
- Scheduling restrictions

## 27.6 Namespace stuck in Terminating

    kubectl describe namespace NAMESPACE

    kubectl get namespace NAMESPACE -o yaml

Inspect finalizers and namespace conditions before attempting recovery.

## 27.7 Service DNS is not resolving

Check:

    kubectl get services -n NAMESPACE

    kubectl get pods -n kube-system

    kubectl get endpointslices -n NAMESPACE

Check the Service selector and Pod labels:

    kubectl describe service SERVICE_NAME -n NAMESPACE

Check DNS from a test Pod:

    kubectl exec -it dns-test -n frontend -- \
      nslookup SERVICE_NAME.NAMESPACE.svc.cluster.local

## 27.8 Check resource quotas

    kubectl get resourcequota -A

## 27.9 Check limit ranges

    kubectl get limitrange -A

## 27.10 Check RBAC permissions

    kubectl auth can-i get pods -n database

Check whether you can create Deployments:

    kubectl auth can-i create deployments -n database

Check a particular ServiceAccount:

    kubectl auth can-i list pods \
      --as=system:serviceaccount:database:mongodb-service-account \
      -n database

The last command requires your current identity to have permission to impersonate that ServiceAccount.

---

# 28. Common Mistakes

## Mistake 1: Assuming namespaces create separate clusters

Incorrect.

Namespaces divide resources logically within the same cluster.

## Mistake 2: Assuming resources automatically move between namespaces

Incorrect.

Creating a new namespace does not move existing Deployments or Services.

## Mistake 3: Forgetting -n

You run:

    kubectl get pods

But your Pod is in database.

Use:

    kubectl get pods -n database

Or:

    kubectl get pods -A

## Mistake 4: Using a Service name from another namespace without its namespace

Suppose your MongoDB Service is in database.

Using:

    mongodb-service

from backend will normally search for a Service in backend.

Use:

    mongodb-service.database

Or:

    mongodb-service.database.svc.cluster.local

## Mistake 5: Assuming namespaces provide complete network security

Namespaces alone do not prevent Pods in different namespaces from communicating.

Use NetworkPolicies where supported.

## Mistake 6: Deleting a namespace without checking its resources

Deleting a namespace can delete all namespaced workloads and their claims.

Always inspect resources and storage first.

## Mistake 7: Confusing ClusterIP with a Namespace

A ClusterIP is an internal Service IP.

A Namespace is a logical grouping of resources.

They are different Kubernetes concepts.

---

# 29. Best Practices

1. Organize resources according to application responsibilities or environments.
2. Use meaningful namespace names.
3. Use labels to identify environments, teams and projects.
4. Apply ResourceQuotas to prevent resource exhaustion.
5. Use LimitRanges to provide reasonable default resource requests and limits.
6. Apply RBAC to restrict access.
7. Use NetworkPolicies for network isolation when supported.
8. Avoid deploying normal applications into kube-system.
9. Keep production resources separate from development resources.
10. Do not store passwords directly in ordinary application YAML files.
11. Check PersistentVolumeClaims before deleting namespaces.
12. Use declarative YAML manifests for repeatable deployments.
13. Use least-privilege permissions.
14. Monitor resource consumption in each namespace.
15. Remember that namespaces are not a replacement for separate clusters when strong isolation is required.

---

# 30. Quick Command Reference

## Namespace management

    kubectl get namespaces

    kubectl get ns

    kubectl create namespace database

    kubectl describe namespace database

    kubectl get namespace database -o yaml

    kubectl delete namespace database

## Working with resources

    kubectl get pods -n database

    kubectl get deployments -n database

    kubectl get services -n database

    kubectl get all -n database

    kubectl get pods -A

    kubectl get deployments -A

    kubectl get services -A

## Namespace switching

    kubectl config set-context --current --namespace=database

    kubectl config set-context --current --namespace=default

    kubectl config current-context

    kubectl config view --minify

## YAML operations

    kubectl apply -f namespace.yaml

    kubectl apply -f deployment.yaml -n database

    kubectl delete -f deployment.yaml -n database

## Troubleshooting

    kubectl describe namespace database

    kubectl get events -n database --sort-by=.metadata.creationTimestamp

    kubectl get resourcequota -n database

    kubectl get limitrange -n database

    kubectl get networkpolicies -n database

    kubectl get endpointslices -n database

## Resource discovery

    kubectl api-resources --namespaced=true

    kubectl api-resources --namespaced=false

---

# 31. Exercises

Try answering these questions without looking at the explanations above.

1. What is a Kubernetes Namespace?
2. Does a Namespace create another Kubernetes cluster?
3. What is the purpose of the default namespace?
4. What is the purpose of kube-system?
5. What is the difference between a namespaced resource and a cluster-scoped resource?
6. How do you create a namespace called production?
7. How do you list all Pods across every namespace?
8. How do you change your current namespace to database?
9. Can two namespaces contain Deployments with the same name?
10. Can a Pod in frontend communicate with a Service in database?
11. What is the complete DNS format of a Kubernetes Service?
12. Does a Namespace automatically isolate network traffic?
13. What is the difference between ResourceQuota and LimitRange?
14. What happens when you delete a namespace?
15. What is the difference between a Role and a ClusterRole?

---

# FINAL SUMMARY

A Kubernetes Namespace is a logical partition used to organize resources inside a Kubernetes cluster.

Remember these distinctions:

    Cluster = Entire Kubernetes environment

    Namespace = Logical resource organization

    Pod = Smallest deployable Kubernetes unit

    Deployment = Manages application Pods

    Service = Provides a stable network endpoint

    Node = Machine that runs Kubernetes workloads

    NetworkPolicy = Controls network traffic

    ResourceQuota = Limits total namespace resource consumption

    LimitRange = Controls individual resource defaults and limits

The most important commands to remember are:

    kubectl get ns

    kubectl create ns database

    kubectl get pods -n database

    kubectl get pods -A

    kubectl config set-context --current --namespace=database

    kubectl describe ns database

    kubectl delete ns database

END OF DOCUMENT
