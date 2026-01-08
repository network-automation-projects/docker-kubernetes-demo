# Kubernetes Fundamentals Lab

Implemented a basic Kubernetes application using Pods, Deployments, and Services to demonstrate container orchestration concepts including self-healing, replication, and service discovery.

## Overview

This lab demonstrates the progression from basic container deployment (Pods) to production-ready orchestration (Deployments and Services). The application deploys a static website across multiple replicas with automatic load balancing and self-healing capabilities.

## Key Concepts Practiced

- **Declarative Infrastructure**: Defining desired state using YAML manifests
- **Pod Lifecycle Management**: Understanding the basic unit of deployment
- **ReplicaSets and Fault Tolerance**: Maintaining desired replica count with automatic recovery
- **Service Discovery**: Exposing applications via stable network endpoints
- **Load Balancing**: Distributing traffic across multiple pod instances
- **Safe Teardown and Redeploy Workflows**: Managing application updates and rollbacks

## Architecture

The lab demonstrates three Kubernetes resources in progression:

1. **Pod** (`manifests/pod.yaml`): Basic container instance
   - Demonstrates why pods alone are insufficient for production
   - No automatic restart on failure
   - No scaling capabilities

2. **Deployment** (`manifests/deployment.yaml`): Pod management layer
   - Maintains 20 replicas for high availability
   - Automatic self-healing when pods fail
   - Enables rolling updates and rollbacks

3. **Service** (`manifests/service.yaml`): Network abstraction layer
   - Provides stable DNS name and IP address
   - Load balances traffic across all pod replicas
   - Exposes application via LoadBalancer (external access)

## Prerequisites

- Kubernetes cluster (local or cloud-based)
  - Minikube, Kind, or cloud provider (GKE, EKS, AKS, Linode LKE)
- `kubectl` CLI tool configured for your cluster
- Basic understanding of YAML syntax

## Setup

1. **Configure kubectl** (if using a cloud cluster):
   ```bash
   # Copy your kubeconfig.yaml to ~/.kube/config
   # Or set KUBECONFIG environment variable
   export KUBECONFIG=/path/to/kubeconfig.yaml
   ```

2. **Verify cluster connection**:
   ```bash
   kubectl cluster-info
   kubectl get nodes
   ```

## Usage

### Deploy the Application

Deploy resources in order to understand the progression:

```bash
# 1. Deploy a basic pod (demonstrates fragility)
kubectl apply -f manifests/pod.yaml

# 2. Deploy the deployment (production-ready)
kubectl apply -f manifests/deployment.yaml

# 3. Expose the deployment via service
kubectl apply -f manifests/service.yaml
```

### Verify Deployment

```bash
# Check pod status
kubectl get pods

# Check deployment status
kubectl get deployments

# Check service and get external IP
kubectl get services

# View detailed information
kubectl describe deployment coffee-deployment
kubectl describe service coffee-service
```

### Demonstrate Self-Healing

```bash
# Get a pod name
kubectl get pods

# Delete a pod
kubectl delete pod <pod-name>

# Watch Kubernetes automatically recreate it
kubectl get pods -w
```

### Access the Application

Once the LoadBalancer service has an external IP:

```bash
# Get the external IP
kubectl get service coffee-service

# Access via browser or curl
curl http://<EXTERNAL-IP>
```

### Cleanup

```bash
# Remove all resources
kubectl delete -f manifests/

# Or delete individually
kubectl delete pod coffee-pod
kubectl delete deployment coffee-deployment
kubectl delete service coffee-service
```

## Learning Outcomes

After completing this lab, you should understand:

- The relationship between Pods, Deployments, and Services
- How Kubernetes maintains desired state (self-healing)
- How Services provide stable networking for dynamic pods
- The importance of labels and selectors for resource management
- Basic kubectl commands for cluster management

## Common kubectl Commands

See `notes/kubectl-commands.md` for a comprehensive list of useful commands.

## Tools Used

- **Kubernetes**: Container orchestration platform
- **kubectl**: Command-line tool for Kubernetes
- **YAML**: Declarative configuration format
- **Docker**: Container runtime (via container images)

## Notes

- The deployment uses 20 replicas to demonstrate scaling and load distribution
- The LoadBalancer service type is cloud-provider specific (may require additional setup for local clusters)
- For local development, consider using `NodePort` or `ClusterIP` service types instead

