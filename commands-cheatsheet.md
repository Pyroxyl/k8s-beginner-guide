# Kubectl Commands Cheatsheet

A comprehensive reference of common kubectl commands organized by category.

## Table of Contents

1. [Cluster Information](#cluster-information)
2. [Working with Pods](#working-with-pods)
3. [Working with Deployments](#working-with-deployments)
4. [Working with Services](#working-with-services)
5. [Viewing Logs & Events](#viewing-logs--events)
6. [Executing Commands](#executing-commands)
7. [Port Forwarding](#port-forwarding)
8. [Creating & Applying Manifests](#creating--applying-manifests)
9. [Deleting Resources](#deleting-resources)
10. [Debugging & Troubleshooting](#debugging--troubleshooting)

---

## Cluster Information

### Get Cluster Status
```bash
# Check if cluster is running
kubectl cluster-info

# Get nodes in the cluster
kubectl get nodes

# Detailed node information
kubectl describe node

# View cluster version
kubectl version
```

### Get All Resources
```bash
# All resources in current namespace
kubectl get all

# All resources in all namespaces
kubectl get all --all-namespaces

# List namespaces
kubectl get namespaces
kubectl get ns
```

---

## Working with Pods

### List Pods
```bash
# List pods in current namespace (default)
kubectl get pods

# List pods with more details
kubectl get pods -o wide

# List pods in all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A

# List pods with labels
kubectl get pods --show-labels

# Find pods by label
kubectl get pods -l app=nginx
kubectl get pods -l app=nginx,tier=frontend
```

### Pod Details
```bash
# Describe a specific pod
kubectl describe pod <pod-name>

# Show pod YAML configuration
kubectl get pod <pod-name> -o yaml

# Show pod in JSON format
kubectl get pod <pod-name> -o json

# Watch pod status in real-time
kubectl get pod <pod-name> -w
```

### Create Pods (Direct - Not Recommended)
```bash
# Create a pod from image (temporary)
kubectl run nginx --image=nginx:latest

# Create and expose a pod
kubectl run nginx --image=nginx:latest --port=80 --expose
```

---

## Working with Deployments

### List Deployments
```bash
# List deployments
kubectl get deployments
kubectl get deploy

# List with more details
kubectl get deployments -o wide

# Watch deployments
kubectl get deployments -w
```

### Deployment Details
```bash
# Describe a deployment
kubectl describe deployment <deployment-name>

# View deployment YAML
kubectl get deployment <deployment-name> -o yaml

# View rollout history
kubectl rollout history deployment/<deployment-name>
```

### Apply Manifests
```bash
# Create/update a deployment
kubectl apply -f deployment.yaml

# Apply multiple files
kubectl apply -f deployments/

# Apply from URL
kubectl apply -f https://example.com/deployment.yaml
```

### Scale Deployments
```bash
# Scale to 3 replicas
kubectl scale deployment <deployment-name> --replicas=3

# Scale to 1 replica
kubectl scale deployment <deployment-name> --replicas=1

# Autoscale (requires metrics server)
kubectl autoscale deployment <deployment-name> --min=2 --max=10
```

### Updates & Rollbacks
```bash
# Update image in deployment
kubectl set image deployment/<name> <container>=<image>:<tag>

# Example: Update nginx to new version
kubectl set image deployment/nginx-deployment nginx=nginx:1.21

# Check rollout status
kubectl rollout status deployment/<deployment-name>

# Undo last rollout
kubectl rollout undo deployment/<deployment-name>

# Rollback to specific revision
kubectl rollout undo deployment/<deployment-name> --to-revision=2

# Pause rollouts (for batch updates)
kubectl rollout pause deployment/<deployment-name>

# Resume rollouts
kubectl rollout resume deployment/<deployment-name>
```

---

## Working with Services

### List Services
```bash
# List services
kubectl get services
kubectl get svc

# List services with more details
kubectl get svc -o wide

# Get service endpoints
kubectl get endpoints
```

### Service Details
```bash
# Describe a service
kubectl describe service <service-name>

# View service YAML
kubectl get service <service-name> -o yaml
```

### Expose Deployments as Services
```bash
# Expose deployment as ClusterIP (default)
kubectl expose deployment <deployment-name> --port=80 --target-port=8080

# Expose as NodePort
kubectl expose deployment <deployment-name> --type=NodePort --port=80

# Expose with custom NodePort
kubectl expose deployment <deployment-name> --type=NodePort --port=80 --target-port=8080 --name=<service-name>
```

### Access Services
```bash
# Access via port-forward (covered below)
kubectl port-forward svc/<service-name> 8080:80

# Get service URL (Minikube)
minikube service <service-name>

# Get service URL (curl-friendly)
minikube service <service-name> --url
```

---

## Viewing Logs & Events

### Pod Logs
```bash
# View logs from a pod
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs <pod-name> -f

# View logs from specific container in multi-container pod
kubectl logs <pod-name> -c <container-name>

# View logs from all containers
kubectl logs <pod-name> --all-containers=true

# View logs from deployment (all pods)
kubectl logs deployment/<deployment-name>

# View logs from last 100 lines
kubectl logs <pod-name> --tail=100

# View logs from last 10 minutes
kubectl logs <pod-name> --since=10m
```

### Deployment Logs
```bash
# View logs from all pods in deployment
kubectl logs deployment/<deployment-name>

# View logs from all containers
kubectl logs deployment/<deployment-name> --all-containers=true

# Follow logs
kubectl logs deployment/<deployment-name> -f
```

### Events
```bash
# View cluster events
kubectl get events

# Watch events
kubectl get events -w

# View events for specific resource
kubectl describe pod <pod-name>   # Shows events at bottom

# View events in all namespaces
kubectl get events --all-namespaces
```

---

## Executing Commands

### Execute Commands in Pods
```bash
# Execute single command
kubectl exec <pod-name> -- <command>

# Enter interactive shell
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -- /bin/bash

# Execute in specific container
kubectl exec -it <pod-name> -c <container-name> -- /bin/sh

# Execute in deployment (any pod)
kubectl exec -it deployment/<deployment-name> -- /bin/sh

# Copy files from pod
kubectl cp <pod-name>:/path/to/file ./local-file

# Copy files to pod
kubectl cp ./local-file <pod-name>:/path/to/file
```

### Common Container Commands
```bash
# Check if application is running
kubectl exec <pod-name> -- ps aux

# Test network connectivity
kubectl exec <pod-name> -- curl http://localhost:8080

# Check environment variables
kubectl exec <pod-name> -- env

# List files
kubectl exec <pod-name> -- ls -la

# Check listening ports
kubectl exec <pod-name> -- netstat -an | grep LISTEN

# Check DNS
kubectl exec <pod-name> -- nslookup kubernetes.default
```

---

## Port Forwarding

### Forward Pod Port
```bash
# Forward local port to pod port
kubectl port-forward <pod-name> 8080:8080

# Forward to different local port
kubectl port-forward <pod-name> 9090:8080

# Allow external connections
kubectl port-forward <pod-name> 8080:8080 --address 0.0.0.0

# Background process
kubectl port-forward <pod-name> 8080:8080 &
```

### Forward Service Port
```bash
# Forward to service
kubectl port-forward svc/<service-name> 8080:80

# Forward PostgreSQL
kubectl port-forward svc/postgres-deployment 5432:5432

# Forward Redis
kubectl port-forward svc/redis-deployment 6379:6379
```

---

## Creating & Applying Manifests

### Apply Manifests
```bash
# Apply single file
kubectl apply -f deployment.yaml

# Apply all files in directory
kubectl apply -f ./deployments/

# Apply from URL
kubectl apply -f https://example.com/manifest.yaml

# Dry run (preview changes)
kubectl apply -f deployment.yaml --dry-run=client

# Apply with verbose output
kubectl apply -f deployment.yaml -v=8
```

### Create vs Apply
```bash
# Create (fails if exists)
kubectl create -f deployment.yaml

# Apply (creates or updates)
kubectl apply -f deployment.yaml
```

### Generating Manifests
```bash
# Generate deployment YAML (not applied)
kubectl create deployment nginx --image=nginx:latest --dry-run=client -o yaml

# Generate service YAML
kubectl expose pod nginx-pod --port=80 --dry-run=client -o yaml

# Generate with specific replicas
kubectl create deployment app --image=myapp:v1 --replicas=3 --dry-run=client -o yaml
```

---

## Deleting Resources

### Delete Pods
```bash
# Delete single pod
kubectl delete pod <pod-name>

# Delete multiple pods
kubectl delete pod <pod1> <pod2> <pod3>

# Delete pods by label
kubectl delete pods -l app=nginx

# Delete all pods in namespace
kubectl delete pods --all
```

### Delete Deployments
```bash
# Delete deployment (cascades to pods)
kubectl delete deployment <deployment-name>

# Delete multiple deployments
kubectl delete deployment <name1> <name2>

# Delete by manifest file
kubectl delete -f deployment.yaml
```

### Delete Services
```bash
# Delete service
kubectl delete service <service-name>

# Delete service and related pods
kubectl delete service,deployment <name>
```

### Delete Everything
```bash
# Delete all resources in namespace
kubectl delete all --all

# Delete all with specific label
kubectl delete all -l app=nginx
```

---

## Debugging & Troubleshooting

### Describe Resources
```bash
# Describe pod (shows events, conditions)
kubectl describe pod <pod-name>

# Describe deployment
kubectl describe deployment <deployment-name>

# Describe service
kubectl describe service <service-name>

# Describe node
kubectl describe node <node-name>
```

### View Resource Status
```bash
# Watch pod creation
kubectl get pods -w

# Watch deployment rollout
kubectl get deployment <name> -w

# Get pod conditions
kubectl get pod <pod-name> -o jsonpath='{.status.conditions[*]}'
```

### Troubleshooting Commands
```bash
# Get all events
kubectl get events --sort-by='.lastTimestamp'

# Check pod logs for errors
kubectl logs <pod-name> | grep -i error

# Check pod resource usage
kubectl top pods

# Check node resource usage
kubectl top nodes

# Verify pod networking
kubectl exec <pod-name> -- ping <service-name>

# Check DNS resolution
kubectl exec <pod-name> -- nslookup <service-name>

# Verify service endpoints
kubectl get endpoints <service-name>

# Check if container is ready
kubectl get pod <pod-name> -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
```

### In-Pod Debugging
```bash
# Interactive shell
kubectl exec -it <pod-name> -- /bin/sh

# Check listening ports
netstat -an | grep LISTEN

# Check environment
env

# Test connectivity to service
curl postgres-deployment:5432

# DNS lookup
nslookup postgres-deployment

# Check files
ls -la /

# Check running processes
ps aux
```

### Common Debugging Workflow
```bash
# 1. Check all resources
kubectl get all

# 2. Describe problematic pod
kubectl describe pod <pod-name>

# 3. Check logs
kubectl logs <pod-name>

# 4. Get detailed pod info
kubectl get pod <pod-name> -o yaml

# 5. Execute commands in pod
kubectl exec -it <pod-name> -- /bin/sh

# 6. Check events
kubectl get events --sort-by='.lastTimestamp'
```

---

## Output Formatting

### Output Formats
```bash
# Default output
kubectl get pods

# Wide output (more columns)
kubectl get pods -o wide

# YAML output
kubectl get pod <pod-name> -o yaml

# JSON output
kubectl get pod <pod-name> -o json

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
```

### Filtering & Sorting
```bash
# Filter by label
kubectl get pods -l app=nginx

# Filter by field
kubectl get pods --field-selector=status.phase=Running

# Sort by column
kubectl get pods --sort-by=.metadata.creationTimestamp

# Limit results
kubectl get pods | head -10
```

---

## Common Aliases (Add to ~/.bashrc or ~/.zshrc)

```bash
alias k='kubectl'
alias kg='kubectl get'
alias kd='kubectl describe'
alias kl='kubectl logs'
alias ke='kubectl exec'
alias ka='kubectl apply'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgd='kubectl get deploy'
alias kdp='kubectl describe pod'
alias kdd='kubectl describe deploy'
alias kds='kubectl describe svc'
```

---

## Quick Reference by Task

| Task | Command |
|------|---------|
| List pods | `kubectl get pods` |
| View pod logs | `kubectl logs <pod>` |
| Enter pod shell | `kubectl exec -it <pod> -- /bin/sh` |
| Deploy application | `kubectl apply -f manifest.yaml` |
| Scale deployment | `kubectl scale deployment <name> --replicas=3` |
| Expose service | `kubectl expose deployment <name> --port=80` |
| Port forward | `kubectl port-forward svc/<name> 8080:80` |
| Describe resource | `kubectl describe <type> <name>` |
| Delete resource | `kubectl delete <type> <name>` |
| View resource YAML | `kubectl get <type> <name> -o yaml` |

---

**Tip**: Use `kubectl <command> --help` for detailed help on any command!
