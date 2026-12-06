# Kubernetes YAML Properties — Detailed Reference

This guide explains the structure and important properties used in Kubernetes YAML manifests. It covers the built-in resources most application developers use: Pods, Deployments, Services, Ingress, ConfigMaps, Secrets, storage, probes, resource settings, security, scheduling, RBAC, Jobs, CronJobs, autoscaling, and NetworkPolicies.

> **Important scope note:** Kubernetes has hundreds of API fields, and installed operators can add custom resource kinds (CRDs) with their own schemas. No single guide can accurately enumerate every field for every Kubernetes version and extension. This document covers the common built-in application workload fields and shows you how to discover the exact schema for any field using `kubectl explain`.

---

## 1. What is a Kubernetes YAML manifest?

A manifest is a YAML description of the **desired state** of a Kubernetes object. You submit it to the Kubernetes API server:

```bash
kubectl apply -f deployment.yaml
```

Kubernetes controllers continuously work to make the actual cluster state match the desired state.

For example:

```yaml
spec:
  replicas: 3
```

means “I want three replicas.” It is a declaration, not an instruction to run a command three times.

Terms:
- **Resource type:** a category such as `Deployment`, `Pod`, or `Service`.
- **Object:** one instance, such as the Deployment named `frontend`.
- **Manifest:** the YAML/JSON description of an object.
- **Controller:** a component that watches objects and maintains their desired state.

## 2. YAML syntax

### Indentation and nesting

YAML uses spaces to show which properties belong to a parent. Use spaces, not tabs.

```yaml
metadata:
  name: frontend
  labels:
    app: shop
    tier: web
```

`name` and `labels` belong to `metadata`; `app` and `tier` belong to `labels`.

### Key-value pairs

```yaml
name: frontend
replicas: 3
enabled: true
```

### Lists

A hyphen starts a list item:

```yaml
containers:
  - name: web
    image: nginx:1.27
  - name: metrics
    image: example/metrics:1.0
```

### Strings, numbers, booleans

```yaml
name: "frontend"
replicas: 3
enabled: true
```

Quote values when you want to make it clear they are strings, for example `"false"` or `"8080"`.

### Comments

```yaml
replicas: 2 # Run two copies
```

### Multiple documents

`---` separates Kubernetes objects in one file:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop-config
  namespace: shop
data:
  APP_MODE: production
```

---

## 3. The common top-level structure

Many manifests have this shape:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: nginx:1.27
```

The common top-level fields are:

| Field | Meaning |
|---|---|
| `apiVersion` | API group/version that defines the schema |
| `kind` | Type of Kubernetes object |
| `metadata` | Object identity and descriptive information |
| `spec` | Desired configuration for that resource |

Not every resource has exactly the same top-level shape. The selected `kind` determines which fields are valid.

### `apiVersion`

Examples:

| API version | Common resources |
|---|---|
| `v1` | Pod, Service, ConfigMap, Secret, Namespace, PVC, PV, ServiceAccount |
| `apps/v1` | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| `batch/v1` | Job, CronJob |
| `networking.k8s.io/v1` | Ingress, NetworkPolicy |
| `autoscaling/v2` | HorizontalPodAutoscaler |
| `rbac.authorization.k8s.io/v1` | Role, RoleBinding, ClusterRole, ClusterRoleBinding |
| `storage.k8s.io/v1` | StorageClass |

`apiVersion` is not the version of your application or image. It selects the API schema Kubernetes uses. Check that the API version is served by your cluster; do not blindly reuse obsolete examples.

### `kind`

Names the object type, for example `Pod`, `Deployment`, `Service`, `ConfigMap`, or `Ingress`.

### `metadata`

Common metadata properties:

| Property | Meaning |
|---|---|
| `name` | Object name; normally required |
| `namespace` | Namespace for a namespaced resource; omitted means `default` |
| `labels` | Key-value tags used for grouping and selection |
| `annotations` | Extra metadata for tools, controllers, and documentation |
| `uid` | Kubernetes-generated unique ID; normally do not set |
| `resourceVersion` | API concurrency/version field; normally do not set in source manifests |
| `generation` | Kubernetes-maintained desired-state generation |
| `creationTimestamp` | Kubernetes-generated creation time |
| `ownerReferences` | References to owning objects, commonly controller-managed |
| `finalizers` | Cleanup handlers that delay deletion until cleanup is complete |
| `managedFields` | API field-management metadata, maintained by Kubernetes |

Example:

```yaml
metadata:
  name: frontend
  namespace: shop
  labels:
    app: shop
    component: frontend
    environment: development
  annotations:
    description: "React frontend"
```

**Labels versus annotations:** labels are designed for selection and grouping. Annotations store extra information and are not used by ordinary label selectors. Annotation meanings can be controller-specific.

### `spec`

The desired configuration. Its properties depend on the resource kind. A Deployment's `spec` differs from a Service's `spec`.

### `status`

Usually written by Kubernetes and its controllers. It reports observed state, such as ready replicas, Pod phase, or PVC binding. Normally author `spec`, not `status`.

---

## 4. Labels and selectors

A selector finds objects by their labels. Services use selectors to find Pods; Deployments use selectors to identify the Pods they manage.

### `matchLabels`

```yaml
selector:
  matchLabels:
    app: shop
    component: frontend
```

Both labels must match.

A Deployment selector must match the labels in its Pod template:

```yaml
spec:
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
```

### `matchExpressions`

More flexible selection:

```yaml
selector:
  matchExpressions:
    - key: environment
      operator: In
      values: ["staging", "production"]
```

Common operators:
- `In`: label value is one of the listed values.
- `NotIn`: label value is not one of the listed values.
- `Exists`: label key must exist.
- `DoesNotExist`: label key must not exist.

Support depends on the selector field of the resource.

---

## 5. Pod properties

A Pod is Kubernetes' smallest deployable unit. It contains one or more related containers that share a network namespace and can share volumes.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
          protocol: TCP
```

### `spec.containers`

List of application containers in the Pod. Each container has its own image, command, environment, resources, probes, security context, and volume mounts.

### `spec.initContainers`

Containers that run before normal application containers:

```yaml
spec:
  initContainers:
    - name: setup
      image: busybox:1.36
      command: ["sh", "-c", "echo preparing"]
  containers:
    - name: api
      image: example/api:1.0
```

Common uses: prepare files, perform setup, or check a dependency. Init containers normally need to complete successfully before application containers start. Newer Kubernetes versions also support restartable sidecar-style init containers; check version-specific documentation.

### `spec.volumes`

Declares storage sources available to containers. A container separately mounts a volume using `volumeMounts`.

```yaml
spec:
  volumes:
    - name: temporary
      emptyDir: {}
  containers:
    - name: app
      image: example/app:1.0
      volumeMounts:
        - name: temporary
          mountPath: /tmp/shared
```

### `restartPolicy`

Pod-level restart behavior:
- `Always`: restart a container when it exits; normal default for long-running Pods.
- `OnFailure`: restart after a non-zero exit.
- `Never`: do not restart after exit.

Deployments normally use `Always`.

### `serviceAccountName`

Selects the ServiceAccount identity for the Pod:

```yaml
serviceAccountName: api-reader
```

The identity can be used when accessing the Kubernetes API. RBAC determines its permissions.

### `imagePullSecrets`

References registry credential Secrets in the same namespace:

```yaml
imagePullSecrets:
  - name: registry-credentials
```

### `nodeSelector`

Requires a node to have specified labels:

```yaml
nodeSelector:
  kubernetes.io/os: linux
```

### `affinity`

Advanced scheduling rules:
- `nodeAffinity`: constrain or prefer nodes based on labels.
- `podAffinity`: place Pods near matching Pods.
- `podAntiAffinity`: prefer or require separation from matching Pods.

### `tolerations`

Allow a Pod to be scheduled onto nodes with matching taints. A toleration does not force the Pod onto that node; it only removes that scheduling barrier.

### `topologySpreadConstraints`

Distributes Pods across topology domains such as nodes or zones, using topology labels and configured skew rules.

### Host namespace settings

- `hostNetwork`: use the node's network namespace.
- `hostPID`: share the host process-ID namespace.
- `hostIPC`: share the host IPC namespace.

These reduce isolation. Avoid unless the workload genuinely requires them.

### DNS settings

`dnsPolicy` controls how DNS configuration is assigned. Common values:
- `ClusterFirst`: use cluster DNS for service discovery; common default.
- `Default`: inherit node DNS settings.
- `ClusterFirstWithHostNet`: cluster DNS behavior with host networking.
- `None`: use explicitly supplied `dnsConfig`.

`dnsConfig` can specify nameservers, search domains, and DNS options.

### Termination and lifetime

- `terminationGracePeriodSeconds`: time allowed for graceful shutdown before forceful termination.
- `activeDeadlineSeconds`: maximum active lifetime, useful for finite workloads.
- `priorityClassName`: assigns scheduling priority.

Applications should handle termination signals, stop accepting new work, and exit within the grace period.

---

## 6. Container properties

Example:

```yaml
containers:
  - name: api
    image: example/api:1.0
    imagePullPolicy: IfNotPresent
    command: ["python"]
    args: ["-m", "uvicorn", "app.main:app", "--host", "0.0.0.0"]
    workingDir: /app
    ports:
      - name: http
        containerPort: 8000
        protocol: TCP
```

### `name`

Container name, unique among containers in that Pod.

### `image`

Container image reference, commonly `registry/namespace/image:tag`. Prefer deliberate version tags or digests for repeatable deployments; mutable tags such as `latest` can make deployments unpredictable.

### `imagePullPolicy`

- `Always`: ask the runtime to pull/check the image whenever a container is launched.
- `IfNotPresent`: use a local image if available; otherwise pull.
- `Never`: do not pull; the image must already be available.

Kubernetes may choose a default based on the image tag when the object is first created.

### `command` and `args`

- `command` overrides the image ENTRYPOINT.
- `args` supplies or overrides command arguments (similar to Docker CMD).

```yaml
command: ["python"]
args: ["-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

They are argument arrays, not shell strings. For shell features such as `&&`, pipes, or variable expansion:

```yaml
command: ["/bin/sh", "-c"]
args: ["echo starting && exec python -m myapp"]
```

### `workingDir`

Working directory for the process inside the container.

### `ports`

```yaml
ports:
  - name: http
    containerPort: 8000
    protocol: TCP
```

- `name`: optional port name; useful for named `targetPort`.
- `containerPort`: port the application is expected to listen on inside the container.
- `protocol`: TCP, UDP, or SCTP where supported.

**`containerPort` does not publish the port on your computer.** It is descriptive in the Pod specification. Use a Service, port-forward, NodePort, LoadBalancer, or Ingress/Gateway path for access.

### `env`

Defines individual environment variables:

```yaml
env:
  - name: APP_MODE
    value: "production"
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: database-secret
        key: password
```

- `name`: environment variable name.
- `value`: literal string value.
- `valueFrom`: obtain value from a Kubernetes source.

### `envFrom`

Imports all eligible keys from a ConfigMap or Secret:

```yaml
envFrom:
  - configMapRef:
      name: api-config
  - secretRef:
      name: api-secret
  - prefix: APP_
    configMapRef:
      name: common-config
```

### `volumeMounts`

Mounts a declared Pod volume inside the container:

```yaml
volumeMounts:
  - name: uploads
    mountPath: /app/uploads
    readOnly: false
```

- `name`: must match a Pod `volumes` entry.
- `mountPath`: path inside the container.
- `readOnly`: read-only mount when true.
- `subPath`: mount a file or subdirectory from the volume.
- `mountPropagation`: advanced mount propagation behavior.

### Other container fields

- `stdin`: keep standard input open.
- `stdinOnce`: close stdin after it has been opened once.
- `tty`: allocate a terminal; mainly useful for interactive/debug containers.
- `lifecycle`: `postStart` and `preStop` lifecycle hooks.
- `terminationMessagePath`: file path from which termination message is read.
- `terminationMessagePolicy`: controls how termination messages are obtained.

`postStart` is not a guarantee that the application is ready. Use readiness probes for readiness.

---

## 7. Environment variable sources

### Literal `value`

```yaml
env:
  - name: DEBUG
    value: "false"
```

The value is text. Quote `"false"` if the application should receive the string `false`.

### `configMapKeyRef`

```yaml
env:
  - name: APP_MODE
    valueFrom:
      configMapKeyRef:
        name: api-config
        key: APP_MODE
        optional: false
```

- `name`: ConfigMap name.
- `key`: key inside the ConfigMap.
- `optional`: whether a missing ConfigMap/key is acceptable.

### `secretKeyRef`

Same idea, but reads from a Secret:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

### `fieldRef`

Reads Pod metadata, part of the Downward API:

```yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
```

### `resourceFieldRef`

Reads a container resource request or limit:

```yaml
env:
  - name: MEMORY_LIMIT
    valueFrom:
      resourceFieldRef:
        containerName: api
        resource: limits.memory
```

---

## 8. Volume sources and storage

A Pod volume is a storage source that can be mounted into containers in that Pod.

### `emptyDir`

```yaml
volumes:
  - name: temporary
    emptyDir: {}
```

An initially empty directory:
- Shared by containers in the Pod if they mount it.
- Survives a container restart while the Pod remains.
- Removed when the Pod is removed from its node.
- Not durable application storage.

Options include `sizeLimit` and `medium: Memory` (memory-backed storage).

### `persistentVolumeClaim`

```yaml
volumes:
  - name: uploads
    persistentVolumeClaim:
      claimName: uploads-pvc
      readOnly: false
```

Mounts a PVC into the Pod. The claim must exist in the same namespace.

### ConfigMap volume

```yaml
volumes:
  - name: config-files
    configMap:
      name: api-config
      items:
        - key: settings.yaml
          path: settings.yaml
      defaultMode: 0444
      optional: false
```

`items` maps selected keys to file paths. `defaultMode` controls file permissions. `optional` controls whether the source may be absent.

### Secret volume

```yaml
volumes:
  - name: tls-files
    secret:
      secretName: tls-secret
      defaultMode: 0400
```

Makes Secret entries available as files.

### Other sources

Depending on version and environment, Pod volumes can also use:
- `projected`: combine Secret, ConfigMap, Downward API, and other supported sources.
- `downwardAPI`: expose Pod metadata as files.
- `hostPath`: mount a node filesystem path; use cautiously.
- CSI-backed volumes and supported ephemeral volume sources.

Older in-tree volume types may be deprecated. Check the current API reference.

---

## 9. Health probes

Probes allow Kubernetes to check container health.

### `livenessProbe`

Checks whether a container should be restarted:

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

### `readinessProbe`

Checks whether a container is ready to receive traffic. A non-ready Pod is normally removed from the ready endpoints used by Services.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8000
  periodSeconds: 5
```

### `startupProbe`

Protects slow-starting applications from premature liveness failures:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 8000
  periodSeconds: 5
  failureThreshold: 30
```

### Probe mechanisms

**HTTP:**

```yaml
httpGet:
  path: /health
  port: 8000
  scheme: HTTP
  httpHeaders:
    - name: X-Health-Check
      value: kubernetes
```

Fields include `path`, `port`, `scheme`, optional `host`, and `httpHeaders`.

**TCP:**

```yaml
tcpSocket:
  port: 8000
```

Checks whether a TCP connection can be opened; it does not prove the application can serve a correct response.

**Exec:**

```yaml
exec:
  command: ["sh", "-c", "test -f /tmp/healthy"]
```

Runs a command inside the container. Exit code zero is success.

### Probe timing fields

| Field | Meaning |
|---|---|
| `initialDelaySeconds` | Wait before first probe |
| `periodSeconds` | Time between probes |
| `timeoutSeconds` | Maximum time for a probe |
| `successThreshold` | Consecutive successes required |
| `failureThreshold` | Consecutive failures before failure is declared |
| `terminationGracePeriodSeconds` | Optional probe-specific termination grace period, where supported |

Do not use one health endpoint blindly for all probes. Liveness should identify a process that needs restarting; readiness should indicate whether it can accept traffic.

---

## 10. Resource requests and limits

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

### `requests`

The resource amount Kubernetes uses for scheduling decisions:
- CPU request: requested CPU capacity.
- Memory request: requested memory capacity.

Requests are not necessarily hard caps.

### `limits`

The upper resource boundary:
- CPU above the limit is throttled.
- Memory over the limit can cause termination (often shown as `OOMKilled`).

### CPU units

- `1` CPU = one CPU core or equivalent capacity.
- `500m` = half a CPU.
- `100m` = one tenth of a CPU.
- `m` means millicpu, not megabytes.

### Memory units

- `128Mi` = 128 mebibytes.
- `1Gi` = one gibibyte.
- `128M` = 128 decimal megabytes.
- `1G` = one decimal gigabyte.

### Ephemeral storage

```yaml
resources:
  requests:
    ephemeral-storage: "1Gi"
  limits:
    ephemeral-storage: "2Gi"
```

Applies to local ephemeral storage use such as writable layers, logs, and `emptyDir`, subject to node/runtime accounting.

Kubernetes assigns a Pod QoS class (`Guaranteed`, `Burstable`, or `BestEffort`) based on resource requests and limits. This affects behavior under node resource pressure.

---

## 11. Security context

Security context controls process identity and privileges.

### Pod-level `securityContext`

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 20001
```

Common fields:
- `runAsUser`: process user ID unless overridden at container level.
- `runAsGroup`: primary group ID.
- `runAsNonRoot`: require a non-root user.
- `fsGroup`: supplemental group used for supported mounted-volume permissions.
- `supplementalGroups`: additional group IDs.
- `fsGroupChangePolicy`: controls supported volume ownership-change behavior.
- `seccompProfile`: seccomp configuration.

### Container-level `securityContext`

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

Common fields:
- `privileged`: extensive host-level privileges; avoid unless required.
- `allowPrivilegeEscalation`: controls whether a process can gain privileges beyond its parent.
- `readOnlyRootFilesystem`: make the container root filesystem read-only.
- `runAsUser`, `runAsGroup`, `runAsNonRoot`: container overrides.
- `capabilities.add` / `capabilities.drop`: Linux capabilities to add/remove.
- `seccompProfile`: seccomp profile.
- `procMount`: `/proc` mount behavior.
- `windowsOptions`: Windows-specific security settings.

A read-only root filesystem may require writable mounted volumes for temporary files, caches, or generated content.

---

## 12. Deployment fields

A Deployment maintains interchangeable Pods and manages updates.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: example/api:1.0
```

### `replicas`

Desired Pod count.

### `selector`

Identifies the Pods managed by the Deployment. It must match the Pod template labels.

### `template`

Pod template:
- `template.metadata`: labels and annotations copied to created Pods.
- `template.spec`: Pod specification, including containers, volumes, probes, resources, and security settings.

Changing the Pod template normally triggers a rollout.

### `strategy`

Controls how old Pods are replaced.

`RollingUpdate` gradually replaces Pods:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 1
```

- `maxSurge`: maximum extra Pods above desired replicas during update.
- `maxUnavailable`: maximum Pods allowed to be unavailable during update.

Values can be integers or percentages, subject to API rules.

`Recreate` terminates old Pods before creating new ones. This can cause downtime but may be needed if versions cannot run together.

### Other Deployment fields

- `minReadySeconds`: how long a newly ready Pod must stay ready before being considered available.
- `revisionHistoryLimit`: number of old ReplicaSets retained for rollback history.
- `progressDeadlineSeconds`: time without progress before the Deployment reports a failed progress condition.
- `paused`: pauses rollouts.

Deployment `status` can include `replicas`, `updatedReplicas`, `readyReplicas`, `availableReplicas`, `unavailableReplicas`, `conditions`, and `observedGeneration`. These are observed values, not normal settings to author.

---

## 13. Service fields

A Service provides a stable network identity for a changing group of Pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - name: http
      port: 80
      targetPort: 8000
      protocol: TCP
```

### `type`

- `ClusterIP`: stable virtual IP accessible inside the cluster; default.
- `NodePort`: exposes a port on each node.
- `LoadBalancer`: requests an external load balancer from an integrated implementation/provider.
- `ExternalName`: DNS mapping to an external name, not a proxy.

### `selector`

Selects Pods by labels. If labels do not match, the Service will not route to those Pods.

### `ports`

- `name`: optional name, useful for multiple ports and named target ports.
- `port`: port clients use on the Service.
- `targetPort`: destination port on the Pod; number or named container port.
- `protocol`: TCP, UDP, or SCTP where supported.
- `appProtocol`: optional application protocol hint.

### `nodePort`

Port allocated on nodes for NodePort/LoadBalancer service use. The allowed range is cluster-configurable.

### `clusterIP` / `clusterIPs`

Assigned Service IP address(es). Usually allow Kubernetes to allocate them. `clusterIP: None` creates a headless Service.

### `externalName`

For an ExternalName Service:

```yaml
type: ExternalName
externalName: database.example.com
```

DNS resolution returns an external DNS name. It does not create a proxy or load balancer.

### Traffic and affinity properties

- `externalTrafficPolicy`: external traffic routing behavior, commonly `Cluster` or `Local`.
- `internalTrafficPolicy`: internal traffic routing behavior, commonly `Cluster` or `Local`.
- `sessionAffinity`: commonly `None` or `ClientIP`.
- `publishNotReadyAddresses`: publishes not-ready endpoints for certain discovery patterns.

---

## 14. Ingress fields

Ingress defines HTTP/HTTPS routing into a cluster. An Ingress controller must be installed; creating an Ingress object alone does not make a website reachable.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 8000
```

### `ingressClassName`

Names the IngressClass/controller intended to implement this Ingress. It must match an installed controller.

### `rules`

A list of routing rules. A rule can match a host and HTTP paths.

- `host`: hostname to match.
- `http.paths`: list of path rules.
- `path`: path to match, such as `/` or `/api`.
- `pathType`:
  - `Exact`: exact path.
  - `Prefix`: path prefix by path elements.
  - `ImplementationSpecific`: interpretation belongs to the controller.
- `backend.service.name`: destination Service.
- `backend.service.port.number` or `name`: destination Service port.

### `tls`

```yaml
tls:
  - hosts:
      - shop.example.com
    secretName: shop-tls
```

Names the TLS hosts and Secret containing certificate/key data.

A default backend may handle unmatched requests. Controller-specific settings are often expressed as annotations; annotation meanings are not universal. Gateway API is another, more expressive Kubernetes networking API with different resource kinds.

---

## 15. ConfigMap fields

A ConfigMap stores non-confidential configuration.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  APP_MODE: production
  LOG_LEVEL: info
```

Fields:
- `metadata`: name, namespace, labels, annotations.
- `data`: UTF-8 string key-value data.
- `binaryData`: base64-encoded binary values.
- `immutable`: when true, data cannot be changed after creation.

Consume a ConfigMap as environment variables, mounted files, or through the Kubernetes API if the application has permission.

Updating a ConfigMap does not update environment variables inside already-running containers. Mounted ConfigMap files can update eventually, but the application may need to reload them. A rollout/restart may be required.

Never store passwords/private keys in a ConfigMap.

---

## 16. Secret fields

A Secret stores sensitive configuration such as passwords, tokens, and certificates.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
type: Opaque
stringData:
  username: appuser
  password: replace-this-value
```

Fields:
- `metadata`: identity and labels.
- `type`: Secret type.
- `data`: key-value data whose values are base64-encoded in the API representation.
- `stringData`: convenient plain-string input; Kubernetes converts it into `data`.
- `immutable`: prevents data changes after creation.

Common types:
- `Opaque`: generic key-value Secret.
- `kubernetes.io/tls`: TLS certificate and private key.
- `kubernetes.io/dockerconfigjson`: container registry credentials.
- Other built-in authentication-related types.

**Security:** base64 is encoding, not encryption. Restrict Secret access with RBAC, enable encryption at rest for the cluster's Secret store, protect backups, and do not commit real credentials to Git. Consider external secret management for production.

---

## 17. ServiceAccount and RBAC

### ServiceAccount

Provides an identity for a Pod or process accessing the Kubernetes API.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-reader
  namespace: shop
automountServiceAccountToken: false
```

`automountServiceAccountToken: false` disables automatic token mounting for the account's Pods where applicable. Only grant API access when the application needs it.

### Role

Grants permissions within one namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: config-reader
  namespace: shop
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
```

Rule fields:
- `apiGroups`: API groups; `""` means the core API group.
- `resources`: resource types, such as `pods` or `configmaps`.
- `verbs`: actions such as `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`.
- `resourceNames`: optional restriction to named resources.
- `nonResourceURLs`: permissions for supported non-resource API endpoints.

### RoleBinding

Connects a Role/ClusterRole to users, groups, or ServiceAccounts:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-config-reader
  namespace: shop
subjects:
  - kind: ServiceAccount
    name: api-reader
    namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: config-reader
```

- `subjects`: identities receiving permissions.
- `roleRef.apiGroup`: RBAC API group.
- `roleRef.kind`: Role or ClusterRole.
- `roleRef.name`: referenced role.

`roleRef` is immutable after creation.

### ClusterRole and ClusterRoleBinding

ClusterRole defines reusable or cluster-wide permissions. ClusterRoleBinding grants permissions at cluster scope. Use least privilege; broad cluster permissions can give an application control over many resources.

---

## 18. StatefulSet, DaemonSet, Job, and CronJob

### StatefulSet

For workloads needing stable Pod identities and often stable storage associations.

Important fields:
- `serviceName`: governing Service, commonly headless.
- `replicas`: desired Pods.
- `selector`: selects managed Pods.
- `template`: Pod template.
- `volumeClaimTemplates`: creates a PVC for each Pod.
- `podManagementPolicy`: Pod creation/deletion ordering behavior.
- `updateStrategy`: update behavior.
- `revisionHistoryLimit`: retained revisions.

A StatefulSet does not automatically make a database highly available. Replication, backups, failover, and recovery still need design.

### DaemonSet

Ensures a Pod runs on every eligible node or a selected subset.

Important fields: `selector`, `template`, `updateStrategy`, `minReadySeconds`, and `revisionHistoryLimit`.

Common uses: node logging agents, monitoring agents, and networking components.

### Job

Runs Pods to completion.

Important fields:
- `parallelism`: maximum Pods running in parallel.
- `completions`: successful completions required.
- `activeDeadlineSeconds`: time limit.
- `backoffLimit`: retry limit for failed Pods.
- `ttlSecondsAfterFinished`: cleanup delay after completion.
- `template`: Pod template.
- `completionMode`: completion tracking mode, such as `NonIndexed` or `Indexed`.
- `suspend`: suspend/resume the Job.

Job Pod templates normally use `restartPolicy: Never` or `OnFailure`.

### CronJob

Creates Jobs on a schedule:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: example/report:1.0
```

Fields:
- `schedule`: cron expression.
- `timeZone`: schedule timezone, if supported by cluster version.
- `concurrencyPolicy`: `Allow`, `Forbid`, or `Replace`.
- `startingDeadlineSeconds`: how late a missed schedule can still start.
- `suspend`: stop new Job creation temporarily.
- `successfulJobsHistoryLimit`: successful Jobs to retain.
- `failedJobsHistoryLimit`: failed Jobs to retain.
- `jobTemplate`: Job definition.

CronJobs do not guarantee perfectly exact execution time. Make scheduled tasks safe against duplicate or delayed runs.

---

## 19. PersistentVolume, PersistentVolumeClaim, StorageClass

### PersistentVolume (PV)

Represents storage available to the cluster.

Common fields:
- `capacity`: storage size.
- `volumeMode`: `Filesystem` or `Block`.
- `accessModes`: supported access pattern.
- `persistentVolumeReclaimPolicy`: what happens after the claim is released.
- `storageClassName`: associated StorageClass.
- `mountOptions`: storage-specific mount options.
- `csi`: CSI driver and volume details.
- `nodeAffinity`: node placement constraints for local/topology-aware storage.

### PersistentVolumeClaim (PVC)

An application's request for storage:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard
```

Fields:
- `accessModes`: requested access pattern.
- `resources.requests.storage`: requested capacity.
- `storageClassName`: storage class; omitted behavior depends on default class configuration.
- `volumeMode`: filesystem or block.
- `selector`: optional PV label selector.
- `dataSource` / `dataSourceRef`: supported snapshot or PVC clone source.
- `volumeName`: explicit PV binding in supported cases.

Common access modes:
- `ReadWriteOnce` (RWO): read-write mounting by one node; multiple Pods on that node may be able to use it, depending on storage.
- `ReadOnlyMany` (ROX): read-only mounting by many nodes, if supported.
- `ReadWriteMany` (RWX): read-write mounting by many nodes, if supported.
- `ReadWriteOncePod` (RWOP): read-write mounting by one Pod, if supported by the driver/cluster.

Access modes are not a complete application-level locking system.

### StorageClass

Defines dynamic provisioning:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: example-storage
provisioner: example.csi.driver
parameters:
  type: fast
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

Fields:
- `provisioner`: storage driver/provisioner.
- `parameters`: driver-specific settings.
- `reclaimPolicy`: default reclaim behavior.
- `mountOptions`: mount settings.
- `allowVolumeExpansion`: permit expansion where supported.
- `volumeBindingMode`: commonly `Immediate` or `WaitForFirstConsumer`.
- `allowedTopologies`: topology restrictions.

The provisioner and parameters depend on your environment. Do not copy cloud-specific settings into Docker Desktop without checking available storage drivers.

---

## 20. HorizontalPodAutoscaler (HPA)

HPA changes the replica count of a scalable workload based on metrics.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Fields:
- `scaleTargetRef`: target workload.
- `minReplicas`: lowest replica count.
- `maxReplicas`: highest replica count.
- `metrics`: metrics used to calculate replica count.
- `behavior`: optional scale-up/scale-down policies.

Metric types include `Resource`, `Pods`, `Object`, and `External`. CPU utilization targets normally depend on resource requests. Metrics Server or another appropriate metrics provider must be available.

HPA can increase Pods; it does not create more CPU or memory capacity in the cluster.

---

## 21. NetworkPolicy

NetworkPolicy controls traffic to/from selected Pods if the cluster network plugin enforces it.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8000
```

Fields:
- `podSelector`: Pods affected by the policy.
- `policyTypes`: `Ingress`, `Egress`, or both.
- `ingress`: allowed incoming connection rules.
- `egress`: allowed outgoing connection rules.
- `from` / `to`: peer selectors or network blocks.
- `ports`: allowed ports and protocols.

A cluster's CNI/network plugin must enforce NetworkPolicy. A manifest can be accepted without the expected traffic filtering if the network implementation does not support it.

---

## 22. Namespace, ResourceQuota, and LimitRange

### Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    environment: development
```

A Namespace groups namespaced resources. The Namespace object itself is cluster-scoped and does not have a `metadata.namespace` of its own. Namespaces help organize workloads but are not a complete security boundary.

### ResourceQuota

Limits aggregate resource consumption in a namespace:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shop-quota
  namespace: shop
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
    pods: "20"
```

`hard` contains maximum aggregate quantities for the listed resource names. Quotas can constrain Pod counts, CPU, memory, storage, and other supported resources.

### LimitRange

Sets defaults and minimum/maximum resource values:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limits
  namespace: shop
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      default:
        cpu: 500m
        memory: 512Mi
      max:
        cpu: "1"
        memory: 1Gi
      min:
        cpu: 50m
        memory: 64Mi
```

Fields:
- `limits`: list of rules.
- `type`: target such as Container, Pod, or PVC where supported.
- `default`: default limits.
- `defaultRequest`: default requests.
- `max`: maximum values.
- `min`: minimum values.
- `maxLimitRequestRatio`: maximum limit/request ratio.

---

## 23. Other metadata and API concepts

- `ownerReferences`: ownership relationship, such as a ReplicaSet owning Pods.
- `finalizers`: cleanup handlers that delay deletion. Do not remove them blindly; doing so can skip cleanup.
- `managedFields`: field-management information maintained by the API server.
- Downward API: exposes selected Pod metadata and resource values to containers without requiring an API request.

---

## 24. Complete example: React frontend and Django backend

This learning example assumes:
- React image serves the production build on port 80.
- Django image runs an application server on port 8000 and listens on `0.0.0.0`.
- Images have already been built and pushed to a registry accessible by the cluster.

It does not include a database, TLS, persistent uploads, or an installed Ingress controller.

Save as `shop.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: django-config
  namespace: shop
data:
  DJANGO_DEBUG: "false"
  DJANGO_ALLOWED_HOSTS: "shop.example.com,localhost"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: django
  namespace: shop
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
          image: registry.example.com/shop/django:v1
          ports:
            - name: http
              containerPort: 8000
          env:
            - name: DJANGO_DEBUG
              valueFrom:
                configMapKeyRef:
                  name: django-config
                  key: DJANGO_DEBUG
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: django-database
                  key: password
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          readinessProbe:
            httpGet:
              path: /health/ready
              port: http
          livenessProbe:
            httpGet:
              path: /health/live
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: django
  namespace: shop
spec:
  selector:
    app: django
  ports:
    - name: http
      port: 8000
      targetPort: http
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: react
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: react
  template:
    metadata:
      labels:
        app: react
    spec:
      containers:
        - name: react
          image: registry.example.com/shop/react:v1
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: react
  namespace: shop
spec:
  selector:
    app: react
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: shop
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: django
                port:
                  number: 8000
          - path: /
            pathType: Prefix
            backend:
              service:
                name: react
                port:
                  number: 80
```

Create the Secret separately, replacing the placeholder locally. Do not commit real credentials:

```bash
kubectl create secret generic django-database \
  --namespace shop \
  --from-literal=password='REPLACE_WITH_REAL_PASSWORD'
```

Apply and inspect:

```bash
kubectl apply -f shop.yaml
kubectl get all -n shop
kubectl get ingress -n shop
kubectl describe deployment django -n shop
kubectl logs deployment/django -n shop
```

How the pieces connect:
1. Namespace `shop` groups the resources.
2. ConfigMap stores non-secret settings.
3. Secret stores the database password.
4. Django Deployment maintains Django Pods.
5. Django Service gives those Pods a stable in-cluster address.
6. React Deployment maintains frontend Pods.
7. React Service gives those Pods a stable address.
8. Ingress routes `/api` to Django and `/` to React, if a compatible controller is installed.

Replace example image names, hostname, health paths, and configuration with values matching your own application. The example's Secret must be created before the Django Pod can resolve its required key.

---

## 25. Common YAML mistakes

1. **Selector and labels do not match.** A Deployment's selector must match its Pod template labels.
2. **Service selects the wrong Pods.** If selector is `app: api`, the Pods need that label.
3. **Confusing ports.** Container `containerPort` describes the container port; Service `port` is the Service port; `targetPort` is the Pod destination.
4. **Assuming containerPort publishes to your PC.** It does not. Use a Service and suitable access method.
5. **Putting passwords in ConfigMaps.** Use Secrets or external secret management.
6. **Assuming base64 is encryption.** It is reversible encoding.
7. **Using mutable `latest` tags without a reason.** It makes image versions harder to reproduce.
8. **Poor health-check design.** Readiness and liveness answer different questions.
9. **PVC remains Pending.** Check StorageClass, provisioner, capacity, access modes, and events.
10. **Ingress does not work.** Check controller installation, class, DNS, TLS Secret, Service endpoints, and firewall.
11. **Wrong field location or API version.** A field can be valid in one resource but invalid in another.

---

## 26. How to discover any property with kubectl

You do not need to memorize every field. Use `kubectl explain`.

```bash
kubectl explain deployment
kubectl explain deployment.spec
kubectl explain deployment.spec.strategy
kubectl explain deployment.spec.template.spec.containers
kubectl explain pod.spec.containers.resources
kubectl explain service.spec.ports
kubectl explain ingress.spec.rules
```

General pattern:

```bash
kubectl explain RESOURCE.FIELD.SUBFIELD
```

Use recursive output for a focused section:

```bash
kubectl explain pod.spec --recursive
kubectl explain deployment.spec --recursive
kubectl explain service.spec --recursive
```

If a field is unknown, check the resource's API version, Kubernetes version, and whether a CRD is installed.

### Validate without applying

```bash
kubectl apply --dry-run=client -f shop.yaml
kubectl apply --dry-run=server -f shop.yaml
```

Server-side dry run validates against the API server without persisting the objects, where supported.

### Inspect live objects

```bash
kubectl get deployment django -n shop -o yaml
kubectl describe deployment django -n shop
kubectl get pods -n shop -o wide
```

Live YAML includes generated fields such as `status`, `uid`, and `resourceVersion`. Do not blindly copy generated values into source manifests.

### Discover APIs

```bash
kubectl api-resources
kubectl api-versions
kubectl version
kubectl api-resources --api-group=apps
kubectl api-resources --api-group=networking.k8s.io
```

### Official documentation

- Concepts: https://kubernetes.io/docs/concepts/
- Workloads: https://kubernetes.io/docs/concepts/workloads/
- Services and networking: https://kubernetes.io/docs/concepts/services-networking/
- Configuration: https://kubernetes.io/docs/concepts/configuration/
- Storage: https://kubernetes.io/docs/concepts/storage/
- Security: https://kubernetes.io/docs/concepts/security/
- API reference: https://kubernetes.io/docs/reference/kubernetes-api/

CRDs add resource kinds and fields beyond the built-in Kubernetes API. Their schema comes from the CRD/operator that installs them.

---

## 27. Useful kubectl command reference

| Command | Purpose |
|---|---|
| `kubectl apply -f file.yaml` | Create/update objects from YAML |
| `kubectl delete -f file.yaml` | Delete objects described by YAML |
| `kubectl get pods` | List Pods in current namespace |
| `kubectl get all -n shop` | List common resources in a namespace |
| `kubectl get deployments -A` | List Deployments in all namespaces |
| `kubectl describe pod POD -n shop` | Detailed Pod information and events |
| `kubectl logs POD -n shop` | Read container logs |
| `kubectl logs POD -c CONTAINER -n shop` | Read a specific container's logs |
| `kubectl logs deployment/api -n shop` | Read logs through a workload selector |
| `kubectl exec -it POD -n shop -- sh` | Open a shell if the image contains one |
| `kubectl port-forward service/api 8080:80 -n shop` | Forward local port 8080 to Service port 80 |
| `kubectl rollout status deployment/api -n shop` | Wait for rollout |
| `kubectl rollout history deployment/api -n shop` | Show rollout revisions |
| `kubectl rollout undo deployment/api -n shop` | Roll back Deployment |
| `kubectl scale deployment/api --replicas=3 -n shop` | Change replica count |
| `kubectl explain deployment.spec` | Explain fields |
| `kubectl get RESOURCE -o yaml` | Display an object as YAML |
| `kubectl get events -n shop --sort-by=.metadata.creationTimestamp` | Inspect namespace events |

---

## 28. Mental checklist when reading a manifest

1. Which API schema? `apiVersion`.
2. What object? `kind`.
3. What is its identity? `metadata.name`, `metadata.namespace`.
4. How is it organized/selected? `labels`, `selector`.
5. What desired state? `spec`.
6. If it creates Pods, what runs? `template.spec.containers`.
7. Where does configuration come from? `env`, `envFrom`, ConfigMaps, Secrets.
8. Where is data stored? `volumes`, `volumeMounts`, PVCs, StorageClasses.
9. How is health checked? Probes.
10. What capacity is needed? Resource requests and limits.
11. How is it reached? Service and Ingress/Gateway.
12. Who can access it? ServiceAccounts, RBAC, security contexts, NetworkPolicies.
13. What is happening now? `status`, events, logs, and `kubectl describe`.

### Recommended learning order

1. YAML syntax and top-level fields.
2. Pod, container, image, command, args, ports, environment.
3. Labels, selectors, Deployment, replicas.
4. Service and its ports.
5. ConfigMap and Secret.
6. Volumes, PVC, StorageClass.
7. Readiness, liveness, startup probes.
8. Requests, limits, security context.
9. Ingress and NetworkPolicy.
10. StatefulSet, Job, CronJob, RBAC, HPA.

**Core lesson:** A field's meaning depends on its exact location and resource schema. `port` under a Service is not the same field as `containerPort` under a container. When unsure, run `kubectl explain` on the complete field path.
