# Kubernetes Quick Reference: Key Concepts

A concise reference guide for essential Kubernetes terminology and concepts.

## Core Resources

### Pod
The smallest deployable unit in Kubernetes. A wrapper around one or more containers that run together.
- **Characteristics**: Ephemeral, single IP address, shared network namespace
- **Use**: Rarely created directly; use Deployments instead
- **Example**: A single Nginx container or tightly coupled helper containers

### Container
A lightweight, self-contained executable package with code, runtime, and dependencies.
- **Image**: The template/snapshot used to create containers
- **Registry**: Where container images are stored (Docker Hub, etc.)
- **Example**: `nginx:latest`, `postgres:latest`

### Image
A template that contains everything needed to run a container (filesystem, code, runtime, libraries).
- **Image Name Format**: `[registry]/[repository]/[image]:[tag]`
- **Example**: `docker.io/library/nginx:latest`
- **Tag**: Version identifier (latest, 1.21, alpine, etc.)

### Deployment
A controller that ensures a specified number of Pods are running and automatically replaces failed ones.
- **Replicas**: Number of Pod copies to maintain
- **Rolling Updates**: Update without downtime
- **Self-healing**: Automatically recreate failed Pods
- **Scaling**: Change replica count to increase/decrease capacity

### Service
A stable network endpoint for accessing Pods. Provides load balancing across multiple Pods.
- **ClusterIP**: Internal-only access (default)
- **NodePort**: Accessible from outside via node IP and port
- **LoadBalancer**: External load balancer (cloud-only)
- **Selector**: Identifies which Pods the service routes to

### Namespace
A logical cluster partition. Allows multiple virtual clusters in one physical cluster.
- **Default namespace**: Where objects live if not specified
- **Use**: Isolate environments (dev, staging, prod)
- **Example**: `kube-system` (system components), `default` (user apps)

### Node
A machine (physical or virtual) in the cluster where containers run.
- **Control Plane Node**: Manages the cluster
- **Worker Node**: Runs application containers
- **In Minikube**: Single node acts as both control plane and worker

### Cluster
A set of nodes managed by a control plane. The fundamental unit of Kubernetes.
- **Control Plane**: Scheduling, monitoring, responding to events
- **Nodes**: Machines where containers run
- **In Minikube**: Single-node cluster for learning

## Kubernetes Objects

### Deployment (apps/v1)
Manages stateless applications with replica sets and rolling updates.
- **Best for**: Web servers, APIs, stateless services
- **Examples**: Nginx, Node.js app

### StatefulSet (apps/v1)
Manages stateful applications with stable identity and storage.
- **Best for**: Databases, message queues
- **Examples**: PostgreSQL, Redis (when persistence matters)

### ReplicaSet
Ensures a specified number of Pod replicas are running. Usually managed by Deployments.
- **Created by**: Deployments automatically
- **Don't create directly**: Use Deployments instead

### DaemonSet (apps/v1)
Runs one Pod per node. Useful for node-level operations.
- **Use cases**: Logging, monitoring, networking plugins
- **Examples**: Fluentd, Prometheus node exporter

### Job (batch/v1)
Runs a task to completion (runs once).
- **Use**: Batch processing, one-time tasks
- **Examples**: Database migrations, report generation

### CronJob (batch/v1)
Schedules jobs to run at specific times.
- **Use**: Recurring tasks, scheduled backups
- **Example**: Cleanup jobs daily at 2 AM

## Configuration & Storage

### ConfigMap
Stores configuration data as key-value pairs (non-sensitive).
- **Use**: Configuration files, environment variables
- **Access**: Mounted as volumes or environment variables
- **Not for secrets**: Use Secret for sensitive data

### Secret
Stores sensitive data (passwords, API keys, tokens) in base64 encoding.
- **Types**: Opaque, Docker registry, TLS, etc.
- **Access**: Mounted as volumes or environment variables
- **Important**: Base64 is encoding, not encryption; use additional security

### PersistentVolume (PV)
A piece of storage in the cluster (managed by admin).
- **Independent**: Exists independently of Pods
- **Example**: 10GB of disk space

### PersistentVolumeClaim (PVC)
A request for storage by a Pod (managed by user).
- **References**: A specific PersistentVolume
- **Lifecycle**: Can survive Pod deletion
- **Use**: Databases, stateful applications

## Networking

### Service Types

| Type | Access | Port Range | Use Case |
|------|--------|-----------|----------|
| ClusterIP | Internal only | N/A | Inter-pod communication |
| NodePort | External via node IP | 30000-32767 | External access in dev |
| LoadBalancer | External via load balancer | Any | Production external access |

### Port Terminology

- **containerPort**: Port the container listens on inside the Pod
- **port**: Port the Service listens on
- **targetPort**: Which container port the Service routes to
- **nodePort**: External port on the node (NodePort type)

### DNS in Kubernetes

Services are accessible by DNS name:
```
service-name.namespace.svc.cluster.local
```

Example:
```
postgres-deployment.default.svc.cluster.local
```

## Labels & Selectors

### Labels
Key-value pairs attached to objects for organization and querying.
- **Format**: `key: value`
- **Example**: `app: nginx`, `version: 1.0`
- **Use**: Grouping, selecting, querying

### Selectors
Query language for finding objects by labels.
- **Equality**: `app=nginx`
- **Set-based**: `app in (nginx, apache)`
- **Used by**: Deployments (select Pods), Services (select endpoints)

## Common YAML Fields

### Metadata
```yaml
metadata:
  name: my-app              # Object name
  namespace: default        # Kubernetes namespace
  labels:                   # Custom key-value pairs for organization
    app: my-app
    version: v1
```

### Spec (Specification)
Describes the desired state of the object.
```yaml
spec:
  replicas: 3               # For Deployments
  selector:                 # Which Pods this applies to
    matchLabels:
      app: my-app
  template:                 # Pod specification
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: my-image:latest
        ports:
        - containerPort: 8080
```

## Status

The current state of a resource (managed by Kubernetes, read-only).
- **Observations**: Actual number of Pods running
- **Conditions**: Current state (Ready, Progressing, etc.)
- **Not manually edited**: Kubernetes maintains this

## Quick Concept Map

```
Cluster (Minikube)
├── Node (Machine)
├── Control Plane (Scheduler, etc.)
└── Namespace (default)
    ├── Deployment (nginx-deployment)
    │   ├── ReplicaSet
    │   └── Pod (nginx-xxx-yyy)
    │       └── Container (nginx:latest)
    ├── Service (nginx-service) → Routes to Pod
    ├── ConfigMap → Configuration
    └── Secret → Sensitive data
```

## Useful Kubectl Aliases

```bash
# Common abbreviations
kubectl get pods          # kubectl get po
kubectl get services      # kubectl get svc
kubectl get deployments   # kubectl get deploy
kubectl get all           # Show all resources
```

## Commands Quick Map

| Task | Command |
|------|---------|
| List resources | `kubectl get <resource>` |
| Show details | `kubectl describe <resource> <name>` |
| View logs | `kubectl logs <pod>` |
| Execute command | `kubectl exec <pod> -- <command>` |
| Create/update | `kubectl apply -f <file.yaml>` |
| Delete | `kubectl delete <resource> <name>` |
| Forward port | `kubectl port-forward <pod/svc> 8080:8080` |
| Scale | `kubectl scale deployment <name> --replicas=3` |
| Rollback | `kubectl rollout undo deployment <name>` |
| View YAML | `kubectl get <resource> <name> -o yaml` |

---

**Tip**: Use this as a reference guide alongside hands-on practice with your running Nginx, PostgreSQL, and Redis deployments!
