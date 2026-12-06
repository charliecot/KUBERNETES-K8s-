# Docker Compose and Kubernetes: A Practical Beginner-to-Advanced Guide

A practical reference for understanding Docker networking, volumes,
persistence, environment variables, ports, images, Kubernetes
architecture, YAML manifests, and how to organize an application
deployment.

Examples use a React frontend, Django backend, PostgreSQL database,
Redis, and an Apache reverse proxy. The examples are teaching examples:
adjust image names, ports, paths, credentials, and health checks to
match your actual application.

------------------------------------------------------------------------

# Part I --- Docker and Docker Compose foundations

## 1. The big picture: image, container, volume, network

These four terms describe different things:

  -----------------------------------------------------------------------
  Term                    Meaning                 Analogy
  ----------------------- ----------------------- -----------------------
  Image                   A packaged, read-only   A recipe or application
                          template used to create installation package
                          containers              

  Container               A running (or stopped)  A running application
                          instance created from   made from the recipe
                          an image                

  Volume                  Storage that exists     An external data disk
                          independently of a      
                          container's writable    
                          layer                   

  Network                 A communication         A private LAN
                          environment connecting  
                          containers              
  -----------------------------------------------------------------------

An image is not the running application. A container is created from an
image. A container can be removed and recreated from the same image. A
volume can preserve selected data across that recreation. A network
allows containers to find and communicate with each other.

### 1.1 Image example

``` bash
docker pull nginx:latest
docker images
```

`docker pull` downloads an image from a registry. `docker images` lists
images stored locally.

Create and run a container from that image:

``` bash
docker run -d --name web -p 8080:80 nginx:latest
```

-   `docker run`: create and start a container.
-   `-d`: run in the background.
-   `--name web`: give the container a readable name.
-   `-p 8080:80`: publish host port 8080 to container port 80.
-   `nginx:latest`: image and tag.

Visit `http://localhost:8080`. The browser connects to port 8080 on your
computer; Docker forwards traffic to port 80 in the container.

Useful image commands:

``` bash
docker pull nginx:1.27
docker images
docker image inspect nginx:latest
docker image history nginx:latest
docker rmi nginx:latest
```

A tag such as `latest` is mutable: it may point to a different image
later. For repeatable deployments, prefer a deliberate version tag, and
for highly controlled deployments consider pinning an image digest.

### 1.2 Container lifecycle

``` bash
docker ps                 # running containers
docker ps -a              # all containers, including stopped ones
docker stop web
docker start web
docker restart web
docker logs web
docker logs -f web        # follow logs
docker exec -it web sh    # open a shell if the image contains one
docker inspect web
docker rm web             # remove a stopped container
```

Removing a container does not normally remove a separately managed named
volume. However, data stored only in the container's writable layer is
removed with the container.

------------------------------------------------------------------------

## 2. Docker networking

A Docker network allows containers to communicate. It also provides
network isolation: containers on separate user-defined networks are not
automatically able to communicate with one another.

### 2.1 Why networks matter

Suppose your application has:

-   Apache: public entry point
-   React/Nginx: frontend web server
-   Django/Gunicorn: API server
-   PostgreSQL: database
-   Redis: cache or broker

A useful design is to put services on shared networks only when they
need to communicate.

``` text
Browser
   |
   | http://localhost:8080
   v
Host-published port
   |
Apache container
   |-------------------- frontend container
   |
   |-------------------- backend container
                             |----------- PostgreSQL
                             |----------- Redis
```

The browser does not normally resolve Docker's internal service names.
Apache does, because Apache is connected to the Docker network.

### 2.2 User-defined bridge networks

Docker Compose creates a project network by default. Services in the
same Compose network can normally reach one another using their Compose
service names.

Example:

``` yaml
services:
  frontend:
    image: nginx:1.27
    networks:
      - web-net

  backend:
    image: my-django-api:1.0
    networks:
      - web-net

networks:
  web-net:
    driver: bridge
```

The backend can be reached from the frontend container at
`http://backend:<container-port>` if the backend listens on that port.
The name `backend` is DNS discovery supplied by Docker's network.

The service name is not a magical global hostname. It is discoverable by
containers sharing a suitable network.

### 2.3 Common Docker network drivers

  -----------------------------------------------------------------------
  Driver                              Purpose
  ----------------------------------- -----------------------------------
  `bridge`                            Common choice for containers on one
                                      Docker host

  `host`                              Container shares the host's network
                                      namespace on supported platforms;
                                      behavior differs by OS

  `none`                              No normal external network
                                      connectivity

  `overlay`                           Connects services across Docker
                                      hosts in Swarm

  `macvlan`                           Gives containers identities on a
                                      physical network; advanced
                                      networking
  -----------------------------------------------------------------------

For ordinary Docker Compose learning on one computer, begin with
`bridge`.

### 2.4 Network commands

``` bash
docker network ls
docker network create app-net
docker network inspect app-net
docker network connect app-net web
docker network disconnect app-net web
docker network rm app-net
```

To see which networks a container uses:

``` bash
docker inspect web
```

### 2.5 Service-name communication example

If Compose has a service named `backend` listening on port 8000, another
container on the same network can call:

``` text
http://backend:8000
```

Do not use the container's changing IP address in application
configuration when service-name DNS is available.

### 2.6 Separate public and private networks

A common pattern is:

-   `edge`: Apache and frontend
-   `internal`: backend, PostgreSQL, Redis
-   Apache connects to `edge` and, if it proxies the API, also to
    `internal` or a dedicated proxy network.
-   PostgreSQL and Redis should not be published to the public host
    unless there is a specific reason.

Example:

``` yaml
services:
  apache:
    image: httpd:2.4
    ports:
      - "8080:80"
    networks:
      - edge
      - app-internal

  frontend:
    image: nginx:1.27
    networks:
      - edge

  backend:
    image: my-django-api:1.0
    networks:
      - app-internal

  db:
    image: postgres:17
    networks:
      - app-internal

networks:
  edge:
  app-internal:
    internal: true
```

This is an illustrative network boundary. If Apache must proxy to both
frontend and backend, it must share a network with both. A frontend
container does not need database access merely because the browser uses
the frontend.

------------------------------------------------------------------------

## 3. Docker volumes and persistence

This is one of the most important Docker concepts.

### 3.1 The container writable layer

When a container is created, Docker adds a writable layer above the
image's read-only layers. Files written only into that layer belong to
that particular container.

If you remove the container, those changes are removed with it.

``` bash
docker run -d --name temporary-db postgres:17
docker rm -f temporary-db
```

Any database files that existed only in that container's writable layer
are lost when the container is removed.

This is why databases should use persistent storage.

### 3.2 What is a volume?

A volume is storage managed by Docker that exists outside an individual
container's writable layer. A container can mount the volume at a path.

Think of it this way:

``` text
Container
  /var/lib/postgresql/data
             |
             | mounted volume
             v
Docker-managed persistent storage
```

The database writes files to `/var/lib/postgresql/data`. Because that
path is backed by a volume, the data can remain when the database
container is replaced.

### 3.3 Named volume example

``` bash
docker volume create postgres-data

docker run -d \
  --name database \
  -e POSTGRES_PASSWORD=example-password \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

Here:

-   `postgres-data` is the volume name.
-   `/var/lib/postgresql/data` is the path inside the container.
-   Docker stores the volume's data independently of the container.

Inspect it:

``` bash
docker volume ls
docker volume inspect postgres-data
```

Remove the container and recreate it with the same volume:

``` bash
docker rm -f database

docker run -d \
  --name database \
  -e POSTGRES_PASSWORD=example-password \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

The database files remain in `postgres-data`, assuming the volume was
not deleted and the database image can use those files.

### 3.4 Bind mounts

A bind mount connects a specific path on the host computer to a path in
the container.

Example:

``` yaml
services:
  backend:
    image: python:3.14
    volumes:
      - ./backend:/app
```

`./backend` is a path relative to the Compose project directory. `/app`
is the path inside the container.

Bind mounts are useful for development because editing files on the host
can update the files visible inside the container.

Bind mounts are also useful for supplying configuration files or sharing
host directories. They require care because they expose a host path to
the container.

### 3.5 Named volume vs bind mount vs tmpfs

  -----------------------------------------------------------------------
  Storage type      Where data is     Typical use       Survives
                    managed                             container
                                                        removal?
  ----------------- ----------------- ----------------- -----------------
  Named volume      Docker volume     Database files,   Yes, until volume
                    store             persistent        is deleted
                                      application data  

  Bind mount        A chosen host     Source code,      Yes, because host
                    path              config, selected  files remain
                                      host files        

  tmpfs             Host memory, not  Temporary         No
                    persistent disk   sensitive or      
                                      short-lived files 
  -----------------------------------------------------------------------

A tmpfs mount is memory-backed and is not intended for persistent data.

### 3.6 Compose volume examples

Named volume:

``` yaml
services:
  db:
    image: postgres:17
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

Bind mount:

``` yaml
services:
  backend:
    build: ./backend
    volumes:
      - ./backend:/app
```

Read-only bind mount:

``` yaml
services:
  apache:
    image: httpd:2.4
    volumes:
      - ./apache/httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
```

The `:ro` suffix makes the mount read-only from the container's
perspective.

### 3.7 Volumes commands

``` bash
docker volume ls
docker volume create app-data
docker volume inspect app-data
docker volume rm app-data
docker volume prune
```

Be careful with `docker volume prune`: it removes unused volumes. Do not
run cleanup commands on a machine holding important data unless you
understand exactly what will be removed.

### 3.8 Persistence: what survives?

  -----------------------------------------------------------------------
  Event             Container         Named volume      Bind mount
                    writable layer                      
  ----------------- ----------------- ----------------- -----------------
  Stop container    Remains           Remains           Host files remain

  Restart same      Remains           Remains           Host files remain
  container                                             

  Remove container  Lost              Remains           Host files remain

  Recreate          New writable      Existing data     Existing host
  container with    layer             reused            files reused
  same mount                                            

  Delete the volume Not applicable    Lost              Not applicable

  Delete host       Not applicable    Not applicable    Lost
  directory                                             
  -----------------------------------------------------------------------

**Important:** Persistence is not the same as backup. A named volume can
preserve data across container replacement, but it does not protect
against disk failure, accidental deletion, corruption, or ransomware.
Databases still need backups and restore testing.

### 3.9 `docker compose down` and volumes

``` bash
docker compose down
```

Stops and removes Compose containers and networks, but named volumes are
normally retained.

``` bash
docker compose down -v
```

Also removes the Compose project's declared named volumes and can
destroy database data. Use this only when you intentionally want to
remove that data.

------------------------------------------------------------------------

## 4. Environment variables: inline, Compose, and `.env`

Environment variables are key/value settings supplied to a process.
Applications commonly use them for database hostnames, ports, debug
settings, secret keys, and feature flags.

### 4.1 Inline environment variables

``` yaml
services:
  backend:
    image: my-django-api:1.0
    environment:
      DEBUG: "false"
      DB_HOST: db
      DB_PORT: "5432"
```

The values are placed directly in the Compose file. This is convenient
for non-secret configuration, but hardcoding environment-specific values
makes reuse harder.

### 4.2 Using an `.env` file for Compose interpolation

Create a file named `.env` beside `compose.yaml`:

``` dotenv
POSTGRES_DB=shop
POSTGRES_USER=shopuser
POSTGRES_PASSWORD=change-this-password
BACKEND_IMAGE=my-django-api:1.0
```

Compose can use these values to substitute variables in the Compose
YAML:

``` yaml
services:
  backend:
    image: ${BACKEND_IMAGE}

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

The `.env` file used for Compose interpolation is not automatically the
same thing as the container's environment. A variable must be referenced
in `environment`, `env_file`, or another relevant Compose setting to be
passed into the container.

### 4.3 `env_file` passes variables into the container

``` yaml
services:
  backend:
    image: my-django-api:1.0
    env_file:
      - ./config/backend.env
```

Example `config/backend.env`:

``` dotenv
DJANGO_DEBUG=false
DB_HOST=db
DB_PORT=5432
DB_NAME=shop
DB_USER=shopuser
```

This tells Compose to load variables from that file into the container
environment.

### 4.4 Difference between `.env`, `env_file`, and `environment`

  -----------------------------------------------------------------------
  Mechanism                           Main purpose
  ----------------------------------- -----------------------------------
  Compose `.env`                      Supplies values for interpolation
                                      in the Compose file

  `env_file:`                         Loads variables into a container's
                                      environment

  `environment:`                      Explicitly sets variables in the
                                      container's environment
  -----------------------------------------------------------------------

You can use interpolation and `environment` together:

``` yaml
services:
  backend:
    image: my-django-api:1.0
    environment:
      DB_HOST: ${DB_HOST:-db}
      DB_PORT: ${DB_PORT:-5432}
```

`${DB_HOST:-db}` means use `DB_HOST` if it is set and non-empty;
otherwise use `db`.

### 4.5 Environment variables are not automatically secret

A `.env` file is plain text. Do not commit real passwords, API tokens,
or Django secret keys to a public repository.

Add files containing secrets to `.gitignore`:

``` gitignore
.env
*.env
config/secrets/
```

Commit a safe template instead:

``` text
.env.example
```

Example:

``` dotenv
POSTGRES_DB=shop
POSTGRES_USER=shopuser
POSTGRES_PASSWORD=replace-me
```

For production, use a proper secret-management mechanism. Docker Compose
secrets can be useful in supported Compose deployments, but their exact
security properties depend on the platform and deployment mode.
Kubernetes has Secrets, but a Kubernetes Secret is not automatically
encrypted in etcd unless encryption at rest is configured; access
control and secret-management practices still matter.

### 4.6 Inspect environment variables

``` bash
docker compose config
docker compose config --environment
docker exec -it <container-name> printenv
```

Be careful: rendered configuration and process environments may expose
secrets in terminal output or logs.

------------------------------------------------------------------------

## 5. `ports` vs `expose`

These two settings are often confused.

### 5.1 `ports`

`ports` publishes a container port to the host (and can make it
reachable from other machines depending on the host binding and
firewall).

``` yaml
services:
  backend:
    image: my-django-api:1.0
    ports:
      - "8000:8000"
```

Format:

``` text
HOST_PORT:CONTAINER_PORT
```

So `8000:8000` means host port 8000 forwards to container port 8000.

You can bind to localhost only:

``` yaml
ports:
  - "127.0.0.1:8000:8000"
```

This limits host publishing to the local machine, rather than publishing
on all host interfaces.

### 5.2 `expose`

`expose` documents or exposes container ports to connected containers
without publishing them as host ports.

``` yaml
services:
  backend:
    image: my-django-api:1.0
    expose:
      - "8000"
```

Containers on a shared network can usually connect to the backend's
listening port even without `expose`. `expose` is not a firewall rule
and is not required for normal same-network container-to-container
communication.

### 5.3 Comparison

  -----------------------------------------------------------------------
  Setting                 Host can connect        Same-network containers
                          through published port? can connect?
  ----------------------- ----------------------- -----------------------
  `ports`                 Yes, through host       Yes
                          mapping                 

  `expose` only           No host port is         Yes
                          published               

  Neither                 No host port is         Yes, if service listens
                          published               and network permits
  -----------------------------------------------------------------------

A process must listen on the correct container interface and port. For a
server intended to receive traffic from other containers, it generally
needs to bind to `0.0.0.0` inside the container, not only `127.0.0.1`.

### 5.4 Example with React, Django, PostgreSQL

``` yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    networks:
      - edge

  backend:
    build: ./backend
    expose:
      - "8000"
    networks:
      - edge
      - data

  db:
    image: postgres:17
    expose:
      - "5432"
    networks:
      - data

networks:
  edge:
  data:
    internal: true
```

Here:

-   The browser can reach the frontend at `http://localhost:8080`.
-   The frontend or a proxy on `edge` can reach `backend:8000`.
-   The backend can reach `db:5432` on `data`.
-   The database has no host-published port in this example.

------------------------------------------------------------------------

## 6. A complete illustrative Docker Compose application

Example project structure:

``` text
shop-project/
├── compose.yaml
├── .env
├── .env.example
├── .gitignore
├── frontend/
│   ├── Dockerfile
│   └── ...
├── backend/
│   ├── Dockerfile
│   └── ...
└── apache/
    └── httpd.conf
```

Example `compose.yaml`:

``` yaml
services:
  apache:
    image: httpd:2.4
    ports:
      - "8080:80"
    volumes:
      - ./apache/httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
    depends_on:
      - frontend
      - backend
    networks:
      - edge

  frontend:
    build: ./frontend
    networks:
      - edge

  backend:
    build: ./backend
    env_file:
      - ./backend.env
    depends_on:
      - db
      - redis
    networks:
      - edge
      - data

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - data

  redis:
    image: redis:7
    networks:
      - data

volumes:
  postgres-data:

networks:
  edge:
  data:
    internal: true
```

Example Apache proxy rules (the exact modules and paths depend on the
Apache image):

``` apache
<VirtualHost *:80>
    ProxyPreserveHost On

    ProxyPass        /api/ http://backend:8000/api/
    ProxyPassReverse /api/ http://backend:8000/api/

    ProxyPass        / http://frontend:80/
    ProxyPassReverse / http://frontend:80/
</VirtualHost>
```

Apache must share a network with every service it needs to reach. In
this example Apache is on `edge`, and backend is also on `edge`; the
backend can reach the database through `data`.

`depends_on` controls startup ordering, but short-form `depends_on` does
not by itself guarantee that a database is ready to accept connections.
Applications should retry connections, or Compose health checks and
`condition: service_healthy` can be used where appropriate.

Useful Compose commands:

``` bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f
docker compose exec backend sh
docker compose down
docker compose down -v   # destructive to declared named volumes
```

------------------------------------------------------------------------

# Part II --- Kubernetes from basics to advanced

## 7. What Kubernetes is

Kubernetes is a container orchestration platform. It manages the desired
state of applications running across one or more machines called nodes.

Docker Engine runs containers. Kubernetes coordinates application
workloads, scheduling, scaling, networking, health recovery,
configuration, and storage across a cluster.

Kubernetes does not replace the need to build application images. You
still build an image (often with Docker or another image builder), push
it to a registry, and tell Kubernetes which image to run.

### 7.1 Docker Compose vs Kubernetes

  -----------------------------------------------------------------------
  Docker Compose                      Kubernetes
  ----------------------------------- -----------------------------------
  `services`                          Workloads such as Deployments,
                                      StatefulSets, Jobs

  Compose service name/network DNS    Kubernetes Service DNS

  `ports`                             Service ports, NodePort,
                                      LoadBalancer, Ingress/Gateway

  Named volumes                       PersistentVolumes and
                                      PersistentVolumeClaims

  `.env` / `environment`              ConfigMaps, Secrets, environment
                                      variables

  `depends_on`                        Probes, retries, init containers,
                                      application readiness

  Compose project                     Kubernetes cluster and namespaces

  `docker compose up`                 `kubectl apply` / deployment
                                      tooling

  Compose restart behavior            Controllers reconcile desired state
  -----------------------------------------------------------------------

These are conceptual comparisons, not exact one-to-one equivalents.
Kubernetes has more resource types and a different operating model.

------------------------------------------------------------------------

## 8. Kubernetes cluster architecture

A cluster consists of a Control Plane and one or more worker nodes. In a
small local cluster, one node may perform both control-plane and
workload roles.

### 8.1 Control Plane components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  kube-apiserver                      Main API entry point; validates and
                                      processes API requests

  etcd                                Stores Kubernetes cluster state

  kube-scheduler                      Selects a suitable node for
                                      unscheduled Pods

  kube-controller-manager             Runs controllers that reconcile
                                      actual state toward desired state

  cloud-controller-manager            Integrates with a cloud provider
                                      when applicable
  -----------------------------------------------------------------------

The Control Plane does not normally run every application container
itself in a production cluster. Worker nodes normally host application
Pods.

### 8.2 Worker node components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  kubelet                             Node agent; ensures assigned Pods
                                      and containers are running as
                                      specified

  Container runtime                   Runs containers, commonly
                                      containerd or CRI-O

  Network plugin (CNI)                Provides Pod networking

  kube-proxy (where used)             Implements Service network
                                      forwarding; some network solutions
                                      replace it
  -----------------------------------------------------------------------

A Pod is the smallest deployable Kubernetes unit. It contains one or
more tightly related containers that share network identity and can
share mounted volumes.

### 8.3 What is a node?

A node is a machine in the cluster. It may be a physical server, virtual
machine, or local container-based node in tools such as Kind.

``` bash
kubectl get nodes
kubectl describe node <node-name>
kubectl get nodes -o wide
```

A node's `Ready` status means Kubernetes considers it healthy enough to
run workloads. It does not prove that every application is healthy.

### 8.4 What is a Pod?

A Pod wraps one or more containers. Containers in one Pod share the Pod
network namespace and can communicate using `localhost`. They can share
volumes when configured.

Example conceptual Pod:

``` text
Pod: web-pod
  IP: 10.x.x.x
  |
  +-- container: application
  |
  +-- container: log-sidecar (optional)
```

Most applications use one main container per Pod. Multiple containers
are appropriate when they are tightly coupled, such as a sidecar that
supports the main container.

------------------------------------------------------------------------

## 9. kubectl: the Kubernetes command-line client

`kubectl` communicates with the Kubernetes API Server using a kubeconfig
file.

### 9.1 Check installation and connection

``` bash
kubectl version --client
kubectl cluster-info
kubectl config get-contexts
kubectl config current-context
kubectl get nodes
```

A context selects a cluster, credentials, and optionally a default
namespace.

### 9.2 Common commands

``` bash
kubectl get pods
kubectl get pods -A
kubectl get deployments
kubectl get services
kubectl get namespaces
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl exec -it <pod-name> -- sh
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
kubectl explain deployment
kubectl explain deployment.spec
```

Useful output flags:

``` bash
kubectl get pods -o wide
kubectl get pods -o yaml
kubectl get pods -o json
kubectl get pods -w
kubectl get pods -n <namespace>
kubectl get pods -l app=backend
```

`-A` means all namespaces. `-n` chooses one namespace. `-o` chooses
output format. `-w` watches for changes.

------------------------------------------------------------------------

## 10. Namespaces

A namespace logically groups Kubernetes resources within one cluster.

Common examples:

-   `default`: default namespace for commands without another namespace
    selected.
-   `kube-system`: Kubernetes system components.
-   `kube-public`: publicly readable cluster information in some setups.
-   `kube-node-lease`: node heartbeat Lease objects.

Create and inspect a namespace:

``` bash
kubectl create namespace development
kubectl get namespaces
kubectl get pods -n development
```

Set the current context's default namespace:

``` bash
kubectl config set-context --current --namespace=development
```

Namespaces are useful for organization, access control, and resource
quotas. They are not a complete security boundary by themselves.

------------------------------------------------------------------------

## 11. YAML manifests: the language of Kubernetes configuration

Kubernetes resources are commonly described in YAML files and submitted
to the API Server.

A basic manifest usually has:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: default
  labels:
    app: web
spec:
  # desired configuration goes here
```

### 11.1 Four important top-level fields

  Field          Meaning
  -------------- --------------------------------------------
  `apiVersion`   API group and version for the resource
  `kind`         Type of Kubernetes resource
  `metadata`     Resource identity and descriptive metadata
  `spec`         Desired configuration

Some resource kinds also have a `status` section returned by Kubernetes.
Users normally declare `spec`; Kubernetes controllers update `status`.

### 11.2 YAML syntax basics

``` yaml
name: backend
replicas: 2
enabled: true
labels:
  app: backend
  tier: api
ports:
  - 8000
  - 9000
```

-   Indentation represents nesting; use spaces, not tabs.
-   `key: value` defines a mapping.
-   `- value` defines a list item.
-   Quote strings when needed, especially values that could be
    interpreted as booleans, numbers, or special YAML values.
-   Comments begin with `#`.

Validate and inspect manifests:

``` bash
kubectl apply --dry-run=client -f deployment.yaml
kubectl apply --dry-run=server -f deployment.yaml
kubectl diff -f deployment.yaml
kubectl apply -f deployment.yaml
```

Client-side dry-run checks locally; server-side dry-run asks the API
Server to validate without persisting the object. `kubectl diff`
previews differences where supported.

------------------------------------------------------------------------

## 12. Deployments and ReplicaSets

A Deployment manages a replicated stateless application. It creates and
manages ReplicaSets, which maintain the requested number of matching
Pods.

You normally manage a stateless web application with a Deployment rather
than creating Pods manually.

### 12.1 Deployment example

Create `nginx-deployment.yaml`:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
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
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
```

Important details:

-   `replicas: 2`: request two Pods.
-   `selector.matchLabels`: identifies the Pods this Deployment manages.
-   `template`: the Pod template used to create Pods.
-   `template.metadata.labels`: labels applied to those Pods.
-   `containers`: containers in each Pod.
-   `image`: container image and tag.
-   `containerPort`: documents the port the container is expected to
    listen on; it does not publish the Pod to the outside world.

Apply and inspect:

``` bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
kubectl describe deployment nginx-deployment
```

### 12.2 Scale a Deployment

``` bash
kubectl scale deployment nginx-deployment --replicas=4
kubectl get pods
```

Or edit `replicas` in the YAML and apply it again.

### 12.3 Update an image

``` bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
```

For declarative configuration, update the image in the YAML and run
`kubectl apply -f`.

### 12.4 Self-healing: who does what?

If a container in a Pod exits, kubelet and the container runtime work
together to restart it according to the Pod's restart policy. If a Pod
disappears and the Deployment's ReplicaSet observes fewer matching Pods
than desired, the controller creates a replacement Pod. The scheduler
assigns a new unscheduled Pod to a suitable node.

Kubernetes does not magically repair application bugs. A process that
repeatedly crashes may repeatedly restart. You must inspect logs,
events, probes, resource limits, and application behavior.

------------------------------------------------------------------------

## 13. Services: stable networking for changing Pods

Pod IP addresses are not intended to be permanent. When Pods are
replaced, their IP addresses can change.

A Service provides a stable virtual network endpoint and selects
matching Pods using labels.

### 13.1 Service types

  -----------------------------------------------------------------------
  Type                                Purpose
  ----------------------------------- -----------------------------------
  `ClusterIP`                         Internal cluster access; default
                                      type

  `NodePort`                          Exposes a port on each node

  `LoadBalancer`                      Requests an external load balancer
                                      where the environment supports one

  `ExternalName`                      Maps a Service name to an external
                                      DNS name
  -----------------------------------------------------------------------

### 13.2 ClusterIP example

Create `nginx-service.yaml`:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

-   `selector`: finds Pods labelled `app: nginx`.
-   `port`: port exposed by the Service.
-   `targetPort`: destination port on selected Pods.
-   `protocol`: transport protocol.

Apply and inspect:

``` bash
kubectl apply -f nginx-service.yaml
kubectl get services
kubectl describe service nginx-service
kubectl get endpointslices
```

Other Pods in the cluster can reach it using:

``` text
http://nginx-service
```

A fully qualified service DNS name can look like:

``` text
nginx-service.default.svc.cluster.local
```

### 13.3 NodePort example

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

The default NodePort range is commonly 30000--32767, unless the cluster
is configured differently.

NodePort exposes the Service through a port on cluster nodes. How you
reach that port from your laptop depends on your local cluster tool and
networking.

### 13.4 Port-forward for local testing

``` bash
kubectl port-forward service/nginx-service 8080:80
```

Then visit `http://localhost:8080`. Port-forward is useful for
development and troubleshooting; it is not a production ingress
architecture.

------------------------------------------------------------------------

## 14. ConfigMaps: non-secret configuration

A ConfigMap stores non-confidential configuration separately from an
image.

Example:

``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
data:
  DJANGO_DEBUG: "false"
  DB_HOST: "postgres"
  DB_PORT: "5432"
  APP_MODE: "production"
```

Apply:

``` bash
kubectl apply -f backend-config.yaml
kubectl get configmaps
kubectl describe configmap backend-config
```

Use ConfigMap values as environment variables in a Deployment:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: example/backend:1.0
          envFrom:
            - configMapRef:
                name: backend-config
```

A ConfigMap is for non-secret configuration. Do not put passwords,
tokens, or private keys in it.

------------------------------------------------------------------------

## 15. Secrets: sensitive configuration

A Kubernetes Secret is intended for sensitive values such as passwords
and tokens.

Example manifest using `stringData`:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
type: Opaque
stringData:
  POSTGRES_USER: shopuser
  POSTGRES_PASSWORD: replace-with-a-strong-password
```

Apply:

``` bash
kubectl apply -f postgres-secret.yaml
kubectl get secrets
kubectl describe secret postgres-secret
```

Use Secret values:

``` yaml
env:
  - name: POSTGRES_PASSWORD
    valueFrom:
      secretKeyRef:
        name: postgres-secret
        key: POSTGRES_PASSWORD
```

Important security notes:

-   Base64 encoding is not encryption.
-   Kubernetes Secrets may be stored in etcd.
-   Configure encryption at rest for Secrets.
-   Restrict access with RBAC.
-   Avoid committing real Secret manifests to source control.
-   For production, consider a dedicated external secret manager and a
    supported integration.

For a local learning cluster, use fake test credentials only.

------------------------------------------------------------------------

## 16. Volumes and persistent storage in Kubernetes

Kubernetes storage has several layers. A Pod can mount storage, but the
lifecycle and persistence depend on the volume type.

### 16.1 `emptyDir`

`emptyDir` is temporary storage created for a Pod. Containers in that
Pod can share it. It survives an individual container restart while the
Pod remains, but is deleted when the Pod is removed from the node.

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: temporary-storage-pod
spec:
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo hello > /data/message.txt && sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
  volumes:
    - name: shared-data
      emptyDir: {}
```

### 16.2 PersistentVolume (PV)

A PersistentVolume represents storage made available to the cluster. It
may be provisioned by an administrator or dynamically by a StorageClass.

### 16.3 PersistentVolumeClaim (PVC)

A PVC is a request for storage made by an application. Kubernetes binds
the claim to suitable storage.

### 16.4 StorageClass

A StorageClass describes a storage provisioner and storage parameters.
It can allow PVCs to trigger dynamic volume creation.

### 16.5 PVC example

``` yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

This requests 5 GiB. Whether it binds depends on available
StorageClasses and provisioners in the cluster.

Check storage resources:

``` bash
kubectl get storageclass
kubectl get pv
kubectl get pvc
kubectl describe pvc postgres-data
```

### 16.6 Mount a PVC into a Pod

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: app-storage
          mountPath: /usr/share/nginx/html/data
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: postgres-data
```

This is a storage illustration; a real database should use a
database-specific Deployment or StatefulSet and a compatible storage
setup.

### 16.7 Docker volume vs Kubernetes PV/PVC

  Docker Compose                Kubernetes
  ----------------------------- --------------------------------------------
  Named volume                  PV/PVC-backed storage
  Bind mount                    HostPath or another suitable volume source
  Temporary container storage   `emptyDir`
  Volume declaration            PVC and often StorageClass

Kubernetes storage is designed to work across a cluster. A local
development cluster may provide only local or host-backed storage.
Production storage must be designed for the cluster's infrastructure,
availability, performance, backup, and recovery requirements.

------------------------------------------------------------------------

## 17. StatefulSets: workloads with stable identity

A Deployment is usually suitable for stateless replicas. A StatefulSet
is designed for applications that need stable Pod identities and often
individual persistent storage.

Typical examples include some databases and clustered stateful systems.

A StatefulSet commonly works with a headless Service and
`volumeClaimTemplates`. It is not automatically a complete database
high-availability solution. Database replication, backups, failover,
upgrades, and recovery still need deliberate design.

------------------------------------------------------------------------

## 18. Health checks: startup, readiness, and liveness probes

Kubernetes probes help it understand application health.

  Probe       Question it answers
  ----------- ---------------------------------------------------------
  Startup     Has this application finished starting?
  Readiness   Should this Pod receive Service traffic now?
  Liveness    Is this container stuck or unhealthy enough to restart?

Example:

``` yaml
containers:
  - name: backend
    image: example/backend:1.0
    ports:
      - containerPort: 8000
    startupProbe:
      httpGet:
        path: /health/
        port: 8000
      failureThreshold: 30
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready/
        port: 8000
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /health/
        port: 8000
      periodSeconds: 10
```

The application must actually implement the paths used by the probes. A
liveness probe should not fail simply because a temporary external
dependency is unavailable; otherwise Kubernetes may restart a healthy
process unnecessarily.

------------------------------------------------------------------------

## 19. Resource requests and limits

Kubernetes uses resource requests and limits to schedule and constrain
workloads.

-   Request: the amount used for scheduling decisions.
-   Limit: the maximum amount the container is allowed to use for a
    resource, subject to the resource type and runtime behavior.

Example:

``` yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

CPU `100m` means one tenth of a CPU core. `Mi` is a binary memory unit.

A memory limit that is too low can cause out-of-memory termination. CPU
limits can throttle a container. Set values based on measurement, not
guesswork.

------------------------------------------------------------------------

## 20. Ingress and Gateway: incoming HTTP traffic

A Service provides a stable endpoint inside the cluster. To route
external HTTP/HTTPS traffic to Services, clusters commonly use an
Ingress Controller or a Gateway implementation.

### 20.1 Ingress is not the controller

-   Ingress: a Kubernetes API resource describing HTTP routing rules.
-   Ingress Controller: the running software that watches Ingress
    resources and implements the routing.

An Ingress resource alone does not make traffic flow. The cluster needs
a compatible controller.

### 20.2 Example Ingress

``` yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.test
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

This example assumes an Ingress Controller that recognizes the `nginx`
IngressClass and that both Services exist. The host name must resolve to
the controller's reachable address.

Kubernetes Gateway API is a newer, more expressive approach to traffic
routing. Which one you use depends on your cluster and controller
ecosystem.

------------------------------------------------------------------------

## 21. Kubernetes manages vs application owner configures

Kubernetes automates many operational tasks, but it does not make every
application decision for you.

  -----------------------------------------------------------------------
  Kubernetes can manage               You must design/configure
  ----------------------------------- -----------------------------------
  Scheduling Pods onto nodes          Correct application images

  Maintaining Deployment replica      Application code and business logic
  counts                              

  Replacing failed Pods through       Correct health endpoints and probes
  controllers                         

  Service discovery and stable        Which components should communicate
  Service endpoints                   

  Rolling updates and rollbacks       Safe schema migrations and
                                      compatibility

  ConfigMap and Secret distribution   Secure values, access policies,
                                      secret rotation

  Mounting configured storage         Storage class, capacity, backup and
                                      restore strategy

  Resource scheduling and enforcement Suitable CPU/memory requests and
                                      limits

  Network policy enforcement when     Network policies and firewall
  supported by the CNI                design

  Restarting containers under         Debugging application crashes
  configured policies                 

  Routing through configured          DNS, TLS certificates, routing
  Ingress/Gateway implementation      rules
  -----------------------------------------------------------------------

Kubernetes is a control system, not a replacement for application
engineering, security engineering, monitoring, or backups.

------------------------------------------------------------------------

## 22. Organizing Kubernetes files in an application project

A practical structure for a React + Django project could be:

``` text
shop-project/
├── frontend/
│   ├── Dockerfile
│   └── source-code...
├── backend/
│   ├── Dockerfile
│   └── source-code...
├── apache/                  # optional if Apache is your chosen edge proxy
├── compose.yaml             # local Docker Compose development
├── .env.example
└── k8s/
    ├── namespace.yaml
    ├── configmap.yaml
    ├── secret.example.yaml
    ├── frontend/
    │   ├── deployment.yaml
    │   └── service.yaml
    ├── backend/
    │   ├── deployment.yaml
    │   └── service.yaml
    ├── database/
    │   ├── statefulset.yaml
    │   ├── service.yaml
    │   └── pvc.yaml
    ├── redis/
    │   ├── deployment.yaml
    │   └── service.yaml
    └── ingress.yaml
```

This is one possible organization, not a mandatory Kubernetes layout.

For a production database, you may use a managed database outside
Kubernetes rather than running PostgreSQL inside the cluster. If running
it inside the cluster, plan StatefulSet or an appropriate operator,
storage, backup, restore, replication, upgrades, and security.

------------------------------------------------------------------------

## 23. A complete small Kubernetes example

This example deploys Nginx and exposes it internally with a Service. It
is a good first practical exercise before deploying a multi-component
application.

Save as `k8s/nginx.yaml`:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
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
          image: nginx:1.27
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

The `---` line separates two YAML documents in the same file.

Apply:

``` bash
kubectl apply -f k8s/nginx.yaml
```

Inspect:

``` bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
kubectl get services
```

Test from your computer:

``` bash
kubectl port-forward service/nginx-service 8080:80
```

Open `http://localhost:8080`.

In another terminal, scale the app:

``` bash
kubectl scale deployment nginx --replicas=3
kubectl get pods
```

Delete the example:

``` bash
kubectl delete -f k8s/nginx.yaml
```

------------------------------------------------------------------------

## 24. Troubleshooting commands

### Pod is not starting

``` bash
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

Common reasons:

-   Image name or tag is wrong.
-   Registry cannot be reached.
-   Container exits because of an application error.
-   Required environment variable is missing.
-   PVC is not bound.
-   Resource requests cannot be scheduled.
-   Probe configuration is incorrect.

### Service does not reach Pods

``` bash
kubectl get service
kubectl describe service <service-name>
kubectl get endpointslices
kubectl get pods --show-labels
```

Check that the Service selector matches the Pod labels and that
`targetPort` matches the application's listening port.

### Deployment is not ready

``` bash
kubectl rollout status deployment/<deployment-name>
kubectl describe deployment <deployment-name>
kubectl get replicasets
kubectl get pods
```

### Cluster and node checks

``` bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get pods -A
```

------------------------------------------------------------------------

# Part III --- A practical learning sequence

## 25. Learn in this order

1.  Docker image vs container.
2.  Docker networks and service-name DNS.
3.  Volumes, bind mounts, and persistence.
4.  Environment variables and `.env`.
5.  `ports` vs `expose`.
6.  Docker Compose project structure.
7.  Kubernetes cluster and node architecture.
8.  kubectl and kubeconfig.
9.  YAML manifests and namespaces.
10. Pods and Deployments.
11. Services and DNS.
12. ConfigMaps and Secrets.
13. Volumes, PVs, PVCs, and StorageClasses.
14. Probes and resource requests/limits.
15. Ingress/Gateway and TLS.
16. StatefulSets and Jobs.
17. RBAC, ServiceAccounts, and NetworkPolicies.
18. Helm, Kustomize, observability, backups, and production operations.

## 26. Production topics to learn after the foundations

-   **RBAC:** controls who can perform which actions on Kubernetes
    resources.
-   **ServiceAccounts:** identities used by workloads and automation.
-   **NetworkPolicies:** restrict Pod traffic when supported by the
    network plugin.
-   **Helm:** packages and templates Kubernetes applications as charts.
-   **Kustomize:** customizes Kubernetes YAML for different
    environments.
-   **HPA:** Horizontal Pod Autoscaler adjusts replicas based on
    configured metrics.
-   **PDB:** PodDisruptionBudget limits voluntary disruptions to an
    application.
-   **TLS and certificates:** protect network traffic.
-   **Monitoring:** observe CPU, memory, latency, errors, and
    application health.
-   **Logging:** collect and inspect application and platform logs.
-   **Backups:** protect persistent data and test restores.
-   **CI/CD:** build, scan, publish, and deploy versioned images.
-   **Cluster upgrades:** plan version compatibility, backups, and
    controlled upgrades.

------------------------------------------------------------------------

# Final mental model

``` text
SOURCE CODE
    |
    v
BUILD IMAGE
    |
    v
PUSH IMAGE TO REGISTRY
    |
    v
KUBERNETES MANIFESTS
    |
    v
kubectl apply
    |
    v
KUBERNETES API SERVER
    |
    v
DEPLOYMENT CONTROLLER
    |
    v
REPLICASET
    |
    v
PODS ON NODES
    |
    v
SERVICE PROVIDES STABLE NETWORK ACCESS
    |
    v
INGRESS / GATEWAY PROVIDES INCOMING HTTP ROUTING
```

Remember these distinctions:

-   An **image** packages the application.
-   A **container** is a running instance of an image.
-   A **volume** provides storage.
-   A **network** enables communication.
-   A **Pod** is Kubernetes' smallest deployable unit.
-   A **Deployment** manages replicated stateless Pods.
-   A **Service** provides stable network access to selected Pods.
-   A **ConfigMap** stores non-secret configuration.
-   A **Secret** stores sensitive configuration, subject to proper
    security controls.
-   A **PVC** requests persistent storage.
-   An **Ingress/Gateway** handles configured incoming traffic through
    an implementation.

The most important operating principle in Kubernetes is the desired
state: you declare what you want, and Kubernetes controllers continually
work to make the actual cluster state match that declaration.
