
# KUBECTX AND KUBENS — COMPLETE GUIDE

## 1. Introduction

When working with Kubernetes, you may manage multiple clusters and namespaces.

For example, you might have:

- Docker Desktop Kubernetes cluster.
- Minikube cluster.
- A development cluster.
- A production cluster.
- Different namespaces such as default, database, frontend and backend.

Kubernetes provides `kubectl` for managing these resources.

However, repeatedly switching between clusters and namespaces using kubectl can become inconvenient.

Two useful tools solve this problem:

1. **kubectx:** Makes switching between Kubernetes contexts easier.
2. **kubens:** Makes switching between Kubernetes namespaces easier.

Both tools are commonly used alongside kubectl.

---

# 2. Understanding Kubernetes Contexts

Before learning kubectx, understand what a Kubernetes context means.

A context is a configuration that tells kubectl which Kubernetes cluster, user credentials and namespace to use.

A context generally contains three important things:

| Component | Meaning |
|---|---|
| Cluster | The Kubernetes cluster to connect to |
| User | The credentials used to authenticate |
| Namespace | The default namespace for commands |

For example, your kubeconfig might contain:

```yaml
apiVersion: v1

clusters:
  - name: docker-desktop
    cluster:
      server: https://kubernetes.example

users:
  - name: docker-desktop-user
    user:
      token: example-token

contexts:
  - name: docker-desktop
    context:
      cluster: docker-desktop
      user: docker-desktop-user
      namespace: default

current-context: docker-desktop
```

This is an illustrative example, not necessarily your actual kubeconfig.

## 2.1 What is kubeconfig?

Kubeconfig is the configuration file kubectl uses to know how to connect to Kubernetes clusters.

On Windows, its default location is:

```text
C:\Users\YOUR_USERNAME\.kube\config
```

You can inspect your current configuration using:

```powershell
kubectl config view
```

Display only the current context:

```powershell
kubectl config current-context
```

List all configured contexts:

```powershell
kubectl config get-contexts
```

---

# 3. What Is kubectx?

`kubectx` is a command-line utility that makes switching between Kubernetes contexts easier.

Remember:

A context identifies the cluster, user and default namespace configuration used by kubectl.

Imagine you have these contexts:

```text
docker-desktop
minikube
development
production
```

Without kubectx, you switch using:

```powershell
kubectl config use-context docker-desktop

kubectl config use-context minikube

kubectl config use-context production
```

With kubectx:

```powershell
kubectx docker-desktop

kubectx minikube

kubectx production
```

It is shorter and easier to remember.

## 3.1 Important kubectx commands

### List available contexts

```powershell
kubectx
```

Displays the available Kubernetes contexts.

### Switch to a context

```powershell
kubectx docker-desktop
```

Switches to the Docker Desktop context.

### Display the current context

```powershell
kubectx -c
```

Displays the currently selected context.

### Switch to the previous context

```powershell
kubectx -
```

If you were previously using Minikube and switched to Docker Desktop, this command takes you back to Minikube.

### Rename a context

```powershell
kubectx OLD_NAME=NEW_NAME
```

Example:

```powershell
kubectx docker-desktop=local-kubernetes
```

Renames the context in your kubeconfig.

### Delete a context

```powershell
kubectx -d context-name
```

Example:

```powershell
kubectx -d minikube
```

WARNING: This deletes the context entry from your kubeconfig. It does not delete the actual Kubernetes cluster.

---

# 4. What Is kubens?

`kubens` is a command-line utility for switching between Kubernetes namespaces.

Remember:

A namespace is a logical separation of resources inside a Kubernetes cluster.

For example:

```text
Kubernetes Cluster
|
|-- default
|-- kube-system
|-- database
|-- frontend
|-- backend
```

Without kubens, you might repeatedly write:

```powershell
kubectl get pods -n database

kubectl get services -n database

kubectl get deployments -n database
```

With kubens, first switch to the database namespace:

```powershell
kubens database
```

Then execute:

```powershell
kubectl get pods

kubectl get services

kubectl get deployments
```

kubectl uses the selected namespace as the default for namespaced commands.

## 4.1 Important kubens commands

### List available namespaces

```powershell
kubens
```

### Switch to a namespace

```powershell
kubens database
```

### Switch to the default namespace

```powershell
kubens default
```

### Switch to the kube-system namespace

```powershell
kubens kube-system
```

### Switch to the previous namespace

```powershell
kubens -
```

This returns to the previously selected namespace.

---

# 5. Difference Between kubectx, kubens and kubectl

| Tool | Main responsibility |
|---|---|
| kubectl | Manage Kubernetes resources |
| kubectx | Switch Kubernetes contexts |
| kubens | Switch Kubernetes namespaces |

Think about them this way:

- kubectl is the main management tool.
- kubectx selects the Kubernetes context.
- kubens selects the default namespace.

Example workflow:

```powershell
# Select a Kubernetes cluster
kubectx docker-desktop

# Select a namespace
kubens database

# List Pods in the selected namespace
kubectl get pods

# List Services in the selected namespace
kubectl get services

# Describe a Deployment
kubectl describe deployment mongo-deployment
```

---

# 6. Installing kubectx and kubens on Windows

You can install these utilities using a Windows package manager.

## 6.1 Install using WinGet

Open PowerShell.

Install kubectx:

```powershell
winget install --id ahmetb.kubectx
```

Install kubens:

```powershell
winget install --id ahmetb.kubens
```

If WinGet cannot find either package, search for its current package identifier:

```powershell
winget search kubectx

winget search kubens
```

Then install using the identifier returned by the search.

## 6.2 Verify installation

Try:

```powershell
kubectx
```

Then:

```powershell
kubens
```

If Windows reports that a command is not recognized, check whether the installation directory is included in your PATH environment variable.

Close and reopen PowerShell after installation.

---

# 7. Practical Examples

Assume your kubeconfig contains these contexts:

```text
docker-desktop
minikube
development
```

And your Docker Desktop cluster contains:

```text
default
kube-system
database
frontend
backend
```

## Example 1: Switch to Docker Desktop

```powershell
kubectx docker-desktop
```

Verify:

```powershell
kubectl config current-context
```

## Example 2: Switch to the database namespace

```powershell
kubens database
```

Verify:

```powershell
kubectl config view --minify
```

## Example 3: List MongoDB Pods

```powershell
kubectl get pods
```

Because database is the selected namespace, Kubernetes lists Pods in database.

## Example 4: Switch to frontend

```powershell
kubens frontend
```

List its Pods:

```powershell
kubectl get pods
```

## Example 5: Return to the previous namespace

```powershell
kubens -
```

## Example 6: Switch to Minikube

```powershell
kubectx minikube
```

Check the selected cluster:

```powershell
kubectl cluster-info
```

Remember that Minikube must already be installed and its context must exist.

---

# 8. kubectl Commands That Work Alongside kubectx and kubens

These commands are useful when managing multiple contexts and namespaces.

## Context commands

List contexts:

```powershell
kubectl config get-contexts
```

Display current context:

```powershell
kubectl config current-context
```

Switch context without kubectx:

```powershell
kubectl config use-context docker-desktop
```

Rename context:

```powershell
kubectl config rename-context OLD_NAME NEW_NAME
```

Delete context:

```powershell
kubectl config delete-context CONTEXT_NAME
```

## Namespace commands

List namespaces:

```powershell
kubectl get namespaces
```

Create a namespace:

```powershell
kubectl create namespace database
```

Describe a namespace:

```powershell
kubectl describe namespace database
```

Delete a namespace:

```powershell
kubectl delete namespace database
```

WARNING: Deleting a namespace also deletes the namespaced resources inside it. Be careful when using this command.

List Pods in all namespaces:

```powershell
kubectl get pods --all-namespaces
```

Equivalent:

```powershell
kubectl get pods -A
```

Get Services in every namespace:

```powershell
kubectl get services -A
```

---

# 9. Important: Context Switching Does Not Create a Cluster

This is an important distinction.

Running:

```powershell
kubectx minikube
```

does not install or create Minikube.

It only switches to an existing context named minikube.

Similarly:

```powershell
kubens database
```

does not create the database namespace.

The namespace must already exist.

To create it:

```powershell
kubectl create namespace database
```

Then:

```powershell
kubens database
```

---

# 10. Understanding the Relationship Between Contexts and Namespaces

A Kubernetes cluster can contain many namespaces.

A kubeconfig can also contain multiple contexts.

For example:

```text
Kubeconfig
|
|-- Context: docker-desktop
|      |
|      |-- Cluster: Docker Desktop
|      |-- User: Docker Desktop user
|      |-- Namespace: default
|
|-- Context: minikube
|      |
|      |-- Cluster: Minikube
|      |-- User: Minikube user
|      |-- Namespace: default
|
|-- Context: production
       |
       |-- Cluster: Production cluster
       |-- User: Production user
       |-- Namespace: production
```

The important point:

A context can have a default namespace.

When you use kubens, it changes the namespace associated with your current context.

For example:

```powershell
kubectx docker-desktop

kubens database
```

Your selected context remains Docker Desktop, but its default namespace changes to database.

---

# 11. Useful Troubleshooting

## Problem 1: kubectx is not recognized

Example:

```text
kubectx : The term 'kubectx' is not recognized
```

Possible causes:

- It is not installed.
- Its executable directory is missing from PATH.
- PowerShell was not restarted after installation.

Check:

```powershell
where.exe kubectx
```

## Problem 2: Context does not exist

Example:

```text
Error: context "minikube" does not exist
```

Check:

```powershell
kubectl config get-contexts
```

You can only switch to a context that exists in your kubeconfig.

## Problem 3: Namespace does not exist

Example:

```text
Error: namespace "database" not found
```

Check:

```powershell
kubectl get namespaces
```

Create it if necessary:

```powershell
kubectl create namespace database
```

## Problem 4: kubectl connects to the wrong cluster

Check the current context:

```powershell
kubectx -c
```

Switch to the correct context:

```powershell
kubectx docker-desktop
```

Then verify:

```powershell
kubectl cluster-info
```

## Problem 5: A command displays resources from the wrong namespace

Check your current namespace:

```powershell
kubectl config view --minify
```

Switch to the correct namespace:

```powershell
kubens database
```

You can also explicitly specify a namespace:

```powershell
kubectl get pods -n database
```

---

# 12. Practical Exercise With Docker Desktop Kubernetes

Use your existing Docker Desktop Kubernetes cluster.

### Step 1: Check your contexts

```powershell
kubectx
```

### Step 2: Select Docker Desktop

```powershell
kubectx docker-desktop
```

### Step 3: Check available namespaces

```powershell
kubens
```

### Step 4: Create a test namespace

```powershell
kubectl create namespace kubectx-practice
```

### Step 5: Switch to the new namespace

```powershell
kubens kubectx-practice
```

### Step 6: Create an Nginx Pod

```powershell
kubectl run nginx-test --image=nginx:alpine
```

### Step 7: Check the Pod

```powershell
kubectl get pods
```

### Step 8: Describe the Pod

```powershell
kubectl describe pod nginx-test
```

### Step 9: Switch back to default

```powershell
kubens default
```

The Nginx Pod will not appear in the normal default-namespace listing because it belongs to kubectx-practice.

Find it:

```powershell
kubectl get pods -n kubectx-practice
```

### Step 10: Clean up

```powershell
kubectl delete namespace kubectx-practice
```

This removes the practice namespace and its namespaced resources.

---

# 13. Quick Command Reference

## kubectx

```powershell
kubectx
kubectx -c
kubectx docker-desktop
kubectx minikube
kubectx -
kubectx OLD_NAME=NEW_NAME
kubectx -d CONTEXT_NAME
```

## kubens

```powershell
kubens
kubens default
kubens kube-system
kubens database
kubens -
```

## kubectl context commands

```powershell
kubectl config get-contexts
kubectl config current-context
kubectl config use-context CONTEXT_NAME
kubectl config view
kubectl config view --minify
```

## kubectl namespace commands

```powershell
kubectl get namespaces
kubectl create namespace NAMESPACE_NAME
kubectl describe namespace NAMESPACE_NAME
kubectl delete namespace NAMESPACE_NAME
kubectl get pods -A
kubectl get services -A
```

---

# 14. Final Summary

| Concept | Explanation |
|---|---|
| Kubernetes | Container orchestration platform |
| kubectl | Main command-line tool for Kubernetes |
| kubeconfig | Configuration file used by kubectl |
| Context | Specifies cluster, user and default namespace |
| kubectx | Simplifies switching between contexts |
| Namespace | Logical separation of resources in a cluster |
| kubens | Simplifies switching between namespaces |

Remember these two commands:

```powershell
kubectx docker-desktop
kubens database
```

The first selects your Kubernetes context.

The second selects your namespace.

Then use kubectl to manage your Kubernetes resources.