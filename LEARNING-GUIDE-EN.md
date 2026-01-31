# Kubernetes Beginner's Complete Learning Guide

A comprehensive, beginner-friendly Kubernetes learning guide with 11 chapters of complete tutorials.

## Table of Contents

- [Chapter 1: Core Concepts](#chapter-1-core-concepts)
- [Chapter 2: Environment Setup](#chapter-2-environment-setup)
- [Chapter 3: Deploy Your First Application - Nginx](#chapter-3-deploy-your-first-application---nginx)
- [Chapter 4: Understanding Services and Networking](#chapter-4-understanding-services-and-networking)
- [Chapter 5: Deploy a Stateful Application - PostgreSQL](#chapter-5-deploy-a-stateful-application---postgresql)
- [Chapter 6: Deploy a Caching Layer - Redis](#chapter-6-deploy-a-caching-layer---redis)
- [Chapter 7: Debugging Containers and Logs](#chapter-7-debugging-containers-and-logs)
- [Chapter 8: Practice - Complete Deployment Workflow](#chapter-8-practice---complete-deployment-workflow)
- [Chapter 9: Advanced Practices](#chapter-9-advanced-practices)
- [Chapter 10: Understanding Resource Consumption](#chapter-10-understanding-resource-consumption)
- [Chapter 11: Next Learning Steps](#chapter-11-next-learning-steps)

---

# Chapter 1: Core Concepts

Kubernetes is built upon several fundamental concepts. This chapter will introduce 5 essential concepts to help you understand how Kubernetes works.

## 1.1 Containers

### What is a Container?

A container is a lightweight, self-contained executable package that includes everything needed for an application to run:
- Application code
- Runtime environment
- System tools and libraries
- Environment variables and configuration

### Characteristics of Containers

- **Isolation**: Each container is independent and doesn't affect others
- **Lightweight**: Much smaller than virtual machines with fast startup times
- **Portability**: Runs the same way anywhere
- **Consistency**: Ensures development and production environments are identical

### Containers vs Virtual Machines

```
Virtual Machines:            Containers:
├─ Host OS                  ├─ Host OS
├─ Hypervisor               ├─ Docker/Container Runtime
├─ Guest OS #1              ├─ Application #1
├─ Application #1           ├─ Application #2
├─ Guest OS #2              └─ Application #3
├─ Application #2
└─ ...
```

Containers share the host OS kernel, making them much more lightweight.

## 1.2 Images and Containers Relationship

### What is an Image?

An image is a **read-only template** used to create containers. Think of it as a "blueprint" or "snapshot."

### Images vs Containers

```
Images:                    Containers:
- Static                   - Dynamic, running
- Read-only               - Has writable layer
- Reusable                - Instance of an image
- Stored on disk          - Running in memory
- Example: nginx:latest   - Example: Running Nginx process
```

### Image Layering Architecture

Images consist of multiple layers, each representing a set of changes. This makes images efficient and reusable.

```
Nginx Image Structure:
Layer 4: Nginx Configuration (writable layer - only with containers)
Layer 3: Nginx Application
Layer 2: Base System Libraries
Layer 1: Base OS (Ubuntu, Alpine, etc.)
```

### Common Image Sources

- **Docker Hub**: The largest public image repository
  - `nginx:latest` — Official Nginx image
  - `postgres:latest` — Official PostgreSQL image
  - `redis:latest` — Official Redis image

## 1.3 Pod (Container Runtime Unit)

### What is a Pod?

A Pod is the **smallest deployable unit in Kubernetes**. It's a wrapper around one or more containers that run together.

### Pod Characteristics

- **Single or Multiple Containers**: Usually one container per Pod, but can contain multiple tightly coupled containers
- **Shared Network Namespace**: All containers in a Pod share the same IP address and network
- **Ephemeral**: Pods are temporary and can be created and destroyed at any time
- **Shared Storage**: Containers in a Pod can share storage volumes

### Pod Network Characteristics

```
Pod Internal Communication:
Container A (localhost:8080) ──┐
                               ├─ Shared IP: 10.0.0.5
Container B (localhost:9000) ──┘

Pod-to-Pod Communication:
Pod A (IP: 10.0.0.5) ←→ Pod B (IP: 10.0.0.6)
```

### Pod Lifecycle

```
Create → Start → Running → Terminate → Delete

If a Pod crashes, Kubernetes does NOT automatically restart it
(This is why we need Deployments to manage Pods)
```

## 1.4 Deployment (Application Management)

### What is a Deployment?

A Deployment is a **controller** that manages Pod creation, updating, and scaling. It ensures a specified number of Pod replicas are always running.

### Why Do We Need Deployments?

Creating Pods directly has problems:
- ❌ Pod crashes aren't automatically restarted
- ❌ Scaling is difficult (no easy way to add/remove replicas)
- ❌ Updating applications requires manual Pod deletion
- ❌ No rolling update capability

Using Deployments provides benefits:
- ✅ Automatically restarts failed Pods
- ✅ Simple scaling and reduction
- ✅ Zero-downtime updates
- ✅ Automatic rollback to previous version

### Deployment Structure

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment          # Deployment name
spec:
  replicas: 1                      # Run 1 Pod replica
  selector:
    matchLabels:
      app: nginx                   # Select Pods with label app=nginx
  template:                        # Pod template
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx                # Container name
        image: nginx:latest        # Image to use
        ports:
        - containerPort: 80        # Container listening port
```

### Deployment Workflow

```
1. Create a Deployment
   └─ Kubernetes creates a ReplicaSet based on template
      └─ ReplicaSet creates specified number of Pods
         └─ Pods start containers

2. When a Pod fails
   └─ ReplicaSet detects failure
      └─ Automatically creates new Pod to replace it

3. When updating application
   └─ Replace Pods one at a time (rolling update)
      └─ Keep service available
```

## 1.5 Service (Service Discovery and Load Balancing)

### What is a Service?

A Service is an **abstraction layer** that provides stable endpoints for accessing Pods. Since Pods are ephemeral (created and destroyed), Services provide a stable way to access applications.

### Service Role

```
External Client
     │
     ↓
Service (Stable IP and Name)
     │
     ├─ Load balance traffic
     │
     ├──→ Pod 1 (may fail, be replaced)
     ├──→ Pod 2 (may fail, be replaced)
     └──→ Pod 3 (may fail, be replaced)
```

### Three Types of Services

#### 1. ClusterIP (Default)
- Only accessible within the cluster
- Pods communicate with each other using Service name
- Example: `postgres-deployment` service

#### 2. NodePort
- Exposes service on a static port on every node
- Accessible from outside the cluster
- Port range: 30000-32767
- Example: Nginx exposed on NodePort 32173

#### 3. LoadBalancer
- Creates external load balancer in cloud environments
- Not applicable in local Minikube setup

### Service Selectors

Service uses **label selectors** to find Pods to route traffic to.

```yaml
Service Definition:
spec:
  selector:
    app: nginx              # Select all Pods with label app=nginx

Pod Definition:
metadata:
  labels:
    app: nginx              # Pod has matching label
```

### Service Discovery Methods

Kubernetes provides multiple ways to access Services:

```bash
# 1. DNS Name (Recommended)
postgres-deployment          # Short name
postgres-deployment.default  # Full name

# 2. IP Address
10.0.0.100                   # Service's fixed IP

# 3. Port Forward (Local Development)
kubectl port-forward svc/postgres-deployment 5432:5432
```

---

# Chapter 2: Environment Setup

Before starting hands-on practice, we need to install and configure Minikube on your M2 Mac. This chapter guides you through the complete setup process.

## 2.1 System Requirements Check

### Your System Configuration

- **Machine**: M2 Mac
- **Memory**: 16GB RAM (sufficient for this tutorial)
- **Storage**: At least 10GB available space
- **Container Runtime**: OrbStack (already installed)

## 2.2 Install Minikube

### Step 1: Install Minikube via Homebrew

```bash
# Install Minikube
brew install minikube

# Verify installation
minikube version
```

### Step 2: Install kubectl

```bash
# Install kubectl
brew install kubectl

# Verify installation
kubectl version --client
```

### Step 3: Configure Minikube Driver

For M2 Mac, OrbStack or Docker is recommended as the driver:

```bash
# Check available drivers
minikube config view
```

## 2.3 Start Minikube Cluster

### Initial Start (Recommended Configuration)

```bash
# Start Minikube for M2 Mac with 8 CPUs and 7.8GB memory
minikube start --cpus=8 --memory=7800 --driver=docker

# Wait for cluster to start (usually takes 1-2 minutes)
```

### Verify Cluster Status

```bash
# Check Minikube status
minikube status

# Expected output:
# minikube
# type: Control Plane
# host: Running
# kubelet: Running
# apiserver: Running

# View cluster information
kubectl cluster-info

# View nodes
kubectl get nodes

# Expected output:
# NAME       STATUS   ROLES           AGE   VERSION
# minikube   Ready    control-plane   Xm    v1.XX.X
```

## 2.4 Basic Configuration

### Set Context (Context)

```bash
# Check current context
kubectl config current-context

# View all contexts
kubectl config get-contexts
```

### Set Namespace

```bash
# View namespaces
kubectl get namespaces

# Set default namespace to default
kubectl config set-context --current --namespace=default

# Verify
kubectl config view
```

## 2.5 Verify Environment Setup

### Complete Verification Checklist

```bash
# 1. Minikube is running
minikube status

# 2. kubectl is connected
kubectl cluster-info

# 3. Can list nodes
kubectl get nodes

# 4. Can list Pods
kubectl get pods --all-namespaces

# 5. Can access Minikube dashboard (optional)
minikube dashboard
```

### Troubleshooting

**Issue: Minikube startup fails**

Solution:
```bash
# Reset Minikube
minikube delete

# Restart
minikube start --cpus=8 --memory=7800 --driver=docker
```

**Issue: kubectl cannot connect**

Solution:
```bash
# Reset kubectl configuration
kubectl config delete-context minikube
kubectl config delete-cluster minikube

# Restart Minikube
minikube start
```

---

# Chapter 3: Deploy Your First Application - Nginx

Now that the environment is ready, we'll deploy our first application: Nginx web server. This will help you understand how Deployments and Services work in practice.

## 3.1 Understanding Nginx Deployment

### View nginx-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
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
        image: nginx:latest
        ports:
        - containerPort: 80
```

### Configuration Explanation

| Field | Explanation |
|-------|-------------|
| `apiVersion: apps/v1` | Using Kubernetes Apps API version 1 |
| `kind: Deployment` | Resource type is Deployment |
| `name: nginx-deployment` | Name of the Deployment |
| `replicas: 1` | Always maintain 1 Pod replica running |
| `matchLabels: app: nginx` | Manage Pods with label `app=nginx` |
| `image: nginx:latest` | Use latest version of official Nginx image |
| `containerPort: 80` | Container listens on HTTP standard port 80 |

## 3.2 Deploy Nginx

### Step 1: Apply Deployment

```bash
# Apply Nginx Deployment
kubectl apply -f deployments/nginx-deployment.yaml

# Expected output:
# deployment.apps/nginx-deployment created
```

### Step 2: Verify Deployment

```bash
# View Deployment
kubectl get deployment nginx-deployment

# Expected output:
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   1/1     1            1           10s

# View Pod
kubectl get pods

# Expected output:
# NAME                              READY   STATUS    RESTARTS   AGE
# nginx-deployment-[hash]-[random]   1/1     Running   0          10s

# Get detailed Pod information
kubectl describe deployment nginx-deployment
```

### Step 3: View Nginx Container

```bash
# Enter Nginx container shell
kubectl exec -it deployment/nginx-deployment -- /bin/sh

# Execute commands inside container
ls /                           # View filesystem
cd /usr/share/nginx/html      # Nginx default web directory
ls -la                          # List files

# View default page
cat index.html

# Exit container
exit
```

## 3.3 Expose Service

### Create NodePort Service

```bash
# Expose Deployment as NodePort Service
kubectl expose deployment nginx-deployment \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  --name=nginx-service

# Expected output:
# service/nginx-service exposed
```

### Verify Service

```bash
# View Service
kubectl get svc

# Expected output:
# NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# nginx-service   NodePort   10.X.X.X        <none>        80:32173/TCP   5s

# Get detailed Service information
kubectl describe svc nginx-service
```

### Get Nginx Access URL

```bash
# Get Service URL via Minikube
minikube service nginx-service

# Or manually construct the URL
echo "http://$(minikube ip):32173"
```

## 3.4 Access Nginx

### Method 1: Via Browser

```bash
# Open browser in terminal
minikube service nginx-service

# Or manually visit in browser:
# http://<minikube-ip>:32173
```

### Method 2: Using curl Command

```bash
# Get Minikube IP
MINIKUBE_IP=$(minikube ip)
echo $MINIKUBE_IP

# Test connection
curl http://$MINIKUBE_IP:32173

# Expected output: HTML page content
```

### Method 3: Test Inside Container

```bash
# Test Nginx from within Nginx container
kubectl exec deployment/nginx-deployment -- curl localhost:80

# Expected output: Nginx welcome page HTML
```

## 3.5 Practice Exercises

### Exercise 1: Scale Nginx Replicas

```bash
# Scale to 3 replicas
kubectl scale deployment nginx-deployment --replicas=3

# Verify
kubectl get pods

# Expected: 3 nginx containers running
```

### Exercise 2: Delete Pod and Observe Auto-Recovery

```bash
# List all Pods
kubectl get pods

# Delete one Pod
kubectl delete pod <pod-name>

# Check Pods immediately
kubectl get pods

# Expected: Deployment automatically creates new Pod to replace deleted one
```

### Exercise 3: View Deployment Events

```bash
# View complete Deployment history
kubectl describe deployment nginx-deployment

# View recent events
kubectl get events --sort-by='.lastTimestamp'
```

---

# Chapter 4: Understanding Services and Networking

Services are one of the most important concepts in Kubernetes. This chapter explores how Services work and different types of Services.

## 4.1 Service Purpose

### Why Do We Need Services?

Consider this scenario:
- Deployment created 3 Nginx Pods
- Each Pod has its own IP address (e.g.: 10.0.0.5, 10.0.0.6, 10.0.0.7)
- If a Pod fails, Deployment creates a new Pod (new IP)
- How do other applications know where to connect to Nginx?

**Answer**: Use a Service!

Service provides:
- ✅ Stable IP address (even if Pods change)
- ✅ Stable DNS name (e.g.: nginx-service)
- ✅ Automatic load balancing to backend Pods
- ✅ Service discovery

## 4.2 Service Internal Workings

### Traffic Routing Flow

```
Client Request
    │
    ↓
Service (IP: 10.0.0.100, Port: 80)
    │
    ├─ iptables Rules
    │
    ↓
Select Backend Pod (round-robin, random, etc)
    │
    ├─ Pod 1 (10.0.0.5:80)
    ├─ Pod 2 (10.0.0.6:80)
    └─ Pod 3 (10.0.0.7:80)
```

### Endpoints (Endpoints)

Service knows which Pods are available through Endpoints object:

```bash
# View Service Endpoints
kubectl get endpoints nginx-service

# Expected output:
# NAME            ENDPOINTS                              AGE
# nginx-service   10.0.1.2,10.0.1.3,10.0.1.4            10m
```

## 4.3 Port-Related Concepts

Understanding the difference between port, targetPort, and containerPort is crucial.

### Port Mapping Hierarchy

```
External Client
    │
    ├─ Access Service IP:port (80)
    │
Service
    │
    ├─ targetPort: Container exposed port (80)
    │
Pod
    │
    └─ containerPort: Container listening port (80)
```

### Practical Example

```yaml
# Service Definition
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  ports:
  - port: 8080           # External access port
    targetPort: 80       # Container exposed port
    protocol: TCP
  selector:
    app: my-app

# Deployment Definition
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 80  # Container listening port
```

Access flow:
```
Client → Service:8080 → Container:80 (localhost:80)
```

## 4.4 Service Types Explained

### ClusterIP (Default, Internal Service)

```bash
# View current ClusterIP Service
kubectl get svc

# Create ClusterIP Service if not exists
kubectl expose deployment postgres-deployment --type=ClusterIP --port=5432
```

Characteristics:
- Only accessible within cluster
- Other Pods can access via name: `postgres-deployment:5432`
- Not accessible from outside

Test internal connection:
```bash
# Test from one Pod to another
kubectl exec deployment/nginx-deployment -- nc -zv postgres-deployment 5432

# Expected output:
# postgres-deployment 5432 (postgresql) open
```

### NodePort (External Service)

We already created a NodePort Service for Nginx:

```bash
# View NodePort Service
kubectl get svc nginx-service

# Expected output:
# NAME            TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
# nginx-service   NodePort   10.X.X.X       <none>        80:32173/TCP   5m
```

Characteristics:
- Exposes service on a static port on every cluster node (30000-32767)
- Accessible from outside
- Format: `<NodeIP>:<NodePort>`

Access methods:
```bash
# Method 1: Via Minikube helper
minikube service nginx-service

# Method 2: Manual access
curl http://$(minikube ip):32173
```

### LoadBalancer (Cloud Environments)

```bash
# Syntax (can be created in Minikube too, but won't allocate real external LB)
kubectl expose deployment <name> --type=LoadBalancer --port=80
```

Characteristics:
- Automatically configures external load balancer in cloud
- Can simulate in Minikube but won't allocate real balancer
- Used in production

## 4.5 DNS and Service Discovery

### Kubernetes Built-in DNS

Every Service can be accessed via DNS name:

```
Short name: service-name
Full name: service-name.namespace.svc.cluster.local
```

### Practice: Test DNS

```bash
# Test DNS resolution from Nginx container
kubectl exec deployment/nginx-deployment -- nslookup postgres-deployment

# Expected output:
# Server:		10.X.X.X
# Address:	10.X.X.X#53
#
# Name:	postgres-deployment.default.svc.cluster.local
# Address: 10.X.X.X
```

### Container-to-Container Communication

```bash
# Test connection from Nginx container to PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'nc -zv postgres-deployment 5432'

# Or using full name
kubectl exec deployment/nginx-deployment -- sh -c \
  'nc -zv postgres-deployment.default.svc.cluster.local 5432'
```

---

# Chapter 5: Deploy a Stateful Application - PostgreSQL

Unlike stateless applications (like Nginx), PostgreSQL is a stateful application. Stateful applications require data persistence and stable identity. This chapter shows how to deploy and manage PostgreSQL.

## 5.1 Understanding Stateful Applications

### Stateless vs Stateful

| Characteristic | Stateless (Nginx) | Stateful (PostgreSQL) |
|---|---|---|
| Data Persistence | Not required | Required (data must be saved) |
| Pod Identity | Interchangeable | Important (Pod 1 ≠ Pod 2) |
| Replicas | Multiple identical replicas | Usually 1 primary node |
| Updates | Can stop multiple simultaneously | Must update one at a time |
| Storage | Stateless doesn't need | Requires PersistentVolume |

### PostgreSQL Requirements

- **Data Persistence**: Data must survive Pod restart
- **Network Identity**: Needs stable hostname
- **Ordered Startup**: Pods must start in order
- **Failure Recovery**: Automatically rebuild failed Pod

## 5.2 View PostgreSQL Configuration

### PostgreSQL in multi-app-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:latest
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          value: "password123"
```

### Configuration Explanation

| Field | Explanation |
|---|---|
| `replicas: 1` | Run only 1 PostgreSQL instance |
| `image: postgres:latest` | Use official PostgreSQL image |
| `containerPort: 5432` | PostgreSQL standard port |
| `env` | Environment variables |
| `POSTGRES_PASSWORD` | PostgreSQL root password |

**Note**: This configuration lacks persistent storage (PersistentVolume), which is required in real applications.

## 5.3 Deploy PostgreSQL

### Step 1: Apply PostgreSQL Deployment

```bash
# Apply multi-app Deployment (includes PostgreSQL and Redis)
kubectl apply -f deployments/multi-app-deployment.yaml

# Expected output:
# deployment.apps/postgres-deployment created
# deployment.apps/redis-deployment created
```

### Step 2: Verify Deployment

```bash
# View all Deployments
kubectl get deployments

# View PostgreSQL Pod
kubectl get pods | grep postgres

# Expected output:
# postgres-deployment-[hash]-[random]   1/1     Running   0          10s

# Detailed information
kubectl describe deployment postgres-deployment
```

### Step 3: Create PostgreSQL Service

```bash
# Create ClusterIP Service for PostgreSQL
kubectl expose deployment postgres-deployment \
  --type=ClusterIP \
  --port=5432 \
  --target-port=5432 \
  --name=postgres-service

# Verify
kubectl get svc | grep postgres
```

## 5.4 Access and Test PostgreSQL

### Method 1: Port Forward

```bash
# Establish local connection to PostgreSQL
kubectl port-forward svc/postgres-deployment 5432:5432

# In another terminal, use psql to connect
# Install psql if needed: brew install libpq
psql -h localhost -U postgres -c "SELECT version();"

# Enter password: password123
```

### Method 2: Execute Commands Inside Container

```bash
# Enter PostgreSQL container
kubectl exec -it deployment/postgres-deployment -- /bin/bash

# Connect to PostgreSQL inside container
psql -U postgres

# PostgreSQL command line:
\l                           # List all databases
\du                          # List all users
SELECT version();            # Check version
\q                           # Exit psql

# Exit container
exit
```

### Method 3: Connect from Another Pod

```bash
# Test connection from Nginx container
kubectl exec deployment/nginx-deployment -- nc -zv postgres-deployment 5432

# Expected output:
# postgres-deployment 5432 (postgresql) open
```

## 5.5 Understanding Environment Variables

### PostgreSQL Environment Variables

PostgreSQL Docker image supports these environment variables:

| Variable | Default | Explanation |
|---|---|---|
| `POSTGRES_PASSWORD` | Required | PostgreSQL admin password |
| `POSTGRES_USER` | postgres | PostgreSQL username |
| `POSTGRES_DB` | postgres | Initial database name to create |

### Storage Security Warning

⚠️ **Important**: Storing passwords in plain text in YAML is insecure. In production, use Kubernetes Secrets:

```yaml
# Not Recommended (plain text password)
env:
- name: POSTGRES_PASSWORD
  value: "password123"

# Recommended (using Secret)
env:
- name: POSTGRES_PASSWORD
  valueFrom:
    secretKeyRef:
      name: postgres-secret
      key: password
```

This will be covered in detail in Chapter 9 "Advanced Practices."

## 5.6 Practice Exercises

### Exercise 1: View PostgreSQL Logs

```bash
# View PostgreSQL startup logs
kubectl logs deployment/postgres-deployment

# Follow logs in real-time
kubectl logs -f deployment/postgres-deployment
```

### Exercise 2: Create Tables and Data in Database

```bash
# Enter PostgreSQL container and create table
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "CREATE TABLE users (id SERIAL PRIMARY KEY, name VARCHAR(100));"

# Insert data
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "INSERT INTO users (name) VALUES ('Alice'), ('Bob'), ('Charlie');"

# Query data
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM users;"
```

### Exercise 3: Test Failure Recovery

```bash
# View PostgreSQL Pod
kubectl get pods | grep postgres

# Delete PostgreSQL Pod
kubectl delete pod <postgres-pod-name>

# Check immediately
kubectl get pods | grep postgres

# Deployment automatically creates new Pod
# Check new Pod status
kubectl describe pod <new-postgres-pod-name>
```

---

# Chapter 6: Deploy a Caching Layer - Redis

Redis is an efficient key-value storage system commonly used as a caching layer and message queue. This chapter shows how to deploy and use Redis.

## 6.1 Redis's Role

### Why Use Redis?

```
Without Caching:
Application
  │
  ├─ Query database every request
  │
  └─ Database responds slowly

With Redis Caching:
Application
  │
  ├─ Check Redis first
  ├─ If data exists, return quickly
  ├─ If not, query database
  └─ Store result in Redis

Database
```

### Redis Characteristics

- **Fast**: All data stored in memory
- **Simple**: Key-value storage, easy to use
- **Versatile**: Supports multiple data structures (strings, lists, sets, etc.)
- **Persistent**: Optional disk persistence

## 6.2 View Redis Configuration

### Redis in multi-app-deployment.yaml

```yaml
# This is in the same file, below PostgreSQL
# (separated by --- delimiter)

apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:latest
        ports:
        - containerPort: 6379
```

### Redis Configuration Explanation

| Field | Explanation |
|---|---|
| `replicas: 1` | Run 1 Redis instance |
| `image: redis:latest` | Use official Redis image |
| `containerPort: 6379` | Redis standard port |

## 6.3 Deploy Redis

### Check Redis Deployment

```bash
# Verify Redis is deployed
kubectl get pods | grep redis

# Expected output:
# redis-deployment-[hash]-[random]   1/1     Running   0          10m

# Detailed information
kubectl describe deployment redis-deployment
```

### Create Service for Redis

```bash
# If Service doesn't exist, create one
kubectl expose deployment redis-deployment \
  --type=ClusterIP \
  --port=6379 \
  --target-port=6379 \
  --name=redis-service

# Verify
kubectl get svc | grep redis
```

## 6.4 Test and Use Redis

### Method 1: Port Forward

```bash
# Establish local connection to Redis
kubectl port-forward svc/redis-deployment 6379:6379

# In another terminal, use redis-cli to connect
# Install redis-cli if needed: brew install redis
redis-cli

# Redis command line:
ping                         # Test connection
set mykey "Hello"            # Set key-value
get mykey                    # Get value
keys *                       # List all keys
del mykey                    # Delete key
exit                         # Exit
```

### Method 2: Execute Commands Inside Container

```bash
# Enter Redis container
kubectl exec -it deployment/redis-deployment -- /bin/sh

# Connect to Redis inside container
redis-cli

# Redis command line (same as above)
ping
set counter 1
incr counter
get counter
exit

# Exit container
exit
```

### Method 3: Connect from Another Pod

```bash
# Test connection from Nginx container
kubectl exec deployment/nginx-deployment -- sh -c \
  "echo 'ping' | nc -w 1 redis-deployment 6379"

# Expected output:
# +PONG
```

## 6.5 Common Redis Commands

### Basic Operations

```bash
# String operations
SET key value              # Set key-value
GET key                    # Get value
APPEND key " more"         # Append string
STRLEN key                 # Get string length
DEL key                    # Delete key

# Counter operations
INCR counter               # Increment by 1
DECR counter               # Decrement by 1
INCRBY counter 5           # Increment by 5
DECRBY counter 3           # Decrement by 3
```

### Expiration

```bash
EXPIRE key 60              # Expire after 60 seconds
TTL key                    # View remaining time (seconds)
PERSIST key                # Remove expiration
SETEX key 60 value         # Set value and expiration
```

### List Operations

```bash
LPUSH list a b c           # Push from left
RPUSH list x y z           # Push from right
LPOP list                  # Pop from left
RPOP list                  # Pop from right
LLEN list                  # List length
LRANGE list 0 -1           # Get all elements
```

### Key Management

```bash
KEYS *                     # List all keys
KEYS user:*                # List keys matching pattern
EXISTS key                 # Check if key exists
TYPE key                   # View key type
DBSIZE                     # Database size
FLUSHALL                   # Clear all data (use with caution!)
```

## 6.6 Practice Exercises

### Exercise 1: Use Redis as Application Cache

```bash
# Enter Redis container
kubectl exec -it deployment/redis-deployment -- redis-cli

# Simulate caching user data
SET user:1:name "Alice"
SET user:1:email "alice@example.com"
SET user:2:name "Bob"
SET user:2:email "bob@example.com"

# Retrieve data
GET user:1:name
KEYS user:*

# Set expiration (simulate cache expiration)
EXPIRE user:1:name 60
TTL user:1:name

exit
```

### Exercise 2: View Redis Logs

```bash
# View Redis startup logs
kubectl logs deployment/redis-deployment

# Follow real-time logs
kubectl logs -f deployment/redis-deployment
```

### Exercise 3: Test Inter-Container Communication

```bash
# Call Redis from Nginx container
kubectl exec -it deployment/nginx-deployment -- sh

# Install redis-cli inside container
apt-get update && apt-get install -y redis-tools

# Connect to Redis
redis-cli -h redis-deployment ping

# Should return PONG
exit
```

---

# Chapter 7: Debugging Containers and Logs

When things go wrong, you need to know how to investigate. This chapter covers how to use logs and debugging tools to troubleshoot problems.

## 7.1 Viewing Logs

### View Pod Logs

```bash
# View specific Pod logs
kubectl logs <pod-name>

# Example: View Nginx logs
kubectl logs deployment/nginx-deployment

# Follow logs (real-time)
kubectl logs -f deployment/nginx-deployment

# View last 100 lines
kubectl logs --tail=100 deployment/nginx-deployment

# View logs from last 10 minutes
kubectl logs --since=10m deployment/nginx-deployment
```

### Logs for Multi-Container Pods

```bash
# View specific container logs
kubectl logs <pod-name> -c <container-name>

# View all container logs
kubectl logs <pod-name> --all-containers=true
```

### Practice: Analyze Logs

```bash
# View PostgreSQL startup logs
kubectl logs deployment/postgres-deployment

# Check for errors
kubectl logs deployment/postgres-deployment | grep -i error

# View Redis logs
kubectl logs deployment/redis-deployment
```

## 7.2 Enter Containers (exec)

### Basic exec Command

```bash
# Enter container shell
kubectl exec -it <pod-name> -- /bin/sh

# Or use bash if available
kubectl exec -it <pod-name> -- /bin/bash

# Example: Enter Nginx container
kubectl exec -it deployment/nginx-deployment -- /bin/sh
```

### Execute Specific Commands

```bash
# View processes
kubectl exec <pod-name> -- ps aux

# View files
kubectl exec <pod-name> -- ls -la /

# View environment variables
kubectl exec <pod-name> -- env

# Test network connection
kubectl exec <pod-name> -- curl http://localhost:80

# Test connectivity with ping
kubectl exec <pod-name> -- ping -c 1 google.com
```

## 7.3 Check Resource Details

### Using describe Command

```bash
# View detailed Pod information (including events)
kubectl describe pod <pod-name>

# View Deployment details
kubectl describe deployment nginx-deployment

# View Service details
kubectl describe svc nginx-service
```

### Understanding describe Output

```
Name:           nginx-deployment-xxx-yyy
Namespace:      default
Priority:       0
Node:           minikube
Start Time:     Fri, 31 Jan 2025 12:34:56 +0000
Labels:         app=nginx
Annotations:    <none>
Status:         Running
IP:             10.244.0.5
IPs:
  IP:           10.244.0.5
Containers:
  nginx:
    Container ID:   docker://abcd1234...
    Image:          nginx:latest
    Image ID:       docker-pullable://nginx@sha256:...
    Port:           80/TCP
    State:          Running
      Started:      Fri, 31 Jan 2025 12:35:00 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from default-token-xxxxx (ro)
Events:
  Type    Reason     Age    From     Message
  ----    ------     ----   ----     -------
  Normal  Scheduled  10m    default-scheduler  Successfully assigned default/nginx-deployment-xxx-yyy to minikube
  Normal  Pulling    10m    kubelet             Pulling image "nginx:latest"
  Normal  Pulled     10m    kubelet             Successfully pulled image "nginx:latest"
  Normal  Created    10m    kubelet             Created container nginx
  Normal  Started    10m    kubelet             Started container nginx
```

## 7.4 Get Resource Information

### View Configuration in YAML Format

```bash
# View Pod YAML
kubectl get pod <pod-name> -o yaml

# View Deployment YAML
kubectl get deployment nginx-deployment -o yaml

# View Service YAML
kubectl get svc nginx-service -o yaml
```

### View Configuration in JSON Format

```bash
# View Pod JSON
kubectl get pod <pod-name> -o json

# Format with jq
kubectl get pod <pod-name> -o json | jq .spec.containers
```

## 7.5 Monitoring and Troubleshooting

### View Events

```bash
# View recent events
kubectl get events --sort-by='.lastTimestamp'

# View specific object events
kubectl describe pod <pod-name>    # Events at bottom of output

# Monitor events (real-time)
kubectl get events -w
```

### Troubleshooting Common Issues

#### Issue: Pod Not Running

```bash
# 1. Check Pod status
kubectl get pods

# 2. Detailed information
kubectl describe pod <pod-name>

# 3. View logs
kubectl logs <pod-name>

# 4. Check events
kubectl get events --sort-by='.lastTimestamp'
```

#### Issue: Cannot Connect to Service

```bash
# 1. Check Service exists
kubectl get svc

# 2. View Service Endpoints
kubectl get endpoints <service-name>

# 3. Check Pods are running
kubectl get pods -l <label-selector>

# 4. Test from another Pod
kubectl exec <test-pod> -- curl <service-name>:80

# 5. Check firewall/network policies
kubectl get networkpolicies
```

#### Issue: Container Continuously Restarting (CrashLoopBackOff)

```bash
# 1. View recent logs
kubectl logs <pod-name> --tail=100

# 2. View previous run logs
kubectl logs <pod-name> --previous

# 3. Check container exit code
kubectl describe pod <pod-name> | grep -A 10 "Last State"

# 4. Check image exists
kubectl describe pod <pod-name> | grep Image
```

## 7.6 Practice Exercises

### Exercise 1: Explore Containers with exec

```bash
# Enter Nginx container
kubectl exec -it deployment/nginx-deployment -- /bin/sh

# Explore inside container
cd /etc/nginx           # Nginx config directory
cat nginx.conf          # View config file

cd /usr/share/nginx/html  # Nginx default file directory
ls -la                  # List files

# Check processes
ps aux

# Check listening ports
netstat -an | grep LISTEN

exit
```

### Exercise 2: Simulate Errors and Debug

```bash
# Kill PostgreSQL service inside container (simulate failure)
kubectl exec deployment/postgres-deployment -- pkill -f postgres

# Check Pod status immediately
kubectl get pods

# Pod enters CrashLoopBackOff status
# View logs
kubectl logs deployment/postgres-deployment --tail=50

# Deployment automatically restarts Pod
# Watch recovery
kubectl get pods -w
```

### Exercise 3: Network Diagnostics

```bash
# Check if Nginx can connect to PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Testing PostgreSQL" && nc -zv postgres-deployment 5432'

# Check if Nginx can connect to Redis
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Testing Redis" && nc -zv redis-deployment 6379'

# Test DNS resolution
kubectl exec deployment/nginx-deployment -- nslookup postgres-deployment

# Test cross-Pod HTTP connection
kubectl exec deployment/nginx-deployment -- curl -s http://localhost:80 | head -20
```

---

# Chapter 8: Practice - Complete Deployment Workflow

This chapter integrates all previously learned content and demonstrates a complete deployment workflow. We'll deploy all three applications from scratch and verify their operation.

## 8.1 Pre-flight Checks

### Ensure Environment is Ready

```bash
# 1. Verify Minikube is running
minikube status

# Expected output:
# minikube
# type: Control Plane
# host: Running
# kubelet: Running
# apiserver: Running

# 2. Verify kubectl is connected
kubectl cluster-info

# 3. View cluster resources
kubectl get nodes
kubectl get namespaces
```

## 8.2 Deploy All Applications

### Step 1: Apply Deployments

```bash
# Navigate to project directory
cd ~/k8s-beginner-guide

# Deploy Nginx
kubectl apply -f deployments/nginx-deployment.yaml

# Deploy PostgreSQL and Redis (same file)
kubectl apply -f deployments/multi-app-deployment.yaml

# Verify
kubectl get deployments
kubectl get pods
```

### Step 2: Create All Services

```bash
# Nginx - NodePort (external access)
kubectl expose deployment nginx-deployment \
  --type=NodePort \
  --port=80 \
  --name=nginx-service

# PostgreSQL - ClusterIP (internal access)
kubectl expose deployment postgres-deployment \
  --type=ClusterIP \
  --port=5432 \
  --name=postgres-service

# Redis - ClusterIP (internal access)
kubectl expose deployment redis-deployment \
  --type=ClusterIP \
  --port=6379 \
  --name=redis-service

# Verify all Services
kubectl get svc
```

## 8.3 Verify Complete Deployment

### View All Resources

```bash
# View all resources in one command
kubectl get all

# Expected output should include:
# - 3 Deployments (nginx, postgres, redis)
# - 3 Pods (corresponding to each Deployment)
# - 3 Services (nginx-service, postgres-service, redis-service)
# - 3 ReplicaSets (automatically created by Deployments)
```

### Detailed Verification

```bash
# 1. Verify all Pods are running
kubectl get pods
# Expected: All STATUS are Running

# 2. Verify Services have Endpoints
kubectl get endpoints

# 3. View NodePort mappings
kubectl get svc nginx-service -o wide
# Check PORT(S) field for port mappings

# 4. Verify each application status
kubectl describe deployment nginx-deployment
kubectl describe deployment postgres-deployment
kubectl describe deployment redis-deployment
```

## 8.4 Test Application Interactions

### Test 1: Access Nginx

```bash
# Method 1: Open browser via Minikube
minikube service nginx-service

# Method 2: Manual access
MINIKUBE_IP=$(minikube ip)
curl http://$MINIKUBE_IP:32173

# Expected: Nginx welcome page HTML
```

### Test 2: Inter-Container Network Communication

```bash
# Test connection from Nginx to PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Connecting to PostgreSQL..." && \
   nc -zv postgres-service 5432 && \
   echo "Success!"'

# Test connection from Nginx to Redis
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Connecting to Redis..." && \
   nc -zv redis-service 6379 && \
   echo "Success!"'

# Test connection from PostgreSQL to Redis
kubectl exec deployment/postgres-deployment -- sh -c \
  'echo "Connecting to Redis..." && \
   nc -zv redis-service 6379 && \
   echo "Success!"'
```

### Test 3: DNS Resolution

```bash
# Verify Service DNS names resolve
kubectl exec deployment/nginx-deployment -- nslookup postgres-service

kubectl exec deployment/nginx-deployment -- nslookup redis-service

# Expected: Should see Service IP addresses
```

### Test 4: Data Persistence (PostgreSQL)

```bash
# Create data in PostgreSQL
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "CREATE TABLE IF NOT EXISTS test_data (id SERIAL PRIMARY KEY, message TEXT);"

kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "INSERT INTO test_data (message) VALUES ('Data created on $(date)');"

# Query data
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM test_data;"

# Delete Pod and observe data retention
kubectl delete pod -l app=postgres

# Wait for new Pod to start
sleep 10

# Query data (in actual environment, without PersistentVolume, data is lost)
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM test_data;"
```

### Test 5: Redis Caching

```bash
# Store data in Redis
kubectl exec deployment/redis-deployment -- redis-cli SET app_version "1.0.0"

# Retrieve data from another Pod
kubectl exec deployment/nginx-deployment -- sh -c \
  'redis-cli -h redis-service GET app_version'

# Expected: Should see "1.0.0"
```

## 8.5 Monitor Application Status

### Real-time Monitoring

```bash
# Monitor Pod status in real-time
kubectl get pods -w

# Monitor Services
kubectl get svc -w

# Monitor events
kubectl get events -w
```

### Health Checks

```bash
# View detailed status of each Pod
kubectl describe pod -l app=nginx
kubectl describe pod -l app=postgres
kubectl describe pod -l app=redis

# View Deployment replica status
kubectl get deployment -o wide

# Check for failed Pods
kubectl get pods --field-selector=status.phase!=Running
```

## 8.6 Complete Workflow Summary

### Deployment Script

```bash
# Simple deployment script (can save as deploy.sh)
#!/bin/bash

echo "Step 1: Deploying Nginx..."
kubectl apply -f deployments/nginx-deployment.yaml

echo "Step 2: Deploying PostgreSQL and Redis..."
kubectl apply -f deployments/multi-app-deployment.yaml

echo "Step 3: Creating Services..."
kubectl expose deployment nginx-deployment --type=NodePort --port=80 --name=nginx-service
kubectl expose deployment postgres-deployment --type=ClusterIP --port=5432 --name=postgres-service
kubectl expose deployment redis-deployment --type=ClusterIP --port=6379 --name=redis-service

echo "Step 4: Waiting for Pods to start..."
sleep 10

echo "Step 5: Verifying deployment..."
kubectl get all

echo "Step 6: Testing connectivity..."
kubectl exec deployment/nginx-deployment -- nc -zv postgres-service 5432
kubectl exec deployment/nginx-deployment -- nc -zv redis-service 6379

echo "Deployment complete!"
echo "Access Nginx at: http://$(minikube ip):32173"
```

---

# Chapter 9: Advanced Practices

Now that you've mastered the basics, let's explore more advanced Kubernetes features.

## 9.1 Protect Sensitive Data with Secrets

### Problem: Plain Text Passwords

Current configuration uses plain text passwords in YAML:

```yaml
env:
- name: POSTGRES_PASSWORD
  value: "password123"  # Not secure!
```

### Solution: Kubernetes Secrets

#### Create a Secret

```bash
# Method 1: Create from command line
kubectl create secret generic postgres-secret \
  --from-literal=password=secure-password-123

# Verify
kubectl get secrets
kubectl describe secret postgres-secret

# Method 2: Create from YAML (not recommended for Git commits)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
type: Opaque
stringData:
  password: secure-password-123
EOF
```

#### Use Secret in Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
spec:
  template:
    spec:
      containers:
      - name: postgres
        image: postgres:latest
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
```

## 9.2 Manage Configuration with ConfigMaps

### What is ConfigMap?

ConfigMap stores non-sensitive configuration data.

#### Create ConfigMap

```bash
# Create from command line
kubectl create configmap app-config \
  --from-literal=app_name=MyApp \
  --from-literal=log_level=INFO \
  --from-literal=app_version=1.0.0

# Verify
kubectl get configmap
kubectl describe configmap app-config
```

#### Create from File

```bash
# Create configuration file
cat > app-settings.txt <<EOF
DATABASE_HOST=postgres-service
DATABASE_PORT=5432
REDIS_HOST=redis-service
REDIS_PORT=6379
EOF

# Create ConfigMap
kubectl create configmap app-settings --from-file=app-settings.txt

# Use in container
kubectl exec deployment/nginx-deployment -- cat /etc/config/app-settings.txt
```

## 9.3 Resource Limits and Requests

### Why Limit Resources?

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"      # Guaranteed available
            cpu: "250m"         # 0.25 cores
          limits:
            memory: "128Mi"     # Maximum to use
            cpu: "500m"         # 0.5 cores
```

### Apply Resource Limits

```bash
# Check current resource usage
kubectl top nodes

kubectl top pods

# Requires Metrics Server (Minikube should have it)
```

## 9.4 Pod Lifecycle Hooks

### Startup and Shutdown Hooks

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-hooks
spec:
  template:
    spec:
      containers:
      - name: app
        image: my-app:latest
        lifecycle:
          postStart:
            exec:
              command: ["/bin/sh", "-c", "echo 'Container started'"]
          preStop:
            exec:
              command: ["/bin/sh", "-c", "echo 'Container stopping'"]
```

## 9.5 Advanced Labels and Selectors

### Complex Selectors

```bash
# Select based on multiple labels
kubectl get pods -l app=nginx,tier=frontend

# Select based on label existence
kubectl get pods -l app

# Select pods without label
kubectl get pods -l '!app'

# Select based on label value set
kubectl get pods -l 'env in (dev, test)'

# Select excluding label values
kubectl get pods -l 'env notin (prod)'
```

### Add Labels

```bash
# Add label to running Pod
kubectl label pod <pod-name> tier=frontend

# Change existing label
kubectl label pod <pod-name> env=prod --overwrite

# View labels
kubectl get pods --show-labels
```

## 9.6 Practice: Complete Secure Deployment

```bash
# Create Secret
kubectl create secret generic db-credentials \
  --from-literal=password=SuperSecret123

# Create ConfigMap
kubectl create configmap db-config \
  --from-literal=host=postgres-service \
  --from-literal=port=5432

# Apply Deployment with resource limits
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
        tier: backend
    spec:
      containers:
      - name: app
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: host
        - name: DB_PORT
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: port
EOF

# Verify
kubectl get all -l app=secure-app
kubectl exec -it deployment/secure-app -- env | grep DB_
```

---

# Chapter 10: Understanding Resource Consumption

Understanding how applications consume resources is crucial for optimization and planning Kubernetes environments.

## 10.1 Kubernetes Resource Types

### CPU

- **Units**: millicores (m) or cores
  - `100m` = 0.1 cores
  - `1000m` = 1 core
- **Purpose**: Computational tasks
- **Characteristic**: Compressible (can be throttled but won't terminate Pod)

### Memory

- **Units**: Mi (megabytes), Gi (gigabytes), etc.
- **Purpose**: Store application data
- **Characteristic**: Non-compressible (exceeding limit terminates Pod)

## 10.2 View Resource Consumption

### Using top Command

```bash
# View node resource consumption
kubectl top nodes

# Expected output:
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# minikube   150m         3%     512Mi           6%

# View Pod resource consumption
kubectl top pods

# Expected output:
# NAME                            CPU(cores)   MEMORY(bytes)
# nginx-deployment-xxx-yyy        10m          20Mi
# postgres-deployment-xxx-yyy     50m          120Mi
# redis-deployment-xxx-yyy        15m          30Mi
```

### Detailed View

```bash
# View resource consumption by Deployment Pods
kubectl top pods -l app=nginx

# View by namespace
kubectl top pods -n kube-system

# View sorted by memory
kubectl top pods --sort-by=memory

# View all Pods including system
kubectl top pods --all-namespaces
```

## 10.3 Understanding Requests and Limits

### Requests

- **Purpose**: Minimum resource guaranteed
- **Function**: Kubernetes uses this to decide which node to schedule Pod on
- **Issue**: Pod remains Pending if insufficient node resources

### Limits

- **Purpose**: Maximum resource Pod can use
- **CPU**: If exceeded, Pod is throttled (becomes slow)
- **Memory**: If exceeded, Pod is terminated (OOMKilled)

### Example

```yaml
containers:
- name: nginx
  image: nginx:latest
  resources:
    requests:
      memory: "64Mi"     # Minimum needed 64MB memory
      cpu: "250m"        # Minimum needed 0.25 cores
    limits:
      memory: "256Mi"    # Maximum use 256MB memory
      cpu: "500m"        # Maximum use 0.5 cores
```

### Scheduling Principle

```
Node 1: 2 cores, 4GB memory
├─ Pod A: requests 0.5 cores, 1GB
├─ Pod B: requests 0.5 cores, 1GB
├─ Pod C: requests 0.5 cores, 1GB
└─ Pod D: requests 0.5 cores, 1GB
   Full, cannot schedule more

New Pod needs 0.1 cores, 100MB
→ Kubernetes checks requests
→ Node 1 has no available request resources
→ Pod remains Pending
```

## 10.4 Resource Quotas and Namespace Isolation

### Create Namespace

```bash
# Create namespace
kubectl create namespace dev
kubectl create namespace prod

# Deploy in namespace
kubectl -n dev apply -f deployments/nginx-deployment.yaml

# View resources in namespace
kubectl -n dev get pods

# View resources across all namespaces
kubectl get pods --all-namespaces
```

### Set Resource Quota

```bash
# Set resource quota for namespace
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"           # Maximum 2 cores
    requests.memory: "2Gi"      # Maximum 2GB
    limits.cpu: "4"             # Limit maximum 4 cores
    limits.memory: "4Gi"        # Limit maximum 4GB
    pods: "10"                  # Maximum 10 Pods
EOF

# View quota usage
kubectl describe resourcequota compute-quota -n dev
```

## 10.5 Practice: Monitoring and Optimization

### Monitoring Workflow

```bash
# 1. Deploy app with resource requests and limits
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monitored-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: monitored
  template:
    metadata:
      labels:
        app: monitored
    spec:
      containers:
      - name: app
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
EOF

# 2. Monitor resource consumption
kubectl top pods -l app=monitored

# 3. Check for OOMKilled Pods
kubectl describe pods -l app=monitored | grep -A 5 "Last State"

# 4. Adjust requests and limits based on actual consumption
# If Pod frequently OOMKilled, increase memory limit
# If Pod rarely uses full resource, reduce requests
```

### Optimization Tips

1. **Requests should equal or near average actual consumption**
   - Too high: Wastes resources
   - Too low: Pod may fail to run

2. **Limits should be high enough for peak usage**
   - But don't over-provision
   - Monitor actual usage

3. **Use Horizontal Pod Autoscaler (HPA)**
   - Automatically increase replicas based on CPU usage

---

# Chapter 11: Next Learning Steps

Congratulations! You've mastered Kubernetes fundamentals. Now let's explore next learning directions.

## 11.1 Core Advanced Topics

### 1. StatefulSets (Stateful Sets)

**When to Use**: Databases, message queues needing persistent identity

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: "mysql"
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:latest
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

**Learning Focus**:
- Ordered Pod names (mysql-0, mysql-1, mysql-2)
- Persistent identity
- Ordered startup and shutdown

### 2. Ingress (Ingress Controller)

**When to Use**: Manage external HTTP/HTTPS access

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: "app.example.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-service
            port:
              number: 80
  - host: "api.example.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**Learning Focus**:
- Host-based routing
- Path-based routing
- TLS/SSL support

### 3. PersistentVolumes (Persistent Storage)

**When to Use**: Save data beyond Pod lifecycle

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/data/postgres"

---

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  template:
    spec:
      containers:
      - name: postgres
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

**Learning Focus**:
- PersistentVolume and PersistentVolumeClaim
- StorageClass
- Dynamic provisioning

## 11.2 Container Orchestration and Deployment Tools

### Helm (Kubernetes Package Manager)

**Concept**: Manages Kubernetes applications like npm or apt

```bash
# Install Helm
brew install helm

# Search Charts
helm search repo nginx

# Install application
helm install my-nginx bitnami/nginx

# Upgrade application
helm upgrade my-nginx bitnami/nginx --values values.yaml

# Uninstall
helm uninstall my-nginx
```

**Learning Resources**:
- [Helm Official Docs](https://helm.sh/docs/)
- [Artifact Hub](https://artifacthub.io/) - Helm Charts Repository

### Kustomize

**Concept**: Manage Kubernetes configuration using overlay layers

```bash
# Kustomize project structure
k8s-app/
├── kustomization.yaml
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── patch.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch.yaml

# Build and apply
kubectl kustomize overlays/dev | kubectl apply -f -
```

## 11.3 Monitoring and Logging

### Prometheus (Metrics Collection)

```yaml
# ServiceMonitor Example
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: app-metrics
spec:
  selector:
    matchLabels:
      app: nginx
  endpoints:
  - port: metrics
    interval: 30s
```

### ELK Stack (Log Aggregation)

- **Elasticsearch**: Store and index logs
- **Logstash**: Process and transform logs
- **Kibana**: Log visualization and search

### Other Tools

- **Grafana**: Metrics visualization
- **Jaeger**: Distributed tracing
- **Datadog/New Relic**: Commercial monitoring

## 11.4 Security and Compliance

### RBAC (Role-Based Access Control)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa

---

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]

---

apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: default
```

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### Pod Security Policies

```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
  - ALL
```

## 11.5 High Availability and Disaster Recovery

### Multiple Replicas and Autoscaling

```bash
# Manual scaling
kubectl scale deployment nginx-deployment --replicas=5

# Autoscaling (requires Metrics Server)
kubectl autoscale deployment nginx-deployment --min=2 --max=10 --cpu-percent=80
```

### Pod Disruption Budgets

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx
```

## 11.6 Cluster Management

### kubeadm (Production Clusters)

```bash
# Initialize control plane
kubeadm init --pod-network-cidr=10.244.0.0/16

# Join node
kubeadm join <control-plane-host>:<control-plane-port> \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

### Other Cluster Options

- **EKS** (Amazon Elastic Kubernetes Service)
- **GKE** (Google Kubernetes Engine)
- **AKS** (Azure Kubernetes Service)
- **DigitalOcean Kubernetes**
- **K3s** (Lightweight Kubernetes)

## 11.7 Recommended Learning Resources

### Official Resources

- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.28/)
- [Kubernetes Examples](https://github.com/kubernetes/examples)

### Certification Exams

- **CKAD** (Certified Kubernetes Application Developer)
  - Focused on application development
  - 1.5 hours hands-on exam

- **CKA** (Certified Kubernetes Administrator)
  - Focused on cluster management
  - 3 hours hands-on exam

### Recommended Courses and Books

1. **Kubernetes in Action**
   - In-depth explanation of Kubernetes concepts
   - Includes practical exercises

2. **The Kubernetes Book**
   - Quick start guide
   - Real-world examples

3. **Official Kubernetes Training**
   - [LFS258 - Kubernetes for Developers](https://training.linuxfoundation.org/training/kubernetes-for-developers/)
   - [LFS461 - Kubernetes Administration](https://training.linuxfoundation.org/training/kubernetes-administration/)

## 11.8 Project Ideas

### Project 1: Microservices Application

Deploy a multi-tier application:
- Frontend (React/Vue)
- Backend API (Node.js/Python/Go)
- Database (PostgreSQL)
- Caching layer (Redis)
- Message queue (RabbitMQ)

### Project 2: CI/CD Pipeline

Integrate Kubernetes with:
- **GitLab CI/GitHub Actions**: Automated build and test
- **ArgoCD**: GitOps deployment
- **Jenkins**: Automated deployment

### Project 3: Multi-Cluster Management

Manage multiple Kubernetes clusters using kubefed or similar tools.

### Project 4: Monitoring and Alerting

Set up complete monitoring stack:
- Prometheus for metrics collection
- Grafana for visualization
- AlertManager for alerts
- Create meaningful alert rules

## 11.9 Community and Support

### Join Communities

- **Kubernetes Slack**: Official community chat
- **Kubernetes Forum**: Questions and discussions
- **Stack Overflow**: Tag `kubernetes`
- **Reddit**: r/kubernetes

### Conferences and Events

- **KubeCon**: Annual large Kubernetes conference
- **Meetup**: Local Kubernetes user groups
- **Webinars**: Cloud Native Computing Foundation free online talks

## 11.10 Summary: What You've Learned

In this tutorial, you've learned:

✅ **Core Concepts**
- Containers, images, Pods, Deployments, Services

✅ **Environment Setup**
- Setting up Minikube on M2 Mac

✅ **Deploying and Managing Applications**
- Nginx (stateless), PostgreSQL (stateful), Redis (caching layer)

✅ **Networking and Communication**
- Services, DNS, port mapping

✅ **Debugging and Troubleshooting**
- Logs, exec, describe, events

✅ **Advanced Topics**
- Secrets, ConfigMaps, resource limits

✅ **Monitoring and Optimization**
- Resource consumption, top command, quotas

---

## Next Steps Action Plan

1. **Deepen Current Knowledge**
   - Revisit tutorial exercises
   - Experiment modifying YAML configurations
   - Deploy your own applications

2. **Explore Advanced Topics**
   - Learn StatefulSets and Ingress
   - Try Helm
   - Set up monitoring

3. **Engage with Community**
   - Join Kubernetes community
   - Contribute to open source projects
   - Share your learning experience

4. **Prepare for Certification**
   - Consider CKAD or CKA exams
   - Validate knowledge and improve skills

---

**Congratulations on completing the Kubernetes Beginner's Guide!**

You're now ready to use Kubernetes in production environments or further deepen your knowledge. Remember, learning Kubernetes is a continuous journey — always explore, experiment, and learn new best practices.

**Happy Coding! 🚀**
