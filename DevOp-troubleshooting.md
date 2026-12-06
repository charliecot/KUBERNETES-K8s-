
# Docker and Kubernetes Troubleshooting Commands
## Complete Reference for Windows CMD, PowerShell, Docker and Kubernetes

A practical troubleshooting guide for Windows 10/11 users working with Docker, Docker Compose, Docker Desktop and Kubernetes.

---

# TABLE OF CONTENTS

1. Windows CMD and PowerShell Troubleshooting
2. Windows Network Troubleshooting
3. Docker Basic Troubleshooting
4. Docker Container Troubleshooting
5. Docker Image Troubleshooting
6. Docker Network Troubleshooting
7. Docker Volume Troubleshooting
8. Docker Compose Troubleshooting
9. Docker Cleanup and Resource Management
10. Kubernetes Basic Troubleshooting
11. Kubernetes Pod Troubleshooting
12. Kubernetes Deployment Troubleshooting
13. Kubernetes Service and Networking Troubleshooting
14. Kubernetes Storage Troubleshooting
15. Kubernetes Events and Logs
16. Kubernetes Debugging
17. Kubernetes Configuration and Contexts
18. Docker Desktop and WSL Troubleshooting
19. HTTP and Application Connectivity Testing
20. Common Errors and Their Solutions
21. Complete Troubleshooting Checklists
22. Quick Command Reference

---

# SECTION 1: WINDOWS CMD AND POWERSHELL TROUBLESHOOTING

Before troubleshooting Docker or Kubernetes, understand the Windows environment in which they are running.

## 1.1 Basic system information

### CMD and PowerShell

```cmd
whoami
hostname
systeminfo
ver
```

| Command | Meaning |
|---|---|
| `whoami` | Displays the current Windows user |
| `hostname` | Displays the computer name |
| `systeminfo` | Displays Windows and hardware information |
| `ver` | Displays the Windows version |

### PowerShell-specific commands

```powershell
$PSVersionTable
Get-ComputerInfo
Get-Date
Get-Location
Get-ChildItem
Get-Process
```

| Command | Meaning |
|---|---|
| `$PSVersionTable` | Displays PowerShell version information |
| `Get-ComputerInfo` | Displays computer information |
| `Get-Date` | Displays current date and time |
| `Get-Location` | Displays current directory |
| `Get-ChildItem` | Lists files and directories |
| `Get-Process` | Lists running processes |

## 1.2 Check whether a process is running

```powershell
Get-Process
Get-Process -Name docker
Get-Process -Name chrome
Get-Process -Id 1234
```

Replace `1234` with the actual process ID.

CMD alternative:

```cmd
tasklist
tasklist /FI "PID eq 1234"
tasklist /FI "IMAGENAME eq docker.exe"
```

## 1.3 Check Windows services

```powershell
Get-Service
Get-Service -Name com.docker.service
Get-Service | Where-Object {$_.Status -eq "Running"}
```

Start and stop a Windows service (where permissions allow):

```powershell
Start-Service -Name <service-name>
Stop-Service -Name <service-name>
Restart-Service -Name <service-name>
```

Be careful when restarting Docker Desktop services because running containers may be interrupted.

---

# SECTION 2: WINDOWS NETWORK TROUBLESHOOTING

Networking is one of the most important areas when working with Docker and Kubernetes.

## 2.1 Display network configuration

### CMD

```cmd
ipconfig
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
```

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Displays detailed adapter configuration |
| `ipconfig /flushdns` | Clears DNS cache |
| `ipconfig /release` | Releases DHCP address |
| `ipconfig /renew` | Requests a DHCP address |

### PowerShell

```powershell
Get-NetIPConfiguration
Get-NetIPAddress
Get-NetAdapter
Get-NetRoute
Get-DnsClientServerAddress
```

## 2.2 Display routing information

### CMD

```cmd
route print
```

### PowerShell

```powershell
Get-NetRoute
Get-NetRoute -AddressFamily IPv4
```

A routing table shows how your computer decides where network traffic should go.

When troubleshooting Docker Desktop Kubernetes, pay attention to networks such as:

```text
172.18.0.0
10.244.0.0
10.96.0.0
```

These are example networks; your actual network ranges may differ.

## 2.3 Check connectivity

```cmd
ping 127.0.0.1
ping 192.168.1.1
ping 172.18.0.2
```

PowerShell:

```powershell
Test-NetConnection localhost -Port 8081
Test-NetConnection 172.18.0.2 -Port 30000
Test-NetConnection 192.168.1.1 -Port 80
```

Important output:

```text
TcpTestSucceeded : True
```

This means the TCP connection was successful.

If it returns:

```text
TcpTestSucceeded : False
```

The TCP connection failed.

Note: A failed ping does not necessarily mean the application is unavailable. Firewalls may block ICMP while allowing TCP.

## 2.4 Trace network routes

```cmd
tracert google.com
tracert 172.18.0.2
```

PowerShell:

```powershell
Test-NetConnection google.com -TraceRoute
```

## 2.5 Inspect listening ports

```cmd
netstat -ano
netstat -ano | findstr :8081
netstat -ano | findstr LISTENING
netstat -ano | findstr ESTABLISHED
```

PowerShell:

```powershell
Get-NetTCPConnection
Get-NetTCPConnection -LocalPort 8081
Get-NetTCPConnection -State Listen
```

Find the process using a port:

```powershell
Get-NetTCPConnection -LocalPort 8081 -State Listen |
Select-Object LocalAddress, LocalPort, OwningProcess
```

Then inspect its process ID:

```powershell
Get-Process -Id <PID>
```

## 2.6 DNS troubleshooting

```cmd
nslookup google.com
nslookup kubernetes.default
ipconfig /displaydns
ipconfig /flushdns
```

PowerShell:

```powershell
Resolve-DnsName google.com
Resolve-DnsName kubernetes.default
Clear-DnsClientCache
```

Remember that `kubernetes.default` is normally resolvable inside the Kubernetes cluster, not necessarily from Windows itself.

## 2.7 ARP troubleshooting

```cmd
arp -a
```

PowerShell:

```powershell
Get-NetNeighbor
```

ARP helps associate IPv4 addresses with MAC addresses on a local network.

---

# SECTION 3: DOCKER BASIC TROUBLESHOOTING

## 3.1 Check Docker installation

```cmd
docker --version
docker version
docker info
```

| Command | Purpose |
|---|---|
| `docker --version` | Docker CLI version |
| `docker version` | Docker client and server versions |
| `docker info` | Docker engine information |

Important distinction:

- Docker Client: the command-line program you use.
- Docker Engine: the service responsible for running containers.

If the Docker client works but Docker Engine is unavailable, `docker info` may report a connection error.

## 3.2 Check Docker contexts

```cmd
docker context ls
docker context show
docker context inspect
```

Switch context:

```cmd
docker context use <context-name>
```

A Docker context determines which Docker daemon your commands communicate with.

Do not switch contexts unless you understand which environment you intend to control.

## 3.3 Check running containers

```cmd
docker ps
docker container ls
docker ps -a
docker container ls -a
```

| Command | Purpose |
|---|---|
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker container ls` | Alternative for running containers |
| `docker container ls -a` | All containers |

Display only container IDs:

```cmd
docker ps -q
```

## 3.4 Inspect a container

```cmd
docker inspect <container-name>
docker inspect <container-id>
```

Inspect its state:

```cmd
docker inspect --format "{{.State.Status}}" <container-name>
```

Inspect its IP and networks:

```cmd
docker inspect --format "{{json .NetworkSettings.Networks}}" <container-name>
```

Inspect its mounted volumes:

```cmd
docker inspect --format "{{json .Mounts}}" <container-name>
```

Inspect its environment:

```cmd
docker inspect --format "{{json .Config.Env}}" <container-name>
```

Be careful: environment variables may contain passwords and other secrets.

## 3.5 Inspect container logs

```cmd
docker logs <container-name>
docker logs --tail 100 <container-name>
docker logs -f <container-name>
docker logs --since 30m <container-name>
docker logs --timestamps <container-name>
```

| Option | Purpose |
|---|---|
| `--tail 100` | Last 100 log lines |
| `-f` | Follow logs continuously |
| `--since 30m` | Logs from the last 30 minutes |
| `--timestamps` | Display timestamps |

Press `CTRL + C` to stop following logs. This does not stop the container.

## 3.6 Execute commands inside a container

```cmd
docker exec -it <container-name> sh
```

If Bash is installed:

```cmd
docker exec -it <container-name> bash
```

Run one command:

```cmd
docker exec <container-name> hostname
docker exec <container-name> printenv
docker exec <container-name> pwd
```

Not all container images include Bash, curl, ping, or other troubleshooting utilities.

## 3.7 Start, stop and restart containers

```cmd
docker start <container-name>
docker stop <container-name>
docker restart <container-name>
docker pause <container-name>
docker unpause <container-name>
```

Remove a container:

```cmd
docker rm <container-name>
```

Force removal:

```cmd
docker rm -f <container-name>
```

**Warning:** Removing a container does not normally remove a separately managed named volume, but data in the container's writable layer can be lost.

---

# SECTION 4: DOCKER IMAGE TROUBLESHOOTING

## 4.1 List images

```cmd
docker images
docker image ls
docker image ls -a
docker image ls --digests
```

## 4.2 Inspect images

```cmd
docker image inspect <image-name>
docker history <image-name>
```

## 4.3 Pull an image

```cmd
docker pull nginx
docker pull nginx:latest
docker pull mongo:4.4
```

## 4.4 Remove images

```cmd
docker rmi <image-name>
docker image rm <image-name>
```

Force removal:

```cmd
docker rmi -f <image-name>
```

Remove unused images:

```cmd
docker image prune
```

Remove all unused images, not only dangling ones:

```cmd
docker image prune -a
```

Be careful with image cleanup if you need those images offline.

---

# SECTION 5: DOCKER NETWORK TROUBLESHOOTING

Docker networks allow containers to communicate.

## 5.1 List Docker networks

```cmd
docker network ls
```

## 5.2 Inspect a network

```cmd
docker network inspect <network-name>
```

Check:

- Network driver
- Subnet
- Gateway
- Connected containers
- Container IP addresses

## 5.3 Create a network

```cmd
docker network create my-network
```

Specify a driver:

```cmd
docker network create --driver bridge my-network
```

## 5.4 Connect a container to a network

```cmd
docker network connect my-network <container-name>
```

Disconnect:

```cmd
docker network disconnect my-network <container-name>
```

## 5.5 Test container DNS

Enter the first container:

```cmd
docker exec -it <container-name> sh
```

Inside the container:

```sh
getent hosts <other-container-name>
```

If `getent` is unavailable, try `nslookup` if installed.

## 5.6 Inspect published ports

```cmd
docker port <container-name>
docker ps
```

Example output:

```text
8081/tcp -> 0.0.0.0:8081
```

This means port 8081 inside the container is published on port 8081 of the host's network interfaces.

---

# SECTION 6: DOCKER VOLUME TROUBLESHOOTING

Volumes provide persistent storage for containers.

## 6.1 List volumes

```cmd
docker volume ls
```

## 6.2 Inspect a volume

```cmd
docker volume inspect <volume-name>
```

## 6.3 Create a volume

```cmd
docker volume create my-volume
```

## 6.4 Inspect container mounts

```cmd
docker inspect <container-name>
```

Look for the `Mounts` section.

## 6.5 Remove a volume

```cmd
docker volume rm <volume-name>
```

Remove unused volumes:

```cmd
docker volume prune
```

**Warning:** Removing volumes can permanently destroy database files and other persistent data.

Always inspect the volume before deleting it.

---

# SECTION 7: DOCKER COMPOSE TROUBLESHOOTING

Docker Compose manages multiple related containers.

## 7.1 Check Compose version

```cmd
docker compose version
```

## 7.2 Validate Compose configuration

```cmd
docker compose config
docker compose config --services
docker compose config --volumes
```

These commands help identify YAML, interpolation and configuration problems.

## 7.3 List Compose services

```cmd
docker compose ps
docker compose ps -a
```

## 7.4 View Compose logs

```cmd
docker compose logs
docker compose logs -f
docker compose logs <service-name>
docker compose logs --tail 100
```

## 7.5 Inspect running processes

```cmd
docker compose top
```

## 7.6 Start services

```cmd
docker compose up
docker compose up -d
```

Build images and start services:

```cmd
docker compose up -d --build
```

## 7.7 Stop and restart services

```cmd
docker compose stop
docker compose start
docker compose restart
```

Restart one service:

```cmd
docker compose restart <service-name>
```

## 7.8 Build a specific service

```cmd
docker compose build <service-name>
docker compose up -d <service-name>
```

## 7.9 Remove Compose resources

```cmd
docker compose down
```

Remove containers and networks, but preserve named volumes by default:

```cmd
docker compose down
```

Remove associated volumes too:

```cmd
docker compose down -v
```

**Warning:** `docker compose down -v` can delete database data stored in Compose-managed volumes.

---

# SECTION 8: DOCKER CLEANUP AND RESOURCE MANAGEMENT

## 8.1 Inspect disk usage

```cmd
docker system df
docker system df -v
```

## 8.2 Remove stopped containers

```cmd
docker container prune
```

## 8.3 Remove unused images

```cmd
docker image prune
```

## 8.4 Remove unused networks

```cmd
docker network prune
```

## 8.5 Remove unused build cache

```cmd
docker builder prune
```

## 8.6 General cleanup

```cmd
docker system prune
```

More aggressive cleanup:

```cmd
docker system prune -a --volumes
```

**DANGER:** The aggressive command can delete unused images, stopped containers, unused networks, build cache and unused volumes. It may destroy persistent application data.

Do not run it casually.

---

# SECTION 9: KUBERNETES BASIC TROUBLESHOOTING

## 9.1 Check Kubernetes version

```cmd
kubectl version
kubectl version --client
```

## 9.2 Check cluster information

```cmd
kubectl cluster-info
kubectl cluster-info dump
```

`cluster-info dump` can produce a large amount of diagnostic information.

## 9.3 List nodes

```cmd
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node <node-name>
```

Check:

- Node status
- Internal IP
- CPU and memory capacity
- Allocatable resources
- Node conditions
- Taints

## 9.4 List namespaces

```cmd
kubectl get namespaces
kubectl get ns
```

Create a namespace:

```cmd
kubectl create namespace development
```

Delete a namespace:

```cmd
kubectl delete namespace development
```

**Warning:** Deleting a namespace also deletes namespaced resources inside it.

## 9.5 List Kubernetes resources

```cmd
kubectl get all
kubectl get all -A
kubectl get pods
kubectl get pods -A
kubectl get deployments
kubectl get replicasets
kubectl get services
kubectl get configmaps
kubectl get secrets
kubectl get pv
kubectl get pvc
kubectl get ingress
```

`kubectl get all` does not include literally every Kubernetes resource.

## 9.6 List resources in a particular namespace

```cmd
kubectl get pods -n default
kubectl get services -n default
kubectl get deployments -n default
```

## 9.7 Watch Kubernetes resources

```cmd
kubectl get pods -w
kubectl get nodes -w
kubectl get deployments -w
```

Press `CTRL + C` to stop watching.

---

# SECTION 10: KUBERNETES POD TROUBLESHOOTING

Pods are the smallest deployable units in Kubernetes.

## 10.1 List Pods

```cmd
kubectl get pods
kubectl get pods -A
kubectl get pods -o wide
kubectl get pods -A -o wide
```

## 10.2 Describe a Pod

```cmd
kubectl describe pod <pod-name>
```

This is one of the most important Kubernetes troubleshooting commands.

Check:

- Pod status
- Container state
- Restart count
- Events
- Image pull problems
- Volume mounting errors
- Scheduling problems
- Readiness and liveness probe failures

## 10.3 Display Pod YAML

```cmd
kubectl get pod <pod-name> -o yaml
```

## 10.4 Display Pod labels

```cmd
kubectl get pods --show-labels
```

## 10.5 Filter Pods using labels

```cmd
kubectl get pods -l app=mongo-express
```

## 10.6 Delete a Pod

```cmd
kubectl delete pod <pod-name>
```

If the Pod belongs to a Deployment, Kubernetes usually creates a replacement.

---

# SECTION 11: KUBERNETES LOG TROUBLESHOOTING

## 11.1 Display Pod logs

```cmd
kubectl logs <pod-name>
```

## 11.2 Display the last 100 lines

```cmd
kubectl logs <pod-name> --tail=100
```

## 11.3 Follow logs

```cmd
kubectl logs <pod-name> -f
```

## 11.4 Display logs from the previous container instance

```cmd
kubectl logs <pod-name> --previous
```

Useful when a container crashes and restarts.

## 11.5 Display logs from a particular container

```cmd
kubectl logs <pod-name> -c <container-name>
```

## 11.6 Display logs from a Deployment

```cmd
kubectl logs deployment/<deployment-name>
```

## 11.7 Display logs from the last 30 minutes

```cmd
kubectl logs <pod-name> --since=30m
```

---

# SECTION 12: KUBERNETES DEPLOYMENT TROUBLESHOOTING

Deployments manage ReplicaSets and Pods.

## 12.1 List Deployments

```cmd
kubectl get deployments
kubectl get deployments -A
```

## 12.2 Describe a Deployment

```cmd
kubectl describe deployment <deployment-name>
```

## 12.3 Inspect Deployment YAML

```cmd
kubectl get deployment <deployment-name> -o yaml
```

## 12.4 Inspect ReplicaSets

```cmd
kubectl get replicasets
kubectl get rs
kubectl describe rs <replicaset-name>
```

## 12.5 Check rollout status

```cmd
kubectl rollout status deployment/<deployment-name>
```

## 12.6 View rollout history

```cmd
kubectl rollout history deployment/<deployment-name>
```

## 12.7 Restart a Deployment

```cmd
kubectl rollout restart deployment/<deployment-name>
```

## 12.8 Roll back a Deployment

```cmd
kubectl rollout undo deployment/<deployment-name>
```

## 12.9 Scale a Deployment

```cmd
kubectl scale deployment <deployment-name> --replicas=3
```

Check:

```cmd
kubectl get deployments
kubectl get pods -o wide
```

---

# SECTION 13: KUBERNETES SERVICE AND NETWORKING TROUBLESHOOTING

This section is especially important when an application is running but cannot be accessed.

## 13.1 List Services

```cmd
kubectl get services
kubectl get svc
kubectl get svc -A
kubectl get svc -o wide
```

## 13.2 Describe a Service

```cmd
kubectl describe service <service-name>
```

Check:

- Service type
- ClusterIP
- LoadBalancer IP
- NodePort
- Selector
- Port
- TargetPort
- Endpoints

## 13.3 Inspect Service YAML

```cmd
kubectl get service <service-name> -o yaml
```

## 13.4 Inspect endpoints

```cmd
kubectl get endpoints
kubectl get endpoints <service-name>
kubectl get endpoints <service-name> -o yaml
```

## 13.5 Inspect EndpointSlices

```cmd
kubectl get endpointslices
```

For one Service:

```cmd
kubectl get endpointslices -l kubernetes.io/service-name=<service-name>
```

EndpointSlices contain backend addresses and ports used by Services.

## 13.6 Check Pod labels and Service selectors

```cmd
kubectl get pods --show-labels
kubectl describe service <service-name>
```

Example:

Service selector:

```yaml
selector:
  app: mongo-express
```

Pod labels must contain:

```yaml
labels:
  app: mongo-express
```

If they do not match, the Service may have no endpoints.

## 13.7 Understand Kubernetes Service types

### ClusterIP

```yaml
type: ClusterIP
```

Internal cluster access.

### NodePort

```yaml
type: NodePort
```

Exposes a port on Kubernetes nodes.

Typical access:

```text
http://NODE-IP:NODE-PORT
```

### LoadBalancer

```yaml
type: LoadBalancer
```

Requests an external load balancer implementation.

Access depends on the cluster's load balancer implementation and network environment.

### Check Service details

```cmd
kubectl get svc <service-name> -o wide
kubectl describe svc <service-name>
```

---

# SECTION 14: KUBERNETES NETWORK TESTING

## 14.1 Create a temporary diagnostic Pod

```cmd
kubectl run network-test --image=curlimages/curl:8.12.1 --restart=Never --command -- sleep 3600
```

Check it:

```cmd
kubectl get pod network-test -o wide
```

## 14.2 Test another Pod IP

```cmd
kubectl exec network-test -- curl -v http://<pod-ip>:<port>/
```

## 14.3 Test a Service

```cmd
kubectl exec network-test -- curl -v http://<service-name>:<service-port>/
```

## 14.4 Test a Service in another namespace

```cmd
kubectl exec network-test -- curl -v http://<service-name>.<namespace>.svc.cluster.local:<port>/
```

## 14.5 Test DNS from inside Kubernetes

```cmd
kubectl exec network-test -- nslookup kubernetes.default
```

If the diagnostic image does not include `nslookup`, use another image with DNS tools installed.

## 14.6 Test Mongo Express in your cluster

```cmd
kubectl exec network-test -- curl -v -u admin:pass http://mongo-express-service:8081/
```

Replace the example credentials with your actual credentials.

Avoid placing real passwords in shared scripts or command history.

## 14.7 Remove the diagnostic Pod

```cmd
kubectl delete pod network-test
```

Only delete it when you have finished testing.

---

# SECTION 15: KUBERNETES PORT FORWARDING

Port forwarding allows you to access a Pod or Service through a local port.

## 15.1 Forward a Service

```cmd
kubectl port-forward service/<service-name> 8081:8081
```

## 15.2 Forward a Pod

```cmd
kubectl port-forward pod/<pod-name> 8081:8081
```

## 15.3 Forward a Deployment

```cmd
kubectl port-forward deployment/<deployment-name> 8081:8081
```

Keep the terminal open while using the port forward.

Access:

```text
http://localhost:8081
```

Stop it using:

```text
CTRL + C
```

Port forwarding is useful for testing and administration. It is not the same as configuring a permanent external Service.

---

# SECTION 16: KUBERNETES EVENTS AND ERROR INVESTIGATION

## 16.1 List events

```cmd
kubectl get events
kubectl get events -A
```

Sort events by creation time:

```cmd
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 16.2 Describe a resource

```cmd
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>
kubectl describe service <service-name>
kubectl describe node <node-name>
kubectl describe pvc <pvc-name>
```

Events often reveal:

- Failed scheduling
- Image pull failures
- Failed volume mounts
- Container crashes
- Health probe failures
- Insufficient CPU or memory

---

# SECTION 17: KUBERNETES STORAGE TROUBLESHOOTING

## 17.1 List PersistentVolumes

```cmd
kubectl get pv
```

## 17.2 List PersistentVolumeClaims

```cmd
kubectl get pvc
kubectl get pvc -A
```

## 17.3 Describe a PVC

```cmd
kubectl describe pvc <pvc-name>
```

## 17.4 Describe a PV

```cmd
kubectl describe pv <pv-name>
```

## 17.5 Inspect StorageClasses

```cmd
kubectl get storageclass
kubectl describe storageclass <storage-class-name>
```

Common PVC states:

| State | Meaning |
|---|---|
| Pending | Storage has not been bound |
| Bound | PVC is connected to a PV |
| Lost | Previously bound storage is unavailable |

Do not delete PVCs or PVs casually. They may contain database data.

---

# SECTION 18: KUBERNETES CONFIGURATION AND CONTEXTS

## 18.1 List contexts

```cmd
kubectl config get-contexts
```

## 18.2 Display current context

```cmd
kubectl config current-context
```

## 18.3 Display configuration

```cmd
kubectl config view
```

Be careful when sharing configuration output because it may contain sensitive cluster information.

## 18.4 Switch context

```cmd
kubectl config use-context <context-name>
```

## 18.5 List available API resources

```cmd
kubectl api-resources
```

## 18.6 Explain a Kubernetes resource

```cmd
kubectl explain pod
kubectl explain deployment
kubectl explain service
kubectl explain service.spec
```

## 18.7 Compare a manifest with the live configuration

```cmd
kubectl diff -f deployment.yaml
```

## 18.8 Apply a manifest

```cmd
kubectl apply -f deployment.yaml
```

Apply a directory:

```cmd
kubectl apply -f .\k8s\
```

Delete resources described in a manifest:

```cmd
kubectl delete -f deployment.yaml
```

---

# SECTION 19: DOCKER DESKTOP AND WSL TROUBLESHOOTING

Docker Desktop on Windows commonly uses WSL2.

## 19.1 Check WSL status

```cmd
wsl --status
wsl --version
wsl --list --verbose
```

## 19.2 List installed distributions

```cmd
wsl -l -v
```

## 19.3 Shut down WSL

```cmd
wsl --shutdown
```

WARNING: This stops running WSL distributions and can interrupt Docker Desktop and applications using WSL. Save your work first.

## 19.4 Check Docker containers

```cmd
docker ps -a
```

## 19.5 Check Kubernetes nodes

```cmd
kubectl get nodes -o wide
```

## 19.6 Check Kubernetes system Pods

```cmd
kubectl get pods -n kube-system -o wide
```

## 19.7 Inspect Docker Desktop containers

```cmd
docker ps
docker inspect <container-name>
docker logs <container-name>
docker port <container-name>
```

---

# SECTION 20: HTTP AND APPLICATION CONNECTIVITY TESTING

## 20.1 Basic curl requests

```cmd
curl http://localhost:8081
curl -v http://localhost:8081
curl -I http://localhost:8081
```

| Option | Purpose |
|---|---|
| `-v` | Verbose connection information |
| `-I` | Requests HTTP headers |
| `-L` | Follows redirects |
| `-o` | Saves response body to a file |
| `--connect-timeout` | Sets connection timeout |
| `--max-time` | Sets total request timeout |

## 20.2 Set connection timeout

```cmd
curl --connect-timeout 5 http://localhost:8081
```

## 20.3 Test a remote IP

```cmd
curl -v http://172.18.0.2:30000
```

## 20.4 Test Basic Authentication

```cmd
curl -v -u username:password http://localhost:8081/
```

Avoid using real passwords in screenshots or shared terminal output.

## 20.5 HTTP status codes

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Authentication required or failed |
| 403 | Forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

## 20.6 Understand connection errors

| Error | Meaning |
|---|---|
| Connection refused | No service accepted the connection, or it was actively rejected |
| Connection timed out | No response arrived before the timeout |
| Connection reset | The connection was forcibly closed |
| 401 Unauthorized | The HTTP server responded but authentication is required or failed |
| 404 Not Found | The server responded but the requested resource was not found |

A successful TCP connection does not necessarily mean the HTTP application is healthy.

---

# SECTION 21: COMMON DOCKER ERRORS

| Error | Possible cause | Troubleshooting |
|---|---|---|
| Cannot connect to Docker daemon | Docker engine is not running or context is incorrect | `docker info` |
| Container exits immediately | Application process failed | `docker logs <container>` |
| Port already allocated | Another process uses the port | `netstat -ano` |
| Image not found | Incorrect image name or tag | `docker pull <image>` |
| No space left on device | Disk usage or storage issue | `docker system df` |
| Container cannot resolve another container | Network or DNS problem | `docker network inspect` |
| Database connection refused | Database is not ready or hostname/port is wrong | `docker logs` and `docker inspect` |
| Data disappears after recreation | Data was stored in the container layer | Inspect mounts and volumes |

---

# SECTION 22: COMMON KUBERNETES ERRORS

| Status | Meaning | First troubleshooting command |
|---|---|---|
| Pending | Pod cannot be scheduled or is waiting for a dependency | `kubectl describe pod <pod>` |
| ImagePullBackOff | Image pull repeatedly failed | `kubectl describe pod <pod>` |
| ErrImagePull | Image pull failed | `kubectl describe pod <pod>` |
| CrashLoopBackOff | Container repeatedly exits | `kubectl logs <pod> --previous` |
| CreateContainerConfigError | Container configuration problem | `kubectl describe pod <pod>` |
| CreateContainerError | Container creation problem | `kubectl describe pod <pod>` |
| OOMKilled | Container exceeded memory limit | `kubectl describe pod <pod>` |
| Evicted | Node evicted the Pod, often due to resource pressure | `kubectl describe pod <pod>` |
| Running but not Ready | Readiness checks are failing | `kubectl describe pod <pod>` |
| Service has no endpoints | Selector may not match Pod labels or Pods are not ready | `kubectl describe svc <service>` |

---

# SECTION 23: COMPLETE TROUBLESHOOTING CHECKLISTS

## 23.1 When a Docker container is not working

Run:

```cmd
docker ps -a
docker inspect <container-name>
docker logs <container-name> --tail 100
docker stats
docker network ls
docker volume ls
```

Investigate:

1. Is the container running?
2. Did its application process crash?
3. Are there errors in the logs?
4. Is the correct image being used?
5. Are the environment variables correct?
6. Is the required port published?
7. Is the container connected to the correct network?
8. Are the required volumes mounted?

## 23.2 When a Kubernetes Pod is not working

Run:

```cmd
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name> --tail=100
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Investigate:

1. Is the node Ready?
2. Is the Pod scheduled?
3. Is the container running?
4. Is the container restarting?
5. Is the image available?
6. Are the configuration values correct?
7. Are the storage volumes mounted?
8. Are the health probes succeeding?

## 23.3 When a Kubernetes Service is not accessible

Run:

```cmd
kubectl get svc
kubectl describe svc <service-name>
kubectl get pods --show-labels
kubectl get endpoints <service-name>
kubectl get endpointslices -l kubernetes.io/service-name=<service-name>
kubectl get pods -o wide
```

Investigate:

1. Does the Service exist?
2. Is the Service type correct?
3. Does its selector match Pod labels?
4. Does it have endpoints?
5. Is the targetPort correct?
6. Is the application listening on that port?
7. Can another Pod access the Service?
8. Can Windows access the published host port or external address?

## 23.4 When Windows cannot access a Kubernetes application

Run:

```cmd
docker ps
kubectl get svc
kubectl get pods -A -o wide
kubectl get endpoints
route print
netstat -ano
```

PowerShell:

```powershell
Test-NetConnection localhost -Port 8081
```

Then:

```cmd
curl -v http://localhost:8081/
```

Investigate:

1. Is the application working inside the Pod?
2. Is the Kubernetes Service configured correctly?
3. Does the Service have endpoints?
4. Is the external exposure mechanism working?
5. Is Docker publishing the expected host port?
6. Is the Windows firewall or another network component interfering?

Remember: a successful request from one Kubernetes Pod does not prove that Windows can directly reach the Pod IP or ClusterIP.

---

# SECTION 24: QUICK COMMAND REFERENCE

## Docker

| Task | Command |
|---|---|
| Docker version | `docker --version` |
| Docker engine information | `docker info` |
| Running containers | `docker ps` |
| All containers | `docker ps -a` |
| Container logs | `docker logs <container>` |
| Enter container | `docker exec -it <container> sh` |
| Inspect container | `docker inspect <container>` |
| List images | `docker images` |
| List networks | `docker network ls` |
| Inspect network | `docker network inspect <network>` |
| List volumes | `docker volume ls` |
| Inspect volume | `docker volume inspect <volume>` |
| Disk usage | `docker system df` |
| Published ports | `docker port <container>` |

## Docker Compose

| Task | Command |
|---|---|
| Validate configuration | `docker compose config` |
| List services | `docker compose config --services` |
| Service status | `docker compose ps` |
| View logs | `docker compose logs` |
| Follow logs | `docker compose logs -f` |
| Start | `docker compose up -d` |
| Rebuild and start | `docker compose up -d --build` |
| Stop | `docker compose stop` |
| Restart | `docker compose restart` |
| Remove containers and networks | `docker compose down` |

## Kubernetes

| Task | Command |
|---|---|
| Kubernetes version | `kubectl version` |
| Cluster information | `kubectl cluster-info` |
| List nodes | `kubectl get nodes -o wide` |
| List Pods | `kubectl get pods -A -o wide` |
| List Deployments | `kubectl get deployments -A` |
| List Services | `kubectl get svc -A` |
| Describe Pod | `kubectl describe pod <pod>` |
| Pod logs | `kubectl logs <pod>` |
| Previous container logs | `kubectl logs <pod> --previous` |
| Describe Service | `kubectl describe svc <service>` |
| List endpoints | `kubectl get endpoints` |
| List EndpointSlices | `kubectl get endpointslices` |
| List events | `kubectl get events -A` |
| Apply YAML | `kubectl apply -f <file.yaml>` |
| Delete manifest resources | `kubectl delete -f <file.yaml>` |
| Port forward | `kubectl port-forward svc/<service> 8081:8081` |
| Restart Deployment | `kubectl rollout restart deployment/<deployment>` |
| Scale Deployment | `kubectl scale deployment <deployment> --replicas=3` |

## Windows CMD

| Task | Command |
|---|---|
| IP configuration | `ipconfig /all` |
| DNS cache | `ipconfig /displaydns` |
| Clear DNS | `ipconfig /flushdns` |
| Routing table | `route print` |
| Network connections | `netstat -ano` |
| Listening ports | `netstat -ano | findstr LISTENING` |
| ARP table | `arp -a` |
| DNS lookup | `nslookup google.com` |
| Connectivity | `ping <ip-address>` |
| Trace route | `tracert <ip-address>` |
| Running processes | `tasklist` |

## PowerShell

| Task | Command |
|---|---|
| IP configuration | `Get-NetIPConfiguration` |
| Network routes | `Get-NetRoute` |
| Network adapters | `Get-NetAdapter` |
| TCP connections | `Get-NetTCPConnection` |
| Processes | `Get-Process` |
| Services | `Get-Service` |
| Test TCP port | `Test-NetConnection localhost -Port 8081` |
| DNS lookup | `Resolve-DnsName google.com` |
| Clear DNS cache | `Clear-DnsClientCache` |

---

# SECTION 25: IMPORTANT TROUBLESHOOTING RULES

1. Start with diagnostic commands before changing anything.
2. Do not delete a PVC or PV without understanding its data.
3. Do not run `docker system prune -a --volumes` casually.
4. Do not expose databases publicly without appropriate authentication, network restrictions and encryption.
5. Do not share passwords, tokens or Kubernetes credentials in screenshots.
6. A running Pod does not automatically mean its application is healthy.
7. A running container does not automatically mean its port is reachable.
8. Pod IP, ClusterIP, NodePort, LoadBalancer IP and localhost are different network destinations.
9. A successful internal Kubernetes test does not automatically prove Windows connectivity.
10. Keep backup copies of important Kubernetes YAML manifests.
11. Read logs and events before restarting or deleting resources.
12. Understand whether a command is read-only or changes your environment before running it.

---

# FINAL NOTE

The best troubleshooting approach is to isolate the layer where the failure occurs.

For example, if Mongo Express works from another Kubernetes Pod but not from your Windows browser, do not immediately rebuild MongoDB or Mongo Express.

Investigate the path between Windows and Kubernetes:

Windows → Docker Desktop → LoadBalancer/NodePort → Kubernetes Service → Pod → Application.

This approach makes troubleshooting faster, more accurate and easier to understand.