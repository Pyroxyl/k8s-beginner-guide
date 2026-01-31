# Kubernetes Beginner Learning Guide

A hands-on Kubernetes learning project with working deployments of Nginx, PostgreSQL, and Redis on Minikube. This guide is designed for beginners to understand core Kubernetes concepts through practical examples.

## Project Overview

This repository contains:
- A complete learning guide with step-by-step tutorials
- Quick reference notes for key Kubernetes concepts
- Common kubectl commands organized by category
- Working YAML configurations for Nginx, PostgreSQL, and Redis
- All applications currently deployed and running on Minikube

## Prerequisites

Before starting, ensure you have:
- **Minikube** installed and running (8 CPU, 7.8GB RAM recommended)
- **kubectl** CLI tool installed and configured
- **Docker** or OrbStack for container runtime
- Basic understanding of containers and command line

## Quick Start

### 1. Verify Minikube is Running
```bash
minikube status
kubectl get nodes
```

### 2. Check Current Deployments
```bash
kubectl get all
kubectl get pods
kubectl get svc
```

### 3. Access Applications

**Nginx Web Server (NodePort 32173):**
```bash
minikube service nginx-deployment
# or directly
curl http://$(minikube ip):32173
```

**PostgreSQL (via port-forward):**
```bash
kubectl port-forward svc/postgres-deployment 5432:5432
```

**Redis (via port-forward):**
```bash
kubectl port-forward svc/redis-deployment 6379:6379
```

### 4. Debug Containers

Enter a container:
```bash
kubectl exec -it deployment/nginx-deployment -- /bin/sh
```

View logs:
```bash
kubectl logs deployment/nginx-deployment
```

## File Structure

```
k8s-beginner-guide/
├── README.md                          # This file - project overview
├── LEARNING-GUIDE.md                  # Complete tutorial for learning K8s
├── k8s-notes.md                       # Quick reference of key concepts
├── commands-cheatsheet.md             # Common kubectl commands
├── deployments/
│   ├── nginx-deployment.yaml          # Nginx web server deployment
│   └── multi-app-deployment.yaml      # PostgreSQL and Redis deployments
└── .claude.md                         # Claude Code configuration
```

## Learning Path

1. **Start here** → Read README.md (this file)
2. **Learn concepts** → Study k8s-notes.md for key definitions
3. **Study guide** → Follow LEARNING-GUIDE.md for detailed tutorial
4. **Reference** → Use commands-cheatsheet.md for common operations
5. **Explore** → Interact with running deployments using kubectl commands

## Current Deployments

All three applications are deployed and running:

- **Nginx** — Web server, exposed on NodePort 32173
- **PostgreSQL** — Database, ClusterIP service
- **Redis** — Cache, ClusterIP service

## Common Tasks

### Deploy or Update Applications
```bash
kubectl apply -f deployments/nginx-deployment.yaml
kubectl apply -f deployments/multi-app-deployment.yaml
```

### Monitor Resources
```bash
kubectl get all
kubectl describe deployment nginx-deployment
kubectl top pods
```

### Troubleshoot Issues
```bash
kubectl logs deployment/nginx-deployment
kubectl describe pod <pod-name>
kubectl exec -it <pod-name> -- /bin/sh
```

## Next Steps

After mastering the basics, explore:
- ConfigMaps and Secrets for configuration management
- StatefulSets for stateful applications
- Ingress for advanced routing
- Helm for templating and package management
- K3s as a lightweight alternative to Minikube

## Additional Resources

- **commands-cheatsheet.md** — Complete reference of kubectl commands
- **LEARNING-GUIDE.md** — In-depth explanations of each concept
- **k8s-notes.md** — Key concept definitions and terminology

---

**Created:** January 31, 2026
**Status:** All deployments running and ready to explore
