# Setup and Run Guide - Docker Kubernetes Demo

## Initial Setup (First Time Only)

### Prerequisites for Mac

1. **Install Homebrew** (if you don't have it):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Minikube**:
   ```bash
   brew install minikube
   ```

3. **Install Docker Desktop** (if not already installed):
   - Download from [docker.com](https://www.docker.com/products/docker-desktop) (free for personal use)
   - Install and open Docker Desktop
   - Ensure Docker is running (check the Docker icon in your menu bar)

4. **Start Minikube cluster**:
   ```bash
   minikube start --driver=docker
   ```
   > Note: On Apple Silicon, it auto-handles everything. Works on Intel too.

5. **Verify cluster is running**:
   ```bash
   kubectl get nodes
   ```
   You should see one node with status "Ready".

6. **Enable useful addons** (optional but recommended):
   ```bash
   minikube addons enable ingress
   minikube addons enable metrics-server
   ```

---

## Deploy the Application

### Step 1: Navigate to Project Directory

```bash
cd docker-kubernetes-demo
```

### Step 2: Deploy Resources (in order)

Deploy resources in order to understand the progression from Pod → Deployment → Service:

```bash
# 1. Deploy a basic pod (demonstrates fragility)
kubectl apply -f manifests/pod.yaml

# 2. Deploy the deployment (production-ready with 20 replicas)
kubectl apply -f manifests/deployment.yaml

# 3. Expose the deployment via service
kubectl apply -f manifests/service.yaml
```

### Step 3: Verify Deployment

```bash
# Check all resources
kubectl get all

# You should see:
# - 1 pod (coffee-pod)
# - 1 deployment (coffee-deployment) with 20 replicas
# - 20 pods from the deployment (coffee-deployment-xxxxx)
# - 1 service (coffee-service)

# Get detailed status
kubectl get deployments
kubectl get services
kubectl get pods
```

### Step 4: Watch Pods Being Created

```bash
# Watch pods being created in real-time
kubectl get pods -w
# Press Ctrl+C to stop watching
```

---

## Access the Application

### Option 1: Using Minikube Service (Recommended for Minikube)

```bash
# This will open the service in your default browser
minikube service coffee-service

# Or get the service URL
minikube service coffee-service --url
```

### Option 2: Using Port Forwarding

```bash
# Forward local port 8080 to service port 80
kubectl port-forward service/coffee-service 8080:80

# Then access in browser: http://localhost:8080
# Keep this terminal open while accessing the service
```

### Option 3: Using LoadBalancer (if external IP is assigned)

```bash
# Get the external IP (may take a few minutes)
kubectl get service coffee-service

# Once EXTERNAL-IP is assigned (not <pending>), access it:
curl http://<EXTERNAL-IP>
# Or open in browser: http://<EXTERNAL-IP>
```

---

## Demonstrate Self-Healing

### Test Pod Recovery

```bash
# 1. Get a pod name from the deployment
kubectl get pods

# 2. Delete one of the deployment pods (not coffee-pod)
kubectl delete pod coffee-deployment-xxxxx-xxxxx

# 3. Watch Kubernetes automatically recreate it
kubectl get pods -w

# You'll see the pod get deleted, then a new one created automatically!
# Press Ctrl+C to stop watching
```

### Test Deployment Scaling

```bash
# Scale deployment to different replica count
kubectl scale deployment coffee-deployment --replicas=5

# Verify scaling
kubectl get pods

# Scale back up
kubectl scale deployment coffee-deployment --replicas=20
```

---

## Explore and Learn

### View Detailed Information

```bash
# Describe resources
kubectl describe deployment coffee-deployment
kubectl describe service coffee-service
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# View logs from all pods with the label
kubectl logs -l app=nccoffee

# Get resource information in YAML format
kubectl get deployment coffee-deployment -o yaml
```

### Useful Commands

```bash
# Check cluster info
kubectl cluster-info

# View events
kubectl get events

# Watch resources in real-time
kubectl get pods -w
kubectl get services -w
```

---

## Cleanup (When Done)

### Delete All Resources

```bash
# Delete all resources at once
kubectl delete -f manifests/

# Or delete individually
kubectl delete pod coffee-pod
kubectl delete deployment coffee-deployment
kubectl delete service coffee-service

# Verify everything is deleted
kubectl get all
```

### Stop Minikube (Optional)

```bash
# Stop the cluster (saves resources)
minikube stop

# Delete the cluster (removes everything)
minikube delete
```

---

## Troubleshooting

### Pods Stuck in "Pending"

```bash
kubectl describe pod <pod-name>
# Check the Events section for errors
```

### Service Has No External IP

- **Minikube**: Use `minikube service` or `kubectl port-forward` instead
- **Cloud**: Wait 1-2 minutes for LoadBalancer provisioning

### Connection Refused Errors

```bash
# Check if pods are running
kubectl get pods

# Check pod logs
kubectl logs <pod-name>
```

### Check Cluster Connectivity

```bash
kubectl cluster-info
kubectl get nodes
```

---

## Quick Reference

```bash
# Check status
kubectl get all

# Watch resources
kubectl get pods -w

# Get service URL (Minikube)
minikube service coffee-service --url

# Port forward
kubectl port-forward service/coffee-service 8080:80

# View logs
kubectl logs -l app=nccoffee

# Delete everything
kubectl delete -f manifests/
```

---

## Notes

- The deployment creates 20 replicas, so you'll see many pods
- LoadBalancer services on cloud providers may take a few minutes to get an external IP
- For local testing with Minikube, use `minikube service` or port forwarding
- See `notes/kubectl-commands.md` for a comprehensive command reference
