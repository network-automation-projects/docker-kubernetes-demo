# kubectl Commands Reference

Common kubectl commands for managing Kubernetes resources in this lab.


### You can check progress with:
kubectl get pods -w          # Watch pods in real-timekubectl get svc coffee-service  # Check if External IP gets assigned

## Resource Management

### Apply Manifests

```bash
# Apply a single manifest
kubectl apply -f manifests/pod.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml

# Apply all manifests in a directory
kubectl apply -f manifests/

# Apply with dry-run to preview changes
kubectl apply -f manifests/deployment.yaml --dry-run=client
```

### View Resources

```bash
# List all pods
kubectl get pods

# List with more details
kubectl get pods -o wide

# List deployments
kubectl get deployments

# List services
kubectl get services

# List all resources
kubectl get all

# Watch resources in real-time
kubectl get pods -w
kubectl get deployments -w
```

### Describe Resources

```bash
# Get detailed information about a pod
kubectl describe pod <pod-name>

# Get detailed information about a deployment
kubectl describe deployment coffee-deployment

# Get detailed information about a service
kubectl describe service coffee-service
```

### Delete Resources

```bash
# Delete a specific pod
kubectl delete pod <pod-name>

# Delete a deployment (also deletes associated pods)
kubectl delete deployment coffee-deployment

# Delete a service
kubectl delete service coffee-service

# Delete all resources from manifests
kubectl delete -f manifests/
```

## Demonstrating Self-Healing

### Test Pod Recovery

```bash
# 1. Get current pod names
kubectl get pods

# 2. Delete a pod
kubectl delete pod <pod-name>

# 3. Watch Kubernetes recreate it automatically
kubectl get pods -w

# 4. Verify the new pod is running
kubectl get pods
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

## Debugging and Troubleshooting

### View Pod Logs

```bash
# View logs from a pod
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs -f <pod-name>

# View logs from all pods with a label
kubectl logs -l app=nccoffee

# View logs from previous container instance (if restarted)
kubectl logs <pod-name> --previous
```

### Execute Commands in Pods

```bash
# Open an interactive shell in a pod
kubectl exec -it <pod-name> -- /bin/sh

# Execute a command in a pod
kubectl exec <pod-name> -- ls -la
```

### View Events

```bash
# View all events in the namespace
kubectl get events

# Watch events in real-time
kubectl get events -w

# View events for a specific resource
kubectl describe pod <pod-name> | grep Events -A 10
```

## Service Access

### Get Service Information

```bash
# Get service details including external IP
kubectl get service coffee-service

# Get service details in YAML format
kubectl get service coffee-service -o yaml

# Get service details in JSON format
kubectl get service coffee-service -o json
```

### Port Forwarding (Alternative to LoadBalancer)

```bash
# Forward local port to pod port
kubectl port-forward <pod-name> 8080:80

# Forward local port to service port
kubectl port-forward service/coffee-service 8080:80

# Access via http://localhost:8080
```

## Cluster Information

### Cluster Status

```bash
# Get cluster information
kubectl cluster-info

# Get cluster version
kubectl version

# Get node information
kubectl get nodes

# Get detailed node information
kubectl describe node <node-name>
```

### Context Management

```bash
# View current context
kubectl config current-context

# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>

# View current configuration
kubectl config view
```

## Output Formats

### Custom Output Formats

```bash
# YAML output
kubectl get pod <pod-name> -o yaml

# JSON output
kubectl get pod <pod-name> -o json

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName

# Wide output (more columns)
kubectl get pods -o wide
```

## Useful Aliases

Consider adding these to your shell profile:

```bash
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgd='kubectl get deployments'
alias kgs='kubectl get services'
alias kdp='kubectl describe pod'
alias kdd='kubectl describe deployment'
alias kds='kubectl describe service'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
```

## Tips

- Use `-w` flag to watch resources in real-time
- Use `--dry-run=client` to preview changes without applying
- Use `-o yaml` to see the full resource definition
- Use labels and selectors to filter resources: `kubectl get pods -l app=nccoffee`
- Use `kubectl explain <resource>` to get documentation for resource fields

