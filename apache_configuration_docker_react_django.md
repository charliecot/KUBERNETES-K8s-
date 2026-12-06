# Apache HTTP Server Configuration Guide

## Apache in Docker as a Reverse Proxy for React and Django

This guide explains common Apache configuration directives, what they
mean, how they work, and how to use them when Apache, React, and Django
run in separate Docker containers.

------------------------------------------------------------------------

## 1. The architecture

The example deployment has three separate containers:

``` text
Internet / Browser
       |
       | HTTP :80 / HTTPS :443
       v
+----------------------+
| Apache container     |
| Reverse proxy        |
| Service: apache      |
+----------------------+
       |
       | Shared Docker network
       |
       +--------------------+
       |                    |
       v                    v
+----------------+   +----------------+
| React          |   | Django         |
| service: react |   | service: django|
| web port: 80   |   | Gunicorn: 8000 |
+----------------+   +----------------+
                            |
                            v
                     PostgreSQL container
```

Apache is the public entry point. It receives browser requests and
forwards them to the correct application container.

Example routing:

  -----------------------------------------------------------------------
  Browser request                     Apache destination
  ----------------------------------- -----------------------------------
  `/`                                 React

  `/products/`                        React (unless separately routed)

  `/api/products/`                    Django

  `/admin/`                           Django

  `/static/`                          A static-file server or an
                                      explicitly configured static
                                      directory
  -----------------------------------------------------------------------

The names `react` and `django` below are Docker Compose **service
names**. Docker's embedded DNS resolves these names to container IP
addresses when the containers share a Docker network.

> Important: `localhost` inside the Apache container means the Apache
> container itself. It does not mean the Django or React container. Use
> `http://django:8000` and `http://react:80` for container-to-container
> traffic on the shared network.

------------------------------------------------------------------------

## 2. Image, container, service, hostname, and port

These terms are related but different:

-   **Image:** The packaged template used to create a container, such as
    `httpd:2.4`.
-   **Container:** A running or stopped instance created from an image.
-   **Compose service:** A service key in `compose.yaml`, such as
    `django:`. It is normally the DNS name other services use.
-   **`container_name`:** An optional explicit Docker container name. It
    is not required for Compose service-name DNS.
-   **Container port:** The port on which the application listens inside
    its container.
-   **Published port:** A host-to-container port mapping, such as
    `8080:80`.

Example:

``` yaml
services:
  apache:
    image: httpd:2.4
    container_name: apache
    ports:
      - "80:80"

  django:
    image: my-django-image
    # Gunicorn listens on 8000 inside this container.

  react:
    image: my-react-image
    # Production web server listens on 80 inside this container.
```

In Apache configuration, use the service names:

``` apache
http://django:8000
http://react:80
```

The service name is the hostname; the number after the colon is the
destination container's listening port.

------------------------------------------------------------------------

## 3. The main Apache configuration file

For the official Docker Hub `httpd` image, the main configuration file
is normally:

``` text
/usr/local/apache2/conf/httpd.conf
```

Useful directories in the official image:

``` text
/usr/local/apache2/
├── bin/
│   ├── httpd
│   └── apachectl
├── conf/
│   ├── httpd.conf
│   ├── mime.types
│   └── extra/
│       ├── httpd-vhosts.conf
│       └── httpd-ssl.conf
├── htdocs/
└── logs/
```

This differs from common Debian/Ubuntu package layouts, which often use
`/etc/apache2/`, `sites-available/`, and `sites-enabled/`. Do not assume
instructions for one layout apply unchanged to the official `httpd`
image.

Useful commands inside the container:

``` bash
docker exec -it apache sh
httpd -t
httpd -M
httpd -S
httpd -v
```

-   `httpd -t`: checks configuration syntax.
-   `httpd -M`: lists loaded modules.
-   `httpd -S`: displays parsed virtual-host configuration.
-   `httpd -v`: displays Apache version.

The official image may not contain editors such as `nano`. Edit mounted
configuration files on the host, or use an editor available in your
image.

------------------------------------------------------------------------

## 4. Understanding `httpd.conf`

`httpd.conf` is the main Apache configuration file. It controls global
server behavior and can include other configuration files.

### 4.1 `ServerRoot`

``` apache
ServerRoot "/usr/local/apache2"
```

Meaning: sets Apache's main configuration/runtime directory. Relative
paths in some directives are interpreted in relation to this directory.

### 4.2 `Listen`

``` apache
Listen 80
```

Meaning: tells Apache to listen for HTTP connections on port 80 inside
its container.

For HTTPS, Apache commonly also listens on 443:

``` apache
Listen 443
```

This does not publish the port on the Docker host. Docker port
publishing is configured separately:

``` yaml
ports:
  - "80:80"
  - "443:443"
```

### 4.3 `ServerName`

``` apache
ServerName nzeggecharles.org
```

Meaning: sets the server's canonical hostname. It helps Apache identify
itself and can avoid startup warnings. A `ServerName` can also be set
inside a `<VirtualHost>`.

### 4.4 `DocumentRoot`

``` apache
DocumentRoot "/usr/local/apache2/htdocs"
```

Meaning: identifies the directory Apache serves as the default website
for requests handled locally.

When Apache is acting only as a reverse proxy, the React container may
serve the frontend instead. In that design, Apache's `DocumentRoot` is
not where the React files live.

### 4.5 `DirectoryIndex`

``` apache
DirectoryIndex index.html index.php
```

Meaning: names the default file Apache looks for when a directory is
requested.

For example, a request for `/` may serve `index.html`.

### 4.6 `ErrorLog` and `CustomLog`

``` apache
ErrorLog logs/error_log
CustomLog logs/access_log combined
```

-   `ErrorLog`: records Apache errors and diagnostic messages.
-   `CustomLog`: records requests handled by Apache.
-   `combined`: uses a standard log format containing information such
    as client address, request, status, referrer, and user agent.

View Docker container logs:

``` bash
docker logs apache
```

If logs are written to files instead of standard output/error, inspect
the configured files inside the container.

### 4.7 `Include`

``` apache
Include conf/extra/httpd-vhosts.conf
```

Meaning: loads another configuration file.

The main file can therefore stay organized while virtual hosts, TLS
settings, and other features are kept in separate files.

`IncludeOptional` is similar but does not fail merely because the
optional file or pattern does not exist:

``` apache
IncludeOptional conf/extra/*.conf
```

Use include patterns carefully so the same configuration is not loaded
twice.

------------------------------------------------------------------------

## 5. Apache modules

Apache features are provided by modules. A directive may fail with an
"Invalid command" error if the module that defines it is not loaded.

In the official `httpd` image, modules are commonly loaded by
uncommenting their `LoadModule` lines in `httpd.conf`. Confirm the
module files exist in the image.

### Modules useful for this deployment

``` apache
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule unixd_module modules/mod_unixd.so
LoadModule dir_module modules/mod_dir.so
LoadModule mime_module modules/mod_mime.so

LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule headers_module modules/mod_headers.so
```

The exact module set depends on the image build. Do not blindly add
duplicate `LoadModule` lines. Check what is already loaded:

``` bash
httpd -M
```

Important modules:

  Module             Purpose
  ------------------ ------------------------------------------------------
  `mod_proxy`        Core reverse-proxy framework
  `mod_proxy_http`   Proxies HTTP requests to HTTP backends
  `mod_headers`      Reads and modifies HTTP request/response headers
  `mod_rewrite`      URL rewriting and conditional routing
  `mod_ssl`          TLS/HTTPS support
  `mod_dir`          Handles directory requests and directory index files
  `mod_mime`         Maps file extensions to media types
  `mod_authz_core`   Core authorization directives

For the proxy rules in this guide, `mod_proxy` and `mod_proxy_http` are
essential.

------------------------------------------------------------------------

## 6. Virtual hosts

A virtual host lets one Apache server handle one or more websites.
Apache selects a virtual host using information such as the requested
hostname.

A basic HTTP virtual host:

``` apache
<VirtualHost *:80>
    ServerName nzeggecharles.org
    ServerAlias www.nzeggecharles.org

    DocumentRoot "/usr/local/apache2/htdocs"

    ErrorLog logs/nzegge_error.log
    CustomLog logs/nzegge_access.log combined
</VirtualHost>
```

Meaning of each directive:

-   `<VirtualHost *:80>`: begins a virtual-host definition for requests
    received on port 80 on the server's available interfaces.
-   `ServerName`: the primary hostname this virtual host handles.
-   `ServerAlias`: additional hostnames handled by this virtual host.
-   `DocumentRoot`: local directory served by this virtual host.
-   `ErrorLog`: this virtual host's error log.
-   `CustomLog`: this virtual host's access log.
-   `</VirtualHost>`: ends the virtual-host definition.

The `*` does not mean every domain automatically points to this server.
DNS must point the domain to the server, and the server/network must
accept the connection.

------------------------------------------------------------------------

## 7. Reverse proxy directives

A reverse proxy receives a request on behalf of another server and
forwards it to that backend.

### 7.1 `ProxyRequests`

``` apache
ProxyRequests Off
```

Meaning: disables Apache's forward-proxy mode. For a normal website
reverse proxy, keep this off.

A forward proxy is generally used by clients to reach other websites. A
reverse proxy sits in front of your own application servers.

### 7.2 `ProxyPass`

``` apache
ProxyPass /api/ http://django:8000/api/
```

Meaning:

-   First argument, `/api/`: the incoming URL path Apache should match.
-   Second argument, `http://django:8000/api/`: the backend URL to which
    Apache forwards the request.

For example:

``` text
Browser requests:
https://nzeggecharles.org/api/products/

Apache forwards internally to:
http://django:8000/api/products/
```

The hostname `django` is resolved through Docker's internal DNS when
Apache and Django share a network.

### 7.3 `ProxyPassReverse`

``` apache
ProxyPassReverse /api/ http://django:8000/api/
```

Meaning: adjusts certain redirect-related response headers from the
backend so redirects can work correctly through the proxy.

It does not rewrite every URL in HTML, JSON, JavaScript, or CSS
responses.

### 7.4 Rule ordering matters

Put more specific paths before broader paths. A catch-all `/` rule
should be last:

``` apache
ProxyPass /api/ http://django:8000/api/
ProxyPassReverse /api/ http://django:8000/api/

ProxyPass /admin/ http://django:8000/admin/
ProxyPassReverse /admin/ http://django:8000/admin/

ProxyPass / http://react:80/
ProxyPassReverse / http://react:80/
```

If the `/` rule is placed first, it can capture paths intended for
Django.

### 7.5 Trailing slashes

Keep the trailing slash consistent on the source and destination paths:

``` apache
ProxyPass /api/ http://django:8000/api/
```

This makes path mapping easier to reason about. Test paths with and
without trailing slashes because Django may redirect between them
depending on URL configuration and `APPEND_SLASH`.

------------------------------------------------------------------------

## 8. Example virtual host for React and Django

Assumptions:

-   Docker Compose service `react` serves the production React build on
    port 80.
-   Docker Compose service `django` runs Gunicorn on port 8000.
-   Both services and Apache share a Docker network.
-   Django's URL patterns include `/api/` and `/admin/`.
-   Apache receives HTTP traffic on port 80.

Example `httpd-vhosts.conf`:

``` apache
<VirtualHost *:80>
    ServerName nzeggecharles.org
    ServerAlias www.nzeggecharles.org

    ProxyRequests Off
    ProxyPreserveHost On

    # Django API: put specific routes before the React catch-all.
    ProxyPass        /api/ http://django:8000/api/
    ProxyPassReverse /api/ http://django:8000/api/

    # Django administration.
    ProxyPass        /admin/ http://django:8000/admin/
    ProxyPassReverse /admin/ http://django:8000/admin/

    # React frontend: catch-all route goes last.
    ProxyPass        / http://react:80/
    ProxyPassReverse / http://react:80/

    ErrorLog logs/nzegge_error.log
    CustomLog logs/nzegge_access.log combined
</VirtualHost>
```

`ProxyPreserveHost On` tells Apache to pass the original `Host` header
to the backend rather than replacing it with the proxy target hostname.
This is often useful for Django host validation and application URL
generation.

In Django, configure the real public hostname in `ALLOWED_HOSTS`, for
example:

``` python
ALLOWED_HOSTS = ["nzeggecharles.org", "www.nzeggecharles.org"]
```

For HTTPS-origin requests, configure `CSRF_TRUSTED_ORIGINS` with full
origins:

``` python
CSRF_TRUSTED_ORIGINS = [
    "https://nzeggecharles.org",
    "https://www.nzeggecharles.org",
]
```

Only trust proxy-provided HTTPS headers when Apache is the trusted proxy
and clients cannot bypass it to reach Django directly. A common setting
in that controlled setup is:

``` python
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
```

Apache may pass the original scheme using:

``` apache
RequestHeader set X-Forwarded-Proto "https"
```

Do not set this unconditionally in an HTTP-only virtual host. For a
mixed HTTP/HTTPS setup, use separate virtual hosts or a carefully
designed header policy.

------------------------------------------------------------------------

## 9. React client-side routing

If React uses a client-side router, a request such as:

``` text
https://nzeggecharles.org/account/profile
```

may need to return React's `index.html`, rather than a server-side 404.

When the React container serves the production build, configure its web
server to fall back to `index.html` for frontend routes. This is usually
best handled in the React container's own web server (for example, Nginx
or Apache), not by sending all requests to Django.

Keep API routes separate so `/api/...` still reaches Django.

------------------------------------------------------------------------

## 10. Static and media files from Django

Django's static files and user-uploaded media files need an intentional
production-serving strategy.

Typical directories:

``` text
static/
media/
```

Possible approaches:

1.  Serve static and media files from a dedicated web-server container
    with shared read-only volumes.
2.  Use object storage or a CDN for media and static assets.
3.  Use a suitable Django static-file deployment arrangement, such as
    collecting static files with `collectstatic` and serving them
    through a web server.

Do not assume `ProxyPass /static/ ...` is correct without deciding which
container actually holds and serves those files.

If Apache itself serves a shared static directory, a `DocumentRoot`,
`Alias`, and appropriate `<Directory>` permissions may be used. The
directory must be mounted into the Apache container.

------------------------------------------------------------------------

## 11. Docker Compose example

This is a simplified example showing service names, a shared network,
and configuration bind mounts. Adapt image build paths, commands, WSGI
module, and React server to your project.

``` yaml
services:
  apache:
    image: httpd:2.4
    container_name: apache
    ports:
      - "80:80"
      # Add "443:443" when HTTPS is configured.
    volumes:
      - ./apache/httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
      - ./apache/httpd-vhosts.conf:/usr/local/apache2/conf/extra/httpd-vhosts.conf:ro
    depends_on:
      - react
      - django
    networks:
      - web-network

  react:
    build: ./frontend
    container_name: react
    expose:
      - "80"
    networks:
      - web-network

  django:
    build: ./backend
    container_name: django
    command: gunicorn config.wsgi:application --bind 0.0.0.0:8000
    expose:
      - "8000"
    networks:
      - web-network

networks:
  web-network:
    driver: bridge
```

Notes:

-   Compose service names (`apache`, `react`, `django`) are available as
    DNS hostnames on the shared network.
-   `expose` documents internal ports; it does not publish them to the
    host.
-   `ports` publishes a container port on the Docker host.
-   `depends_on` controls startup ordering, but does not guarantee that
    the application is ready to accept requests. Use health checks and
    readiness handling for robust deployments.
-   `container_name` is optional. Compose service names are sufficient
    for service-to-service DNS.
-   The example does not include PostgreSQL, Redis, Celery,
    certificates, health checks, or production secrets.

------------------------------------------------------------------------

## 12. Bind mounts and persistence

A bind mount maps a host file or directory into a container.

Example:

``` yaml
volumes:
  - ./apache/httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
  - ./apache/httpd-vhosts.conf:/usr/local/apache2/conf/extra/httpd-vhosts.conf:ro
```

Meaning:

-   `./apache/httpd.conf`: file on the host, relative to the Compose
    project directory.
-   `/usr/local/apache2/conf/httpd.conf`: destination path inside the
    container.
-   `:ro`: read-only inside the container.

This lets you edit configuration on your host and recreate or restart
the container without losing the host-side configuration.

Changes to mounted configuration files do not always take effect
automatically. Validate and reload/restart Apache as appropriate.

------------------------------------------------------------------------

## 13. HTTPS and TLS

For production, serve the site over HTTPS.

Apache commonly uses:

-   `mod_ssl` for TLS support.
-   `Listen 443` for the HTTPS listener.
-   A `<VirtualHost *:443>` block.
-   `SSLEngine on`.
-   `SSLCertificateFile`.
-   `SSLCertificateKeyFile`.

Illustrative structure:

``` apache
Listen 443

<VirtualHost *:443>
    ServerName nzeggecharles.org

    SSLEngine on
    SSLCertificateFile "/usr/local/apache2/conf/certs/fullchain.pem"
    SSLCertificateKeyFile "/usr/local/apache2/conf/certs/privkey.pem"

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

This is a structural example, not a complete certificate-management
setup. The certificate and key must exist at the mounted paths, the SSL
module must be loaded, and port 443 must be published. Protect private
keys and do not commit them to source control.

A common production pattern is to redirect HTTP to HTTPS using a
separate port-80 virtual host after HTTPS is working.

------------------------------------------------------------------------

## 14. Troubleshooting

### Check Apache configuration syntax

``` bash
docker exec apache httpd -t
```

Expected:

``` text
Syntax OK
```

### List loaded modules

``` bash
docker exec apache httpd -M
```

Check that `proxy_module` and `proxy_http_module` are loaded.

### Inspect virtual hosts

``` bash
docker exec apache httpd -S
```

### Read logs

``` bash
docker logs apache
```

### Check containers and networks

``` bash
docker ps
docker network ls
docker network inspect <network-name>
```

### Test DNS from the Apache container

If the image contains a suitable diagnostic utility:

``` bash
docker exec apache getent hosts django
docker exec apache getent hosts react
```

Minimal images may not include `getent`, `curl`, `ping`, or other
troubleshooting tools. You can use a temporary diagnostic container
attached to the same network.

### Common errors

  --------------------------------------------------------------------------------
  Error                                        Possible cause
  -------------------------------------------- -----------------------------------
  `Invalid command 'ProxyPass'`                `mod_proxy` is not loaded

  `Invalid command 'ProxyPassReverse'`         `mod_proxy` is not loaded

  `AH01114: HTTP: failed to make connection`   Backend unavailable, wrong port, or
                                               network issue

  `Could not resolve host: django`             Services are not on a shared
                                               network or service name is wrong

  `Connection refused`                         Backend is not listening on that
                                               port/interface

  Apache returns 502/503                       Backend connection or availability
                                               problem

  React refresh on nested URL returns 404      React web server lacks SPA fallback

  Django rejects host                          `ALLOWED_HOSTS` is not configured
                                               correctly

  Django CSRF error                            Trusted origin or proxy HTTPS
                                               configuration needs review
  --------------------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Important networking rules

1.  A process inside a container must listen on an interface reachable
    by other containers. Django/Gunicorn should bind to `0.0.0.0:8000`,
    not only `127.0.0.1:8000`.
2.  Apache and its backend containers must share a Docker network.
3.  Use Compose service names as hostnames: `django`, `react`.
4.  Use the backend's internal listening port, not necessarily a
    host-published port.
5.  Do not use `localhost` in Apache's proxy target to refer to another
    container.
6.  Only publish the ports that need to be reachable from outside
    Docker. Usually Apache publishes 80 and 443; database and backend
    ports can remain internal.
7.  Docker DNS and service discovery work within the relevant Docker
    network; they do not automatically make service names resolvable
    from a user's browser.

------------------------------------------------------------------------

## 16. Quick reference: Apache directives

  -----------------------------------------------------------------------
  Directive                           Meaning
  ----------------------------------- -----------------------------------
  `ServerRoot`                        Main Apache server directory

  `Listen`                            Port/interface Apache listens on

  `ServerName`                        Primary server hostname

  `ServerAlias`                       Additional hostname for a virtual
                                      host

  `DocumentRoot`                      Local directory containing website
                                      files

  `DirectoryIndex`                    Default file for a directory
                                      request

  `ErrorLog`                          Destination for error messages

  `CustomLog`                         Destination and format for access
                                      logs

  `Include`                           Loads another configuration file

  `LoadModule`                        Loads an Apache module

  `<VirtualHost>`                     Defines settings for a virtual host

  `<Directory>`                       Applies access/settings rules to a
                                      filesystem directory

  `Require all granted`               Allows access to the matching
                                      resource

  `AllowOverride`                     Controls whether `.htaccess` can
                                      override settings

  `ProxyRequests Off`                 Disables forward-proxy mode

  `ProxyPreserveHost On`              Preserves the incoming Host header
                                      to the backend

  `ProxyPass`                         Maps incoming paths to a backend

  `ProxyPassReverse`                  Adjusts selected backend redirect
                                      headers

  `RequestHeader`                     Changes request headers sent to a
                                      backend

  `SSLEngine on`                      Enables TLS in an SSL virtual host

  `SSLCertificateFile`                Certificate file path

  `SSLCertificateKeyFile`             Private key file path
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Recommended learning order

Work through these topics in sequence:

1.  Understand HTTP requests, responses, hostnames, and ports.
2.  Install/run the official `httpd` image.
3.  Explore `httpd.conf`, `Listen`, `ServerName`, and logs.
4.  Learn virtual hosts and `DocumentRoot`.
5.  Learn Apache modules and `httpd -M`.
6.  Learn `mod_proxy`, `ProxyPass`, and `ProxyPassReverse`.
7.  Create a Docker bridge network and connect containers.
8.  Route `/` to React and `/api/` plus `/admin/` to Django.
9.  Configure React SPA fallback and Django static/media serving.
10. Add HTTPS, certificates, redirects, security headers, and production
    monitoring.

## 18. Official references

-   Apache HTTP Server documentation: https://httpd.apache.org/docs/2.4/
-   Apache virtual hosts: https://httpd.apache.org/docs/2.4/vhosts/
-   Apache mod_proxy:
    https://httpd.apache.org/docs/2.4/mod/mod_proxy.html
-   Apache mod_proxy_http:
    https://httpd.apache.org/docs/2.4/mod/mod_proxy_http.html
-   Apache mod_ssl: https://httpd.apache.org/docs/2.4/mod/mod_ssl.html
-   Official Docker Hub `httpd` image: https://hub.docker.com/\_/httpd
-   Docker Compose networking:
    https://docs.docker.com/compose/how-tos/networking/

------------------------------------------------------------------------

**Core idea:** Apache receives the public request. Docker networking
lets Apache find the Django and React containers by service name.
Apache's virtual-host and proxy directives decide which backend receives
each URL path.


---

# 19. Where Apache configuration files live: Linux host vs Docker container

Apache's configuration paths depend on **how Apache was installed**. The paths used by Ubuntu/Debian packages are different from those in the official Docker Hub `httpd` image.

Do not copy a path from one installation type into another without checking it.

## 19.1 Ubuntu and Debian Linux installations

When Apache is installed through the system package manager:

```bash
sudo apt update
sudo apt install apache2
```

The usual directory layout is:

```text
/etc/apache2/
├── apache2.conf
├── ports.conf
├── envvars
├── magic
├── mods-available/
├── mods-enabled/
├── conf-available/
├── conf-enabled/
├── sites-available/
└── sites-enabled/

/var/www/
└── html/

/var/log/apache2/
├── access.log
└── error.log/

/usr/lib/apache2/modules/
```

### Important files and directories

| Path | What it is used for |
|---|---|
| `/etc/apache2/apache2.conf` | Main Apache configuration file; includes other configuration directories |
| `/etc/apache2/ports.conf` | Defines the ports and addresses Apache listens on, commonly 80 and 443 |
| `/etc/apache2/sites-available/` | Stores virtual-host configuration files that are available to enable |
| `/etc/apache2/sites-enabled/` | Contains enabled virtual-host configuration links |
| `/etc/apache2/mods-available/` | Module configuration files available to enable |
| `/etc/apache2/mods-enabled/` | Enabled module configuration links |
| `/etc/apache2/conf-available/` | Additional configuration snippets available to enable |
| `/etc/apache2/conf-enabled/` | Enabled additional configuration snippets |
| `/var/www/html/` | Default website document root on a typical installation |
| `/var/log/apache2/` | Apache access and error logs |
| `/usr/lib/apache2/modules/` | Apache module shared-object files on many Debian/Ubuntu installations |

### Creating a virtual host on Ubuntu/Debian

Create a file in `sites-available`:

```bash
sudo nano /etc/apache2/sites-available/nzeggecharles.conf
```

Example:

```apache
<VirtualHost *:80>
    ServerName nzeggecharles.org
    ServerAlias www.nzeggecharles.org

    DocumentRoot /var/www/nzeggecharles

    <Directory /var/www/nzeggecharles>
        Require all granted
        AllowOverride All
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nzegge_error.log
    CustomLog ${APACHE_LOG_DIR}/nzegge_access.log combined
</VirtualHost>
```

Create the website directory:

```bash
sudo mkdir -p /var/www/nzeggecharles
```

Create a simple test page:

```bash
echo '<h1>My Apache virtual host works</h1>' \
  | sudo tee /var/www/nzeggecharles/index.html
```

Enable the virtual host:

```bash
sudo a2ensite nzeggecharles.conf
```

Disable the default site if you do not need it:

```bash
sudo a2dissite 000-default.conf
```

Check the configuration:

```bash
sudo apache2ctl configtest
```

Reload Apache:

```bash
sudo systemctl reload apache2
```

### Enabling modules on Ubuntu/Debian

For example, enable the proxy modules:

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod headers
```

For HTTPS support:

```bash
sudo a2enmod ssl
```

Then check and reload:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

`a2ensite`, `a2dissite`, `a2enmod`, and `a2dismod` are Debian/Ubuntu helper commands. They are not normally provided by the official Docker Hub `httpd` image.

---

## 19.2 RHEL, Rocky Linux, AlmaLinux, and Fedora family

On Red Hat-family systems, Apache is commonly packaged as `httpd` rather than `apache2`.

Typical paths include:

```text
/etc/httpd/
├── conf/
│   └── httpd.conf
├── conf.d/
└── conf.modules.d/

/var/www/
└── html/

/var/log/httpd/
├── access_log
└── error_log/

/usr/lib64/httpd/modules/
```

| Path | Purpose |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Main configuration |
| `/etc/httpd/conf.d/` | Additional configuration files, commonly including virtual hosts |
| `/etc/httpd/conf.modules.d/` | Module-loading configuration |
| `/var/www/html/` | Common default document root |
| `/var/log/httpd/` | Access and error logs |
| `/usr/lib64/httpd/modules/` | Common module directory on 64-bit systems |

A virtual host can be placed in a file such as:

```text
/etc/httpd/conf.d/nzeggecharles.conf
```

Check and reload:

```bash
sudo apachectl configtest
sudo systemctl reload httpd
```

The exact paths can vary by distribution and package build. Check the installed package's Apache configuration rather than assuming every Linux distribution uses identical paths.

---

## 19.3 Official Apache Docker image (`httpd`)

The official Docker Hub image has its own filesystem layout. It does **not** use the Debian/Ubuntu `/etc/apache2/` layout.

For example:

```bash
docker pull httpd:2.4
docker run -d --name apache -p 8080:80 httpd:2.4
docker exec -it apache sh
```

Inside that container, the usual layout is:

```text
/usr/local/apache2/
├── bin/
│   ├── httpd
│   └── apachectl
├── conf/
│   ├── httpd.conf
│   ├── mime.types
│   └── extra/
│       ├── httpd-vhosts.conf
│       └── httpd-ssl.conf
├── htdocs/
└── logs/
```

| Path inside official `httpd` container | Purpose |
|---|---|
| `/usr/local/apache2/conf/httpd.conf` | Main Apache configuration |
| `/usr/local/apache2/conf/extra/httpd-vhosts.conf` | Common location for virtual-host definitions |
| `/usr/local/apache2/conf/extra/httpd-ssl.conf` | Example SSL configuration file |
| `/usr/local/apache2/conf/mime.types` | File extension to media-type mappings |
| `/usr/local/apache2/htdocs/` | Default document root |
| `/usr/local/apache2/logs/` | Apache log directory |
| `/usr/local/apache2/modules/` | Apache module files |
| `/usr/local/apache2/bin/httpd` | Apache server executable |
| `/usr/local/apache2/bin/apachectl` | Apache control script |

The exact contents and enabled modules depend on the image tag/build. Inspect the running image:

```bash
docker exec apache httpd -V
docker exec apache httpd -M
docker exec apache httpd -S
```

### Where to put your virtual host in this image

A common choice is:

```text
/usr/local/apache2/conf/extra/httpd-vhosts.conf
```

Then make sure the main file includes it:

```apache
Include conf/extra/httpd-vhosts.conf
```

The include path is relative to Apache's `ServerRoot`, which is normally `/usr/local/apache2` in this image.

### Editing configuration inside the container

You can enter the container:

```bash
docker exec -it apache sh
```

Then inspect the configuration:

```bash
cat /usr/local/apache2/conf/httpd.conf
```

A minimal image may not include `nano` or `vim`. For a durable deployment, keep the configuration on the host and mount it into the container rather than relying on manual edits inside a running container.

---

## 19.4 Recommended host project layout for your Docker deployment

For a React + Django deployment, a project directory could look like:

```text
my-deployment/
├── compose.yaml
│
├── apache/
│   ├── httpd.conf
│   ├── httpd-vhosts.conf
│   └── certs/
│       ├── fullchain.pem
│       └── privkey.pem
│
├── frontend/
│   ├── Dockerfile
│   └── ...
│
└── backend/
    ├── Dockerfile
    └── ...
```

The files under `apache/` are on the **Linux host** (or your development machine). Docker bind-mounts them into the Apache container.

Example Compose service:

```yaml
services:
  apache:
    image: httpd:2.4
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./apache/httpd.conf:/usr/local/apache2/conf/httpd.conf:ro
      - ./apache/httpd-vhosts.conf:/usr/local/apache2/conf/extra/httpd-vhosts.conf:ro
      - ./apache/certs:/usr/local/apache2/conf/certs:ro
    networks:
      - web-network
```

This example assumes the host files exist and that the main `httpd.conf` loads the virtual-host file. The certificate directory is only needed when HTTPS is configured.

### Host path versus container path

| Host file/directory | Container destination |
|---|---|
| `./apache/httpd.conf` | `/usr/local/apache2/conf/httpd.conf` |
| `./apache/httpd-vhosts.conf` | `/usr/local/apache2/conf/extra/httpd-vhosts.conf` |
| `./apache/certs/` | `/usr/local/apache2/conf/certs/` |

The left-hand side is where you edit and store the files. The right-hand side is where Apache reads them inside its container.

The `:ro` suffix means read-only from inside the container. Remove it only if Apache genuinely needs to write to that mounted location.

---

## 19.5 Common configuration locations compared

| Purpose | Ubuntu/Debian host | RHEL-family host | Official `httpd` container |
|---|---|---|---|
| Main config | `/etc/apache2/apache2.conf` | `/etc/httpd/conf/httpd.conf` | `/usr/local/apache2/conf/httpd.conf` |
| Virtual hosts | `/etc/apache2/sites-available/` | `/etc/httpd/conf.d/` | `/usr/local/apache2/conf/extra/httpd-vhosts.conf` (commonly included) |
| Enabled sites | `/etc/apache2/sites-enabled/` | Usually config files included from `conf.d/` | No `sites-enabled` convention by default |
| Module configuration | `/etc/apache2/mods-available/` and `mods-enabled/` | `/etc/httpd/conf.modules.d/` | `LoadModule` lines in `httpd.conf` or included files |
| Default web root | `/var/www/html/` | `/var/www/html/` | `/usr/local/apache2/htdocs/` |
| Logs | `/var/log/apache2/` | `/var/log/httpd/` | `/usr/local/apache2/logs/` |
| Module binaries | `/usr/lib/apache2/modules/` | Commonly `/usr/lib64/httpd/modules/` | `/usr/local/apache2/modules/` |

## 19.6 How to discover the real paths on your machine

When unsure, ask the installed Apache executable instead of guessing.

On Ubuntu/Debian:

```bash
apache2ctl -V
apache2ctl -S
```

On RHEL-family systems:

```bash
httpd -V
httpd -S
```

Inside the official container:

```bash
docker exec apache httpd -V
docker exec apache httpd -S
```

Look for values such as:

- `HTTPD_ROOT`: Apache's server root.
- `SERVER_CONFIG_FILE`: main configuration filename.
- Virtual-host output from `-S`: which virtual hosts Apache has parsed and where they were defined.

You can also inspect the running process and its command-line options if Apache was started with a custom configuration path.

**Remember:** Linux is not one single Apache filesystem layout. Ubuntu/Debian, RHEL-family distributions, and the official Docker `httpd` image use different conventions. Always identify the installation type first.
