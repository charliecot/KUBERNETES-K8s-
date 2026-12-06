# Docker Compose: A Step-by-Step Practical Guide

## Starting with Dockerfiles, then Compose, services, volumes, networks, persistence, naming, and common options

**Learning goal:** Understand how to describe and run a multi-container
application with Docker Compose, rather than memorising YAML examples.

The running example is a React + Django application. Apache will run in
its own container as a reverse proxy. Django, React, PostgreSQL, and
Redis remain separate services. We will build the ideas gradually,
beginning with a basic Dockerfile before introducing Compose.

> Version note: Compose examples use the modern Compose Specification
> and the `docker compose` command (with a space). Docker Compose
> features can vary with Docker Compose version and platform. Check
> `docker compose version` and the official documentation for
> version-specific behaviour.

------------------------------------------------------------------------

# Part 1 --- Before Docker Compose: understand the Dockerfile

## 1. What problem does a Dockerfile solve?

A Dockerfile is a set of instructions used to build an image.

An image is a packaged filesystem and runtime configuration. A container
is an instance created from an image.

``` text
Dockerfile  --docker build-->  Image  --docker run-->  Container
```

Example:

``` text
Dockerfile
   |
   | docker build
   v
my-web-image:1.0
   |
   | docker run
   v
running container
```

A Dockerfile does **not** normally define your whole multi-container
application. It describes how to build one image.

Docker Compose describes how multiple services should be built,
configured, networked, and run together.

## 2. A first Dockerfile

Create a folder:

``` text
hello-docker/
├── Dockerfile
└── index.html
```

`index.html`:

``` html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Docker learning</title>
</head>
<body>
    <h1>Hello from my container!</h1>
</body>
</html>
```

`Dockerfile`:

``` dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Build the image:

``` bash
docker build -t hello-web:1.0 .
```

Run a container:

``` bash
docker run -d --name hello-web-container -p 8080:80 hello-web:1.0
```

Open:

``` text
http://localhost:8080
```

### Understand every Dockerfile instruction

  -----------------------------------------------------------------------
  Instruction                         Meaning
  ----------------------------------- -----------------------------------
  `FROM`                              Selects the base image and starts a
                                      build stage

  `WORKDIR`                           Sets the working directory for
                                      later build instructions

  `COPY`                              Copies files from the build context
                                      into the image

  `ADD`                               Copies files and has additional
                                      features; prefer `COPY` for
                                      ordinary copying

  `RUN`                               Executes a command while building
                                      the image

  `ENV`                               Sets environment variables in the
                                      image/container environment

  `ARG`                               Defines a build-time variable

  `EXPOSE`                            Documents the port the application
                                      is expected to listen on; does not
                                      publish it

  `USER`                              Selects the user for later build
                                      instructions and the default
                                      runtime user

  `CMD`                               Supplies the default
                                      command/arguments when the
                                      container starts

  `ENTRYPOINT`                        Defines the main executable for the
                                      container

  `VOLUME`                            Declares a mount point; does not by
                                      itself provide a complete
                                      persistence/backup strategy

  `LABEL`                             Adds metadata to the image

  `HEALTHCHECK`                       Defines a command Docker can use to
                                      assess container health

  `SHELL`                             Changes the shell used for
                                      shell-form commands

  `STOPSIGNAL`                        Sets the signal used to stop the
                                      container

  `ONBUILD`                           Adds a trigger instruction for
                                      downstream builds
  -----------------------------------------------------------------------

Not every instruction is needed in every Dockerfile.

### `FROM`

``` dockerfile
FROM python:3.12-slim
```

This chooses a base image. The image supplies an operating-system
userspace and Python runtime.

`FROM` can also start a named build stage:

``` dockerfile
FROM node:22-alpine AS frontend-build
```

### `WORKDIR`

``` dockerfile
WORKDIR /app
```

Creates the directory if necessary and makes it the working directory
for later instructions.

It is similar to:

``` bash
mkdir -p /app
cd /app
```

but applies to subsequent Dockerfile instructions.

### `COPY`

``` dockerfile
COPY requirements.txt .
COPY . .
```

Copies files from the build context into the image. The dot destination
means the current `WORKDIR`.

### `RUN`

``` dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

Runs during image building, not each time the container starts.

### `ENV` versus `ARG`

``` dockerfile
ARG APP_VERSION=1.0
ENV PYTHONUNBUFFERED=1
```

-   `ARG` is available during build. It is not automatically a runtime
    environment variable.
-   `ENV` becomes part of the image configuration and is available at
    runtime unless overridden.

Do not put passwords, API keys, or other secrets in `ARG` or `ENV` in a
Dockerfile. Build arguments and image metadata/layers can expose values.
Use runtime secrets or a secure secret manager.

### `CMD` versus `ENTRYPOINT`

``` dockerfile
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

`CMD` provides the default command. It can be replaced by a command
supplied to `docker run`.

``` dockerfile
ENTRYPOINT ["python"]
CMD ["manage.py", "runserver", "0.0.0.0:8000"]
```

Together, the container's default command becomes:

``` bash
python manage.py runserver 0.0.0.0:8000
```

The exec/JSON form is generally preferred because it avoids an extra
shell process and handles signals more predictably.

### `EXPOSE` versus `-p`

Dockerfile:

``` dockerfile
EXPOSE 8000
```

Runtime:

``` bash
docker run -p 8000:8000 my-django-image
```

These are different:

-   `EXPOSE` documents the intended container port.
-   `-p` publishes a port from the container onto the host.

Compose equivalent:

``` yaml
ports:
  - "8000:8000"
```

### `.dockerignore`

Create `.dockerignore` beside your Dockerfile:

``` text
.venv/
venv/
__pycache__/
*.py[cod]
.git/
.env
node_modules/
dist/
coverage/
```

It excludes matching files from the build context. This can make builds
faster and prevent unnecessary files or local secrets from being sent to
the builder.

Be careful: if your Dockerfile needs a file, do not exclude it.

------------------------------------------------------------------------

# Part 2 --- Build Dockerfiles for the example application

## 3. Django Dockerfile (learning example)

Possible folder:

``` text
project/
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── requirements.txt
│   ├── manage.py
│   └── config/
│       └── wsgi.py
└── ...
```

Example `backend/Dockerfile`:

``` dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

Explanation:

1.  `FROM` selects Python.
2.  `ENV` avoids writing `.pyc` files and makes Python output appear
    promptly in logs.
3.  `WORKDIR` sets `/app`.
4.  `COPY requirements.txt .` copies dependencies first.
5.  `RUN` installs dependencies.
6.  `COPY . .` copies the application.
7.  `EXPOSE` documents port 8000.
8.  `CMD` starts Gunicorn listening on all container interfaces.

Replace `config.wsgi:application` with your actual Django WSGI module.
For development, you might use Django's development server, but do not
use `runserver` as the production server.

A possible `.dockerignore`:

``` text
.venv/
venv/
__pycache__/
*.pyc
.git/
.env
media/
staticfiles/
```

Only exclude `media/` or `staticfiles/` if your build genuinely should
not contain them. User uploads should normally be persisted separately
from the image.

## 4. React Dockerfile (production build example)

This example builds React with Node and serves the generated static site
using Nginx. It is a multi-stage Dockerfile: the first stage builds; the
second stage serves the output.

`frontend/Dockerfile`:

``` dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine AS runtime

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

If your frontend build output is `build/` rather than `dist/`, change
the copy source. Vite normally produces `dist/`.

React client-side routing may need an Nginx fallback to `index.html`,
for example:

``` nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

This Nginx configuration belongs to the React container. Apache in front
of it can route requests to the React service.

Possible `frontend/.dockerignore`:

``` text
node_modules/
dist/
build/
.git/
.env
```

Do not exclude files required to build the frontend.

------------------------------------------------------------------------

# Part 3 --- What Docker Compose is

## 5. Definition

Docker Compose is a tool for defining and running multi-container
applications.

Instead of typing several long `docker run` commands, you describe the
application's services in a YAML file, commonly named:

``` text
compose.yaml
```

Then start the application with:

``` bash
docker compose up
```

Compose can manage:

-   Services/containers
-   Image builds
-   Port publishing
-   Environment variables
-   Volumes and bind mounts
-   Networks
-   Health checks and dependency conditions
-   Secrets and configs (depending on Compose implementation/platform)
-   Profiles
-   Resource and runtime settings
-   Development watch/synchronisation features in supported versions

## 6. Compose file naming

Common filenames:

``` text
compose.yaml
compose.yml
docker-compose.yaml
docker-compose.yml
```

Modern Docker documentation recommends `compose.yaml`.

By default, Compose looks for a Compose file in the current directory
and parent directories. You can specify a file explicitly:

``` bash
docker compose -f compose.yaml up
```

You can also combine files:

``` bash
docker compose -f compose.yaml -f compose.production.yaml up -d
```

Later files override or extend earlier configuration according to
Compose merge rules.

## 7. YAML basics before Compose

YAML uses indentation to express structure. Spaces matter; use
consistent spaces (commonly two). Do not use tabs for indentation.

Example:

``` yaml
services:
  django:
    image: my-django-image
    ports:
      - "8000:8000"
```

Meaning:

-   `services` is a top-level mapping.
-   `django` is a key under `services`.
-   `image` and `ports` are properties of that service.
-   `ports` is a list.

These two forms represent the same YAML mapping:

``` yaml
image: nginx:alpine
```

``` yaml
"image": "nginx:alpine"
```

Quote port mappings because YAML may otherwise interpret colon-separated
values unexpectedly.

YAML comments start with `#`:

``` yaml
# This is a comment
```

------------------------------------------------------------------------

# Part 4 --- Understand the Compose file structure

## 8. Top-level keys

A Compose file can contain several top-level sections:

``` yaml
name: nzegge-shop

services:
  # Application services go here.

networks:
  # Network definitions go here.

volumes:
  # Named volume definitions go here.

configs:
  # Non-secret configuration definitions go here.

secrets:
  # Sensitive values or files go here.
```

Other top-level features may be available depending on the Compose
Specification and Compose version. `services`, `networks`, `volumes`,
`configs`, and `secrets` are central concepts.

### `name`

``` yaml
name: nzegge-shop
```

Sets the Compose project name. It is used as part of the default
resource naming scheme.

If omitted, Compose normally derives a project name from the project
directory or an explicit CLI/environment setting.

You can override the project name:

``` bash
docker compose -p nzegge-shop up -d
```

### `services`

``` yaml
services:
  django:
    image: my-django-image
```

Defines the application's services. A service is a description of how to
run one or more containers of a particular application component.

The key `django` is the service name. On a shared Compose network, other
services can normally use `django` as the DNS hostname.

### `networks`

Defines networks that services can join. Networks provide connectivity
and isolation.

### `volumes`

Defines named volumes that services can mount. Named volumes are
commonly used for data that must survive container replacement.

### `configs`

Defines non-secret configuration data for services in Compose
implementations that support it. Do not treat configs as a safe place
for passwords.

### `secrets`

Defines sensitive values/files for services. Support and delivery
details depend on the Compose implementation and platform. For local
Compose, file-backed secrets are commonly mounted into containers; they
are not a substitute for a managed production secrets system.

------------------------------------------------------------------------

# Part 5 --- Services: the most important Compose section

## 9. What is a service?

A service describes one component of the application and how Compose
should run it.

Example:

``` yaml
services:
  django:
    build: ./backend
    command: gunicorn config.wsgi:application --bind 0.0.0.0:8000
    ports:
      - "8000:8000"
```

Here, `django` is the service name. Compose creates and manages a
container for that service.

A service can have more than one replica in supported configurations.
Therefore, a service is not conceptually identical to one specific
container.

## 10. `image`

``` yaml
services:
  apache:
    image: httpd:2.4
```

Uses an existing image.

Common image forms:

``` yaml
image: nginx
image: nginx:alpine
image: postgres:17
image: username/my-app:1.0
image: ghcr.io/example/my-app:latest
```

General format:

``` text
[registry/]repository[:tag]
```

-   Registry: where the image is stored.
-   Repository: image name.
-   Tag: version/variant label.

Avoid relying on `latest` for reproducible production deployments.
Prefer a deliberate version tag and, where appropriate, an immutable
digest.

## 11. `build`

``` yaml
services:
  django:
    build: ./backend
```

Tells Compose to build an image from a build context.

The build context is the directory whose files are available to Docker
during the build. The Dockerfile is normally in that directory.

More explicit form:

``` yaml
services:
  django:
    build:
      context: ./backend
      dockerfile: Dockerfile
```

Useful `build` options include:

  -----------------------------------------------------------------------
  Option                              Meaning
  ----------------------------------- -----------------------------------
  `context`                           Build context directory or
                                      supported remote context

  `dockerfile`                        Dockerfile path, relative to the
                                      context unless otherwise specified

  `target`                            Named build stage to build

  `args`                              Build-time arguments

  `cache_from` / `cache_to`           Build cache sources/destinations
                                      where supported

  `labels`                            Image labels

  `network`                           Network used for build-time
                                      networking

  `platforms`                         Target platforms when supported by
                                      the builder

  `ssh`                               SSH forwarding to build steps

  `secrets`                           Build secrets for
                                      BuildKit-supported builds

  `additional_contexts`               Additional named build contexts

  `pull`                              Whether to attempt pulling a newer
                                      base image

  `no_cache`                          Disable build cache

  `tags`                              Additional image tags in supported
                                      Compose versions
  -----------------------------------------------------------------------

Example:

``` yaml
services:
  django:
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: runtime
      args:
        APP_ENV: production
```

A build argument must be declared with `ARG` in the Dockerfile if the
build needs it.

## 12. `container_name`

``` yaml
services:
  django:
    image: my-django-image
    container_name: django-container
```

Sets an explicit container name.

Important distinctions:

-   `django` (under `services`) is the Compose service name.
-   `django-container` is the explicit Docker container name.
-   Other services should normally use the service name `django` for
    DNS, not depend on a custom container name.

`container_name` is often unnecessary. It can prevent Compose from
scaling a service to multiple containers because container names must be
unique.

## 13. `command`

``` yaml
command: gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

Overrides the image's default `CMD`.

List form:

``` yaml
command: ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

List/exec form makes argument boundaries explicit. Understand how the
image's `ENTRYPOINT` combines with the Compose command.

## 14. `entrypoint`

``` yaml
entrypoint: ["/app/entrypoint.sh"]
```

Overrides the image's `ENTRYPOINT`.

Use it when you need to replace the main executable or startup wrapper.
It is different from `command`, which generally replaces the default
command/arguments.

## 15. `ports`

``` yaml
ports:
  - "8000:8000"
```

Publishes a container port on the host.

General short syntax:

``` text
[HOST_IP:]HOST_PORT:CONTAINER_PORT[/PROTOCOL]
```

Examples:

``` yaml
ports:
  - "8000:8000"
  - "127.0.0.1:8001:8000"
  - "8080:80/tcp"
  - "443:443"
```

Interpretation:

-   `"8000:8000"`: host port 8000 forwards to container port 8000.
-   `"127.0.0.1:8001:8000"`: only host loopback port 8001 is published
    to container port 8000.
-   `"8080:80/tcp"`: TCP is explicit.

Long syntax offers additional options:

``` yaml
ports:
  - target: 8000
    published: "8000"
    host_ip: 127.0.0.1
    protocol: tcp
```

Common fields:

-   `target`: container port.
-   `published`: host port (often represented as a string).
-   `host_ip`: host interface address to bind.
-   `protocol`: `tcp` or `udp`.
-   `mode`: publication mode in implementations that support it.

### `ports` versus `expose`

``` yaml
expose:
  - "8000"
```

`expose` documents/makes a container port available to other containers
on connected networks; it does not publish the port on the host.

Containers sharing a user-defined network can generally connect to a
listening container port even without an `expose` declaration. `expose`
is not a firewall rule.

Use `ports` when a host/external client must connect through a published
port. In the example architecture, Apache publishes 80/443; Django and
React can remain internal.

## 16. `environment`

Sets environment variables in the container:

``` yaml
environment:
  DEBUG: "False"
  DJANGO_SETTINGS_MODULE: config.settings
  DB_HOST: db
  DB_PORT: "5432"
```

List form is also possible:

``` yaml
environment:
  - DEBUG=False
  - DB_HOST=db
```

Use quotes for values that should unambiguously be strings, especially
booleans, numbers, and values with special YAML meaning.

Environment variables are configuration, not a secure secret store. Do
not commit real passwords or API keys into a Compose file.

## 17. `env_file`

Loads environment variables from a file:

``` yaml
env_file:
  - ./backend/.env
```

Multiple files can be listed:

``` yaml
env_file:
  - ./common.env
  - ./backend.env
```

Later files can override earlier values for duplicate keys. Explicit
`environment` values take precedence over values from `env_file`.

An `.env` file used for Compose variable interpolation is not
automatically the same thing as a service's `env_file`. See Part 11.

## 18. `working_dir`

``` yaml
working_dir: /app
```

Sets the working directory inside the container when its command runs.
This can override the image's configured working directory.

## 19. `user`

``` yaml
user: "1000:1000"
```

Runs the process as a user/group ID inside the container, when supported
by the image and platform.

The process needs suitable file permissions. Do not assume host and
container user IDs are identical.

## 20. `restart`

``` yaml
restart: unless-stopped
```

Controls restart behaviour.

Common values:

  -----------------------------------------------------------------------
  Value                               Meaning
  ----------------------------------- -----------------------------------
  `no`                                Do not automatically restart
                                      (default)

  `always`                            Always attempt restart after exit;
                                      Docker daemon restart behaviour
                                      also applies

  `on-failure`                        Restart after a non-zero exit; can
                                      include a retry limit in supported
                                      syntax

  `unless-stopped`                    Restart unless the
                                      service/container was explicitly
                                      stopped
  -----------------------------------------------------------------------

Example with retry limit:

``` yaml
restart: on-failure:5
```

Restart policy is not a health check and does not fix an application
that is running but malfunctioning.

## 21. `depends_on`

Simple form:

``` yaml
depends_on:
  - db
```

This controls startup/shutdown ordering. It does **not** by itself
guarantee that the database is ready to accept connections.

Long form:

``` yaml
depends_on:
  db:
    condition: service_healthy
```

Common conditions:

-   `service_started`: dependency has been started.
-   `service_healthy`: dependency's health check has passed.
-   `service_completed_successfully`: dependency's one-shot task exited
    successfully.

Example:

``` yaml
services:
  db:
    image: postgres:17
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 10

  django:
    build: ./backend
    depends_on:
      db:
        condition: service_healthy
```

The `$$` escapes Compose interpolation so the variable reference is
passed to the container shell. Confirm the exact health-check command
works in the chosen image.

Applications should still handle temporary database/network failures and
reconnect or retry appropriately.

Long-form `depends_on` also has optional fields such as `restart` and
`required` in supported Compose versions. Check the installed Compose
reference before relying on newer fields.

## 22. `healthcheck`

Defines how Docker checks whether a container is healthy.

``` yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8000/health/"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 20s
```

Common options:

  Option             Meaning
  ------------------ ----------------------------------------------
  `test`             Command used to test health
  `interval`         Time between checks
  `timeout`          Maximum time for one check
  `retries`          Consecutive failures before unhealthy
  `start_period`     Startup grace period
  `start_interval`   Startup check interval in supported versions

`test` forms:

``` yaml
test: ["CMD", "executable", "arg1"]
test: ["CMD-SHELL", "command using shell syntax"]
test: ["NONE"]
```

A `curl` health check only works if curl exists in the image. Use a test
command that is actually installed. Health status does not automatically
restart a container merely because it becomes unhealthy.

## 23. `logging`

Example:

``` yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```

Controls the container logging driver and its options. Available drivers
depend on Docker Engine and platform. `json-file` is a common default on
many Docker installations.

## 24. `labels`

Adds metadata:

``` yaml
labels:
  com.example.application: "shop"
  com.example.component: "backend"
```

Labels can be used by tools, monitoring, reverse proxies, and operators
to identify resources.

## 25. `init`

``` yaml
init: true
```

Runs a small init process inside the container to help forward signals
and reap child processes. It can be useful for applications that spawn
child processes.

## 26. `read_only`

``` yaml
read_only: true
```

Makes the container's root filesystem read-only. The application may
still need writable mounted volumes or temporary filesystems.

Example:

``` yaml
read_only: true
tmpfs:
  - /tmp
```

Only enable this after identifying all locations the application needs
to write.

## 27. `tmpfs`

``` yaml
tmpfs:
  - /tmp
  - /run
```

Mounts temporary in-memory filesystems. Data in these mounts is not
persistent storage.

Long syntax may support size and mode options, depending on
Compose/Engine version.

## 28. `profiles`

Profiles let you make optional services active only when requested.

``` yaml
services:
  django:
    build: ./backend

  debug-tool:
    image: busybox
    profiles:
      - debug
```

Normal start:

``` bash
docker compose up -d
```

Start with the debug profile:

``` bash
docker compose --profile debug up -d
```

A service without a profile is normally part of the default application.
A profiled service is activated when its profile is selected or when it
is explicitly targeted, subject to Compose behaviour.

## 29. `platform`

``` yaml
platform: linux/amd64
```

Requests a platform for the service image/build, such as `linux/amd64`
or `linux/arm64`. It matters when host and image architectures differ.
Emulation may be required and can affect performance.

## 30. `pull_policy`

Controls image pulling behaviour, for example:

``` yaml
pull_policy: always
```

Other supported values include policies such as `never`, `missing`, and
time-based checks in supported Compose versions. The exact accepted
values and behaviour should be checked in the Compose reference.

## 31. `develop` and `watch`

Compose supports development workflows in current versions, including
file watching/synchronisation where supported:

``` yaml
services:
  frontend:
    build: ./frontend
    develop:
      watch:
        - action: sync
          path: ./frontend/src
          target: /app/src
```

This is only an illustrative pattern. The target path must match the
image's filesystem and the application must support the update workflow.
Check `docker compose watch` and the current Compose Develop
Specification for supported actions and options.

------------------------------------------------------------------------

# Part 6 --- Volumes and persistence (important)

## 32. Why do volumes exist?

A container's writable filesystem is normally tied to that container
instance. If you remove and recreate the container, changes stored only
in its writable layer are lost.

Example:

``` text
PostgreSQL container
    |
    +-- database files stored only in container layer
```

If the container is removed, that data may be lost.

A volume lets data live outside the lifecycle of an individual
container.

``` text
PostgreSQL container
    |
    +-- mounts named volume: postgres_data
                              |
                              +-- database files
```

The volume can be mounted by a replacement container.

**Persistence means data survives container replacement/removal as long
as the persistent storage resource itself is retained.** It does not
mean data is indestructible. Volumes can be deleted, disks can fail, and
data can be corrupted. Backups are still necessary.

## 33. The three common mount types

### A. Named volume

``` yaml
services:
  db:
    image: postgres:17
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

`postgres_data` is a named volume managed by Docker (unless configured
as external or with a different driver).

-   Left side: volume name.
-   Right side: path inside the container.

The database writes to `/var/lib/postgresql/data`; Docker stores those
files in the named volume.

Compose commonly prefixes the actual volume name with the project name.
If the project is `shop`, the actual volume may be `shop_postgres_data`.

Inspect:

``` bash
docker volume ls
docker volume inspect shop_postgres_data
```

### B. Bind mount

``` yaml
services:
  django:
    volumes:
      - ./backend:/app
```

A bind mount maps a specific host path into a container path.

-   `./backend`: directory on the host, relative to the Compose
    project/base file path.
-   `/app`: directory inside the container.

Useful for development: edit source code on the host and see the changes
inside the container.

Bind mounts are tied to a host path. They are not Docker-managed named
volumes.

Long syntax:

``` yaml
services:
  django:
    volumes:
      - type: bind
        source: ./backend
        target: /app
        read_only: false
```

Common bind options include:

-   `source`: host path.
-   `target`: container path.
-   `read_only`: mount read-only.
-   `bind.create_host_path`: whether Compose should create a missing
    source path in supported syntax.
-   `bind.propagation`: mount propagation setting on supported
    platforms.

Be aware of file-sharing and path-permission differences on Windows,
macOS, and Linux.

### C. tmpfs mount

``` yaml
services:
  django:
    tmpfs:
      - /tmp
```

A tmpfs mount stores temporary data in memory (subject to platform
behaviour). It is not a persistent data store. It is useful for
temporary files and sensitive transient data that should not be written
to the container's normal writable layer.

## 34. Short volume syntax

General form:

``` text
SOURCE:TARGET[:MODE]
```

Examples:

``` yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
  - ./backend:/app
  - ./config/settings.py:/app/config/settings.py:ro
```

Interpretation:

  ------------------------------------------------------------------------------------------------
  Example                                    Source            Destination       Meaning
  ------------------------------------------ ----------------- ----------------- -----------------
  `postgres_data:/var/lib/postgresql/data`   Named volume      Container path    Persistent
                                                                                 Docker-managed
                                                                                 storage

  `./backend:/app`                           Host directory    Container path    Bind mount for
                                                                                 source code

  `./settings.py:/app/settings.py:ro`        Host file         Container path    Read-only
                                                                                 configuration
                                                                                 file
  ------------------------------------------------------------------------------------------------

`ro` means read-only; `rw` means read-write (the usual default).

## 35. Long volume syntax

Named volume:

``` yaml
volumes:
  - type: volume
    source: postgres_data
    target: /var/lib/postgresql/data
    read_only: false
    volume:
      nocopy: false
```

Bind mount:

``` yaml
volumes:
  - type: bind
    source: ./apache
    target: /usr/local/apache2/conf/extra
    read_only: true
```

Tmpfs:

``` yaml
tmpfs:
  - /tmp
```

Long syntax is more verbose but makes the mount type and options
clearer.

## 36. Named volume declaration options

At the top level:

``` yaml
volumes:
  postgres_data:
    name: shop-postgres-data
    driver: local
```

Common volume fields:

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `name`                              Sets the actual volume name rather
                                      than relying on the generated
                                      project-prefixed name

  `driver`                            Selects the volume driver; `local`
                                      is the common default

  `driver_opts`                       Driver-specific options

  `external`                          Uses a volume managed outside this
                                      Compose project

  `labels`                            Adds metadata labels
  -----------------------------------------------------------------------

Example external volume:

``` yaml
volumes:
  postgres_data:
    external: true
    name: existing-postgres-data
```

Compose expects that volume to exist already. Create it if necessary:

``` bash
docker volume create existing-postgres-data
```

An external volume is not removed as a project-owned volume by
`docker compose down`.

## 37. Persistent versus non-persistent data

  -----------------------------------------------------------------------
  Storage location        Survives container      Typical use
                          recreation?             
  ----------------------- ----------------------- -----------------------
  Container writable      No, not when the        Temporary application
  layer                   container is removed    changes

  Named volume            Yes, until the volume   PostgreSQL data
                          is deleted or storage   
                          fails                   

  Bind mount              Data remains at host    Source code, config,
                          path                    host-managed files

  tmpfs                   No; temporary/in-memory Temporary runtime files

  Image filesystem        Yes as part of the      Application code and
                          image, but changes are  installed dependencies
                          not saved back to the   
                          image                   
  -----------------------------------------------------------------------

### Very important: `docker compose down`

``` bash
docker compose down
```

Stops and removes the Compose containers and default network, but
normally leaves named volumes intact.

### Very important: `docker compose down -v`

``` bash
docker compose down -v
```

Also removes named volumes declared by the Compose project (and
anonymous volumes attached to its containers). This can delete your
database data.

Do not run `down -v` casually on an application containing data you
need.

### Other volume commands

``` bash
docker volume ls
docker volume inspect postgres_data
docker volume create my-data
docker volume rm my-data
docker volume prune
```

`docker volume prune` removes unused volumes according to the command's
options/version. Inspect carefully before pruning.

## 38. PostgreSQL persistence example

``` yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: shop_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Why mount `/var/lib/postgresql/data`? It is the data directory used by
the selected official PostgreSQL image configuration. Check the
documentation for the exact image version and any `PGDATA`
customisation.

The password example uses Compose interpolation from an environment
variable. For real deployments, prefer a secret-management approach and
never commit a real password to source control.

## 39. Django media and static data

Example:

``` yaml
services:
  django:
    build: ./backend
    volumes:
      - django_media:/app/media
      - django_static:/app/staticfiles

volumes:
  django_media:
  django_static:
```

This persists files written into those container directories.

However, your actual Django `MEDIA_ROOT` and `STATIC_ROOT` must match
the mount targets. Static files are commonly collected with:

``` bash
python manage.py collectstatic
```

Decide which service serves those files. A volume only stores the files;
it does not automatically make them publicly available.

## 40. Development bind mount versus production image

Development example:

``` yaml
services:
  django:
    build: ./backend
    volumes:
      - ./backend:/app
```

This is convenient because source changes on the host appear inside the
container.

Production example:

``` yaml
services:
  django:
    build: ./backend
```

The application source is copied into the image at build time. Do not
mount the entire host source directory over `/app` in production unless
that is an intentional design: the mount can hide files already present
in the image.

------------------------------------------------------------------------

# Part 7 --- Networks

## 41. Why do Docker networks exist?

A Docker network lets containers communicate with each other. It can
also isolate groups of services.

Example:

``` text
web-network
  ├── apache
  ├── react
  └── django

data-network
  ├── django
  ├── postgres
  └── redis
```

Here Django joins both networks. Apache can reach Django and React, but
does not need direct access to PostgreSQL or Redis.

This is an example of network segmentation: give each service access
only to the networks it needs.

## 42. Default Compose network

If you do not declare networks, Compose normally creates a default
network for the project and attaches its services to it.

Services can resolve one another by service name.

Example:

``` yaml
services:
  django:
    image: my-django-image

  db:
    image: postgres:17
```

Django can connect to PostgreSQL using hostname `db` and the database's
internal port, usually `5432`:

``` text
DB_HOST=db
DB_PORT=5432
```

It does not need to use `localhost`.

## 43. Declare a network explicitly

``` yaml
services:
  apache:
    image: httpd:2.4
    networks:
      - web-network

  react:
    image: my-react-image
    networks:
      - web-network

  django:
    image: my-django-image
    networks:
      - web-network

networks:
  web-network:
    driver: bridge
```

`bridge` is the common local Docker network driver for containers on one
Docker host.

The network key `web-network` is the Compose network name within the
file. Compose normally creates a project-scoped Docker network based on
it.

## 44. Network options

Top-level network declaration:

``` yaml
networks:
  web-network:
    driver: bridge
    name: shop-web-network
    internal: false
    attachable: false
    labels:
      purpose: application
```

Common fields:

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `driver`                            Network driver, commonly `bridge`
                                      for local single-host Compose

  `name`                              Explicit actual Docker network name

  `external`                          Use a network created outside this
                                      Compose project

  `internal`                          Creates an internally isolated
                                      network without normal external
                                      connectivity

  `attachable`                        Allows standalone containers to
                                      attach to the network for supported
                                      drivers

  `ipam`                              Configures IP address
                                      management/subnets/gateways

  `labels`                            Adds metadata labels

  `driver_opts`                       Driver-specific options

  `enable_ipv6`                       Enables IPv6 where
                                      supported/configured
  -----------------------------------------------------------------------

Not every network driver supports every option. For ordinary local
Compose applications, a bridge network is usually enough.

## 45. Service-level network options

A service can join one or more networks:

``` yaml
services:
  django:
    networks:
      - web-network
      - data-network
```

A service can use an alias on a particular network:

``` yaml
services:
  django:
    networks:
      web-network:
        aliases:
          - api
```

Other containers on `web-network` can use `django` (the service name)
and may also use `api` (the network alias).

Service network options can include:

-   `aliases`: additional network-scoped DNS names.
-   `ipv4_address` / `ipv6_address`: static addresses when compatible
    IPAM settings are configured.
-   `priority`: influences network attachment ordering in supported
    versions.
-   `gw_priority`: selects the preferred default gateway in supported
    versions.

Prefer service-name DNS over static container IP addresses. Container
IPs can change when containers are recreated.

## 46. External network

If Apache, React, and Django are in separate Compose projects, they can
join a shared external network.

Create it once:

``` bash
docker network create shared-web
```

In each Compose file:

``` yaml
networks:
  shared-web:
    external: true
    name: shared-web
```

Attach the relevant service:

``` yaml
services:
  apache:
    image: httpd:2.4
    networks:
      - shared-web

networks:
  shared-web:
    external: true
    name: shared-web
```

Repeat the external network declaration in the other Compose project
files and attach their relevant services.

An external network must already exist. Compose will not create or
remove it as a project-owned network.

## 47. Network driver overview

  -----------------------------------------------------------------------
  Driver                              General purpose
  ----------------------------------- -----------------------------------
  `bridge`                            Containers on one Docker host;
                                      common for local Compose

  `host`                              Shares the host network namespace
                                      on supported Linux setups; port
                                      mapping behaviour differs

  `none`                              No normal external network
                                      connectivity

  `overlay`                           Multi-host container networking,
                                      commonly in Swarm environments

  `macvlan`                           Gives containers addresses on a
                                      physical network, subject to
                                      host/network support

  `ipvlan`                            Provides L2/L3 network integration
                                      depending on mode
  -----------------------------------------------------------------------

For learning Compose on Docker Desktop or a Linux server, begin with
`bridge`.

## 48. `ports` versus networks

A network enables container-to-container connectivity. A published port
enables host/external access.

Example:

``` yaml
services:
  apache:
    ports:
      - "80:80"

  django:
    expose:
      - "8000"
```

Apache can connect to `django:8000` over their shared network. A browser
outside Docker cannot normally connect to `django:8000` unless the port
is published or another access path exists.

------------------------------------------------------------------------

# Part 8 --- Naming conventions: avoid confusion

## 49. The different names in Compose

Consider:

``` yaml
name: shop

services:
  django:
    container_name: shop-django
    image: my-django-image
    networks:
      - backend-network

  db:
    image: postgres:17
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend-network

volumes:
  postgres_data:

networks:
  backend-network:
```

These names mean different things:

  Name                         What it identifies
  ---------------------------- ---------------------------------------------
  `shop`                       Compose project name
  `django`                     Compose service name
  `shop-django`                Explicit container name
  `db`                         Compose service name and usual DNS hostname
  `postgres_data`              Compose logical volume key
  `backend-network`            Compose logical network key
  `/var/lib/postgresql/data`   Path inside the PostgreSQL container

Compose may generate actual resource names using the project name. For
example:

``` text
shop_postgres_data
shop_backend-network
```

The exact generated names can be affected by explicit `name`, project
name, and Compose settings.

## 50. Recommended naming style

Use lowercase names and hyphens for readability:

``` text
Project:        shop
Services:       apache, frontend, backend, db, redis, worker
Volumes:        postgres_data, django_media, redis_data
Networks:       proxy-network, app-network, data-network
Container names: usually omit explicit container_name
```

For service names, choose names based on their role:

-   `frontend` or `react`
-   `backend` or `django`
-   `db` or `postgres`
-   `cache` or `redis`
-   `proxy` or `apache`
-   `worker` for a background worker

Use the same names consistently in configuration. If Compose service is
`backend`, Apache should use `http://backend:8000`, not
`http://django:8000`, unless `django` is also a network alias.

## 51. Do not confuse these four things

``` yaml
services:
  django:                         # 1. Compose service name
    container_name: my-django     # 2. Explicit Docker container name
    image: my-django-image        # 3. Image name
    volumes:
      - django_media:/app/media   # 4. Named volume -> container path

volumes:
  django_media:
```

The left side of the volume short syntax is the source. The right side
is the target path inside the container.

------------------------------------------------------------------------

# Part 9 --- A complete Compose example for Apache + React + Django + PostgreSQL + Redis

## 52. Project folder structure

``` text
shop-deployment/
├── compose.yaml
├── .env
├── .env.example
├── .gitignore
│
├── apache/
│   ├── Dockerfile
│   ├── httpd.conf
│   └── httpd-vhosts.conf
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── src/
│
└── backend/
    ├── Dockerfile
    ├── requirements.txt
    ├── manage.py
    └── config/
        └── wsgi.py
```

This is a sample layout. If you already have separate repositories or
directories, adjust the build contexts.

## 53. Apache Dockerfile

`apache/Dockerfile`:

``` dockerfile
FROM httpd:2.4

COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY httpd-vhosts.conf /usr/local/apache2/conf/extra/httpd-vhosts.conf

EXPOSE 80
```

`apache/httpd.conf` must load the required modules and include the
virtual-host file. For example, start from the image's existing
configuration and enable the needed `LoadModule` directives rather than
replacing the entire file with only a few lines.

`apache/httpd-vhosts.conf`:

``` apache
<VirtualHost *:80>
    ServerName nzeggecharles.org

    ProxyRequests Off
    ProxyPreserveHost On

    ProxyPass        /api/ http://django:8000/api/
    ProxyPassReverse /api/ http://django:8000/api/

    ProxyPass        /admin/ http://django:8000/admin/
    ProxyPassReverse /admin/ http://django:8000/admin/

    ProxyPass        / http://react:80/
    ProxyPassReverse / http://react:80/
</VirtualHost>
```

The React container's web server must listen on port 80. Django/Gunicorn
must listen on `0.0.0.0:8000`.

## 54. Example `.env`

``` dotenv
POSTGRES_DB=shop
POSTGRES_USER=shop_user
POSTGRES_PASSWORD=replace-this-with-a-strong-secret

DJANGO_DEBUG=False
DJANGO_SECRET_KEY=replace-this-with-a-long-random-secret
```

Use a real secure secret-generation process. This file is illustrative,
not a recommendation to commit secrets.

`.gitignore`:

``` text
.env
*.pem
*.key
```

## 55. Compose file

`compose.yaml`:

``` yaml
name: shop

services:
  apache:
    build:
      context: ./apache
    ports:
      - "80:80"
    depends_on:
      - react
      - django
    networks:
      - proxy-network

  react:
    build:
      context: ./frontend
    expose:
      - "80"
    networks:
      - proxy-network

  django:
    build:
      context: ./backend
    command:
      - gunicorn
      - config.wsgi:application
      - --bind
      - 0.0.0.0:8000
    environment:
      DJANGO_DEBUG: ${DJANGO_DEBUG}
      DJANGO_SECRET_KEY: ${DJANGO_SECRET_KEY}
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: ${POSTGRES_DB}
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    expose:
      - "8000"
    networks:
      - proxy-network
      - data-network
    volumes:
      - django_media:/app/media

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 10
    networks:
      - data-network

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    networks:
      - data-network

networks:
  proxy-network:
    driver: bridge

  data-network:
    driver: bridge
    internal: true

volumes:
  postgres_data:
  django_media:
  redis_data:
```

### Understand the network design

-   Apache joins `proxy-network` so it can reach React and Django.
-   React joins `proxy-network`.
-   Django joins both networks so it can receive requests from Apache
    and connect to database/cache services.
-   PostgreSQL and Redis join `data-network`.
-   Apache does not join `data-network`, so it has no direct network
    connection to PostgreSQL or Redis.
-   `data-network` is marked internal to isolate it from normal external
    connectivity. Confirm this matches your operational requirements
    before using it.

The example omits Celery, HTTPS, static-file serving, migrations,
backups, and production secret management. Add those deliberately rather
than assuming Compose handles them automatically.

------------------------------------------------------------------------

# Part 10 --- Compose commands and what they do

## 56. Validate and inspect

``` bash
docker compose config
```

Parses and renders the Compose configuration, including interpolation
and file merges. Be careful: rendered output can reveal interpolated
secrets.

``` bash
docker compose config --services
docker compose config --volumes
docker compose config --networks
```

These list service, volume, and network definitions.

## 57. Start and stop

``` bash
docker compose up
```

Creates/starts the services and attaches to their logs.

``` bash
docker compose up -d
```

Runs in detached/background mode.

``` bash
docker compose down
```

Stops and removes project containers and networks. Named volumes
normally remain.

``` bash
docker compose stop
docker compose start
```

Stop services without removing them; start stopped services.

``` bash
docker compose restart
```

Restart services.

## 58. Build

``` bash
docker compose build
docker compose build --no-cache
docker compose up --build
```

-   `build`: build service images.
-   `--no-cache`: do not use the build cache.
-   `up --build`: build before starting.

## 59. Logs and status

``` bash
docker compose ps
docker compose logs
docker compose logs -f
docker compose logs -f django
```

-   `ps`: show project containers.
-   `logs`: show logs.
-   `-f`: follow logs.
-   Add a service name to focus on one service.

## 60. Execute commands

``` bash
docker compose exec django python manage.py check
docker compose exec django python manage.py migrate
docker compose exec db psql -U shop_user -d shop
```

`exec` runs a command in an already-running service container.

For a one-off container:

``` bash
docker compose run --rm django python manage.py check
```

`run` creates a one-off container for the service. It does not have
exactly the same port-publishing behaviour as `up`; use
`--service-ports` if you specifically need the service's configured
ports published.

## 61. Other useful commands

``` bash
docker compose pull
docker compose push
docker compose top
docker compose images
docker compose rm
docker compose kill
docker compose pause
docker compose unpause
```

Use `docker compose help` to inspect commands and available options for
your installed version.

------------------------------------------------------------------------

# Part 11 --- `.env`, interpolation, and service environment

## 62. The `.env` file used for Compose interpolation

A `.env` file next to the Compose file can supply values used to
substitute `${VARIABLE}` expressions:

`.env`:

``` dotenv
POSTGRES_DB=shop
POSTGRES_USER=shop_user
POSTGRES_PASSWORD=some-value
```

`compose.yaml`:

``` yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

There are two separate steps:

1.  Compose reads/interpolates the variable from its environment or
    interpolation `.env` source.
2.  Compose puts the resolved value into the service's container
    environment because it appears under `environment`.

Simply having a `.env` file does not mean every variable is
automatically passed into every container.

## 63. `env_file` versus `.env`

  ---------------------------------------------------------------------------
  Feature                 `.env` for              Service `env_file`
                          interpolation           
  ----------------------- ----------------------- ---------------------------
  Main purpose            Substitute `${NAME}` in Populate a service's
                          Compose YAML            environment

  Declared where?         Commonly next to        Under a service
                          Compose file or         
                          selected with CLI       
                          options                 

  Automatically sent to   No                      Sent to the service that
  every container?                                declares it

  Example                 `${POSTGRES_DB}`        `env_file: ./backend.env`
  ---------------------------------------------------------------------------

Example:

``` yaml
services:
  django:
    env_file:
      - ./backend.env
```

Use `.env.example` as a safe template without real secrets. Keep the
real `.env` out of version control.

------------------------------------------------------------------------

# Part 12 --- Common confusions and mistakes

## 64. `build` versus `image`

``` yaml
services:
  django:
    build: ./backend
```

Build an image from a Dockerfile.

``` yaml
services:
  db:
    image: postgres:17
```

Use an existing image.

You can use both:

``` yaml
services:
  django:
    build: ./backend
    image: my-django-app:1.0
```

This builds from the specified context and tags the resulting image with
the given name.

## 65. `ports` versus `expose`

-   `ports`: publishes a container port on the host.
-   `expose`: documents an internal port; it does not publish it to the
    host.
-   Shared-network containers can normally communicate directly using
    the destination service's listening port.

## 66. `volumes` versus `networks`

-   `volumes` connect storage to containers.
-   `networks` connect containers to each other.

A volume does not provide network connectivity. A network does not
persist database files.

## 67. `depends_on` versus readiness

-   `depends_on` can order startup.
-   `condition: service_healthy` can wait for a dependency's health
    check.
-   Application-level retry logic is still important.

## 68. Container name versus service name

Use Compose service names for DNS:

``` apache
ProxyPass /api/ http://django:8000/api/
```

Do not use `localhost:8000` to reach the separate Django container from
Apache.

## 69. `docker compose down` versus `down -v`

``` bash
docker compose down
```

Normally keeps named volumes.

``` bash
docker compose down -v
```

Removes project named volumes as well. This may delete PostgreSQL data.

## 70. `COPY` versus bind mounts

Dockerfile:

``` dockerfile
COPY . /app
```

Copies files into the image during build.

Compose:

``` yaml
volumes:
  - ./backend:/app
```

Mounts the host directory over `/app` at runtime. The mounted directory
hides the image's existing `/app` contents while the mount is active.

------------------------------------------------------------------------

# Part 13 --- Practical exercises

## Exercise 1: Build and run a basic image

1.  Create the `hello-docker` directory.
2.  Add the Nginx Dockerfile and `index.html` from Part 1.
3.  Build the image.
4.  Run it on host port 8080.
5.  Visit `http://localhost:8080`.
6.  Inspect it with `docker ps`, `docker logs`, and `docker inspect`.

## Exercise 2: Convert `docker run` into Compose

Create:

``` yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Run:

``` bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

Explain why the service is called `web` even though the image is
`nginx:alpine`.

## Exercise 3: Learn service DNS

Create two services on the same Compose network. Run a small HTTP server
in one and use a client in the other to request it by service name.

Prove that the client can reach `web:80` without publishing the web
service port on the host.

## Exercise 4: Prove persistence

1.  Start a PostgreSQL service with a named volume.
2.  Create a table and insert a row.
3.  Run `docker compose down`.
4.  Start again with `docker compose up -d`.
5.  Query the row.
6.  Explain why it remains.
7.  Do not run `down -v` until you understand that it can remove the
    named volume.

## Exercise 5: Bind mount a source directory

Mount a local folder into a test container. Change a file on the host
and observe the change inside the container. Explain the difference
between the host path and the container target path.

## Exercise 6: Build the React + Django + Apache architecture

1.  Build the Django image.
2.  Build the React production image.
3.  Create a shared proxy network.
4.  Add Apache and route `/` to React.
5.  Route `/api/` and `/admin/` to Django.
6.  Add PostgreSQL on a separate data network.
7.  Add a named volume for PostgreSQL data.
8.  Test the deployment and inspect logs.

------------------------------------------------------------------------

# Part 14 --- Quick reference

## Compose file skeleton

``` yaml
name: my-project

services:
  service-name:
    image: image:tag
    # or build:
    # build: ./directory
    ports:
      - "HOST_PORT:CONTAINER_PORT"
    environment:
      KEY: "value"
    volumes:
      - named-volume:/container/path
    networks:
      - app-network

volumes:
  named-volume:

networks:
  app-network:
    driver: bridge
```

## Important terms

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  Dockerfile                          Instructions for building an image

  Image                               Packaged template

  Container                           Running/created instance of an
                                      image

  Compose project                     Application grouping managed by
                                      Compose

  Service                             Definition of an application
                                      component

  Service name                        Name used to identify a service,
                                      including Docker DNS on a shared
                                      network

  Volume                              Storage mounted into a container

  Named volume                        Docker-managed persistent storage
                                      resource

  Bind mount                          Host path mounted into a container

  tmpfs                               Temporary in-memory mount

  Network                             Connectivity/isolation between
                                      containers

  Port publishing                     Maps a host port to a container
                                      port

  Environment variable                Runtime configuration value

  Health check                        Command that tests
                                      service/container health

  Dependency                          Declares startup/shutdown
                                      relationship between services

  Profile                             Makes optional services selectable

  Build context                       Files available to a Docker image
                                      build
  -----------------------------------------------------------------------

## Official documentation

-   Docker Compose overview: https://docs.docker.com/compose/
-   Compose file reference:
    https://docs.docker.com/reference/compose-file/
-   Compose services:
    https://docs.docker.com/reference/compose-file/services/
-   Compose volumes:
    https://docs.docker.com/reference/compose-file/volumes/
-   Compose networks:
    https://docs.docker.com/reference/compose-file/networks/
-   Compose secrets:
    https://docs.docker.com/reference/compose-file/secrets/
-   Dockerfile reference: https://docs.docker.com/reference/dockerfile/
-   Docker storage: https://docs.docker.com/engine/storage/
-   Docker networking: https://docs.docker.com/engine/network/

------------------------------------------------------------------------

## Final mental model

Think of the technologies this way:

-   **Dockerfile:** How do I build the image for this component?
-   **Compose service:** How should this component run?
-   **Compose network:** Which containers can communicate?
-   **Compose volume:** Which data must live outside a container's
    writable layer?
-   **Compose ports:** Which container ports should be reachable through
    the host?
-   **Compose environment:** Which configuration values should the
    process receive?
-   **Compose health check:** How can Docker test whether the service is
    healthy?
-   **Compose dependency:** Which services should start before others,
    and what readiness condition is required?

For your React + Django deployment, Apache is the public entry point,
React serves the frontend, Django serves the API, PostgreSQL stores
relational data, and Redis provides cache/broker functionality. Compose
describes how these independent components are built, connected,
configured, and started.
