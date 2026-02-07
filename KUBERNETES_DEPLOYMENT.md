# Kubernetes Deployment Guide - Todo AI Chatbot

## 🚀 Deploy to Minikube (Local Kubernetes)

This guide will help you deploy the Todo AI Chatbot to your local Minikube cluster using Helm charts.

## Prerequisites

Ensure you have the following installed:

| Tool | Version | Check Command | Installation |
|------|---------|---------------|--------------|
| Minikube | 1.30+ | `minikube version` | [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/start/) |
| kubectl | 1.28+ | `kubectl version --client` | [kubernetes.io/docs/tasks/tools](https://kubernetes.io/docs/tasks/tools/) |
| Helm | 3.12+ | `helm version` | [helm.sh/docs/intro/install](https://helm.sh/docs/intro/install/) |
| Docker | 24.0+ | `docker --version` | [docs.docker.com/get-docker](https://docs.docker.com/get-docker/) |

## Step 1: Start Minikube

Start your Minikube cluster:

```bash
# Start Minikube with sufficient resources
minikube start --cpus=4 --memory=4096 --driver=docker

# Verify Minikube is running
minikube status

# Get Minikube IP (save this for later)
export MINIKUBE_IP=$(minikube ip)
echo "Minikube IP: $MINIKUBE_IP"
```

## Step 2: Load Docker Images into Minikube

**IMPORTANT:** Minikube uses its own Docker daemon. You need to load your local images into Minikube.

### Option A: Build images inside Minikube (Recommended)

```bash
# Point your shell to Minikube's Docker daemon
eval $(minikube docker-env)

# Build backend image
cd backend
docker build -t todo-backend:latest .

# Build frontend image
cd ../frontend
docker build -t todo-frontend:latest .

# Verify images are in Minikube
docker images | grep todo-

# Go back to project root
cd ..
```

### Option B: Load existing images

If you already built images outside Minikube:

```bash
# Load backend image
minikube image load todo-backend:latest

# Load frontend image
minikube image load todo-frontend:latest

# Verify images
minikube image ls | grep todo-
```

## Step 3: Verify Helm Chart

Navigate to the Helm chart directory and verify the configuration:

```bash
# Navigate to chart directory
cd todo-chatbot

# Lint the chart to check for errors
helm lint .

# Dry run to see what will be deployed
helm install todo-chatbot . --dry-run --debug

# Go back to project root
cd ..
```

## Step 4: Deploy with Helm

Deploy the application using Helm:

```bash
# Install the chart
helm install todo-chatbot ./todo-chatbot

# Or upgrade if already installed
helm upgrade --install todo-chatbot ./todo-chatbot

# Watch deployment progress
kubectl get pods -w
```

## Step 5: Verify Deployment

Check that all resources are created and running:

```bash
# View all resources
kubectl get all -l "app.kubernetes.io/instance=todo-chatbot"

# Check deployments
kubectl get deployments

# Check services
kubectl get services

# Check pods
kubectl get pods

# Check pod logs
kubectl logs -l app.kubernetes.io/component=backend -f
kubectl logs -l app.kubernetes.io/component=frontend -f
```

## Step 6: Access Your Application

### Method 1: Using NodePort (Recommended for Minikube)

```bash
# Get Minikube IP
export MINIKUBE_IP=$(minikube ip)

# Access Frontend
echo "Frontend: http://$MINIKUBE_IP:30300"

# Access Backend API
echo "Backend API: http://$MINIKUBE_IP:30800"

# Access API Docs
echo "API Docs: http://$MINIKUBE_IP:30800/docs"

# Open frontend in browser
minikube service todo-chatbot-frontend
```

### Method 2: Using Port Forwarding

```bash
# Forward backend port
kubectl port-forward svc/todo-chatbot-backend 8000:8000 &

# Forward frontend port
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 &

# Access locally
echo "Frontend: http://localhost:3000"
echo "Backend API: http://localhost:8000"
echo "API Docs: http://localhost:8000/docs"
```

### Method 3: Using Minikube Service Command

```bash
# Get frontend URL
minikube service todo-chatbot-frontend --url

# Get backend URL
minikube service todo-chatbot-backend --url

# Open frontend in default browser
minikube service todo-chatbot-frontend
```

## Deployed Configuration

### Backend Service
- **Image:** `todo-backend:latest`
- **Port:** 8000
- **NodePort:** 30800
- **Replicas:** 1
- **Database:** Neon PostgreSQL
- **Health Check:** `/health` endpoint

### Frontend Service
- **Image:** `todo-frontend:latest`
- **Port:** 3000
- **NodePort:** 30300
- **Replicas:** 1
- **Backend URL:** Dynamic (Minikube IP)

### Environment Variables

All environment variables from your `.env` files are configured:

**Backend:**
- DATABASE_URL (Neon PostgreSQL)
- GEMINI_API_KEY (Google Gemini)
- COHERE_API_KEY (Cohere)
- BETTER_AUTH_SECRET (JWT)
- DEBUG mode

**Frontend:**
- NEXT_PUBLIC_API_URL (Backend URL)
- BETTER_AUTH_SECRET (JWT)
- Debug mode

## Management Commands

### View Logs

```bash
# Backend logs
kubectl logs -l app.kubernetes.io/component=backend -f

# Frontend logs
kubectl logs -l app.kubernetes.io/component=frontend -f

# Specific pod logs
kubectl logs <pod-name> -f

# Previous pod logs (if crashed)
kubectl logs <pod-name> --previous
```

### Scale Applications

```bash
# Scale backend
kubectl scale deployment todo-chatbot-backend --replicas=3

# Scale frontend
kubectl scale deployment todo-chatbot-frontend --replicas=3

# View scaling
kubectl get pods -w
```

### Restart Deployments

```bash
# Restart backend
kubectl rollout restart deployment todo-chatbot-backend

# Restart frontend
kubectl rollout restart deployment todo-chatbot-frontend

# Check rollout status
kubectl rollout status deployment todo-chatbot-backend
kubectl rollout status deployment todo-chatbot-frontend
```

### Update Application

After making code changes:

```bash
# 1. Rebuild images in Minikube
eval $(minikube docker-env)
docker build -t todo-backend:latest ./backend
docker build -t todo-frontend:latest ./frontend

# 2. Restart deployments to use new images
kubectl rollout restart deployment todo-chatbot-backend
kubectl rollout restart deployment todo-chatbot-frontend

# Or upgrade with Helm
helm upgrade todo-chatbot ./todo-chatbot
```

### Debug Pods

```bash
# Describe pod
kubectl describe pod <pod-name>

# Execute commands in pod
kubectl exec -it <pod-name> -- /bin/sh

# Check pod events
kubectl get events --sort-by='.lastTimestamp'

# Check resource usage
kubectl top pods
```

### Uninstall Application

```bash
# Uninstall with Helm
helm uninstall todo-chatbot

# Or delete resources manually
kubectl delete all -l "app.kubernetes.io/instance=todo-chatbot"

# Verify deletion
kubectl get all
```

## Troubleshooting

### Pods Not Starting

```bash
# Check pod status
kubectl get pods

# Describe pod to see events
kubectl describe pod <pod-name>

# Check logs
kubectl logs <pod-name>

# Common issues:
# - Image pull errors: Make sure images are in Minikube (eval $(minikube docker-env))
# - CrashLoopBackOff: Check logs for application errors
# - Pending: Check resource availability (kubectl describe node)
```

### Image Pull Errors

```bash
# If you see "ImagePullBackOff" or "ErrImagePull"

# 1. Verify images exist in Minikube
eval $(minikube docker-env)
docker images | grep todo-

# 2. Rebuild if needed
docker build -t todo-backend:latest ./backend
docker build -t todo-frontend:latest ./frontend

# 3. Restart pods
kubectl delete pod <pod-name>
```

### Can't Access Application

```bash
# Check if services are running
kubectl get svc

# Check if pods are ready
kubectl get pods

# Get Minikube IP
minikube ip

# Test backend directly
curl http://$(minikube ip):30800/health

# Check service endpoints
kubectl get endpoints
```

### Database Connection Issues

```bash
# Check backend logs for connection errors
kubectl logs -l app.kubernetes.io/component=backend

# Verify environment variables
kubectl exec <backend-pod> -- env | grep DATABASE_URL

# Test internet connectivity from pod
kubectl exec <backend-pod> -- ping -c 3 google.com
```

### Pod Resource Issues

```bash
# Check resource limits
kubectl describe pod <pod-name> | grep -A 5 "Limits:"

# Check node resources
kubectl top nodes
kubectl top pods

# Increase resources in values.yaml if needed
```

## Helm Chart Structure

```
todo-chatbot/
├── Chart.yaml              # Chart metadata
├── values.yaml            # Configuration values
└── templates/
    ├── deployment.yaml    # Backend & Frontend deployments
    ├── service.yaml       # Backend & Frontend services
    ├── serviceaccount.yaml # Service account
    ├── NOTES.txt          # Post-install instructions
    ├── _helpers.tpl       # Template helpers
    └── tests/
        └── test-connection.yaml
```

## Configuration Options (values.yaml)

### Backend Configuration

```yaml
backend:
  enabled: true/false        # Enable/disable backend
  replicaCount: 1           # Number of replicas
  image:
    repository: todo-backend # Image name
    pullPolicy: Never        # Pull policy
    tag: latest             # Image tag
  service:
    type: NodePort          # Service type
    port: 8000              # Internal port
    nodePort: 30800         # External port
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi
```

### Frontend Configuration

Similar structure to backend with different ports (3000/30300).

## Production Considerations

For production deployment, consider:

1. **Change Image Pull Policy:** Set to `IfNotPresent` or `Always`
2. **Use Container Registry:** Push images to Docker Hub/ECR/GCR
3. **Enable Ingress:** Configure ingress for domain access
4. **Add TLS/SSL:** Use cert-manager for HTTPS
5. **Set Resource Limits:** Configure appropriate CPU/memory
6. **Enable Autoscaling:** Configure HPA for auto-scaling
7. **Add Monitoring:** Use Prometheus/Grafana
8. **Configure Persistent Storage:** For database if needed
9. **Secrets Management:** Use Kubernetes Secrets for sensitive data
10. **Backup Strategy:** Regular database backups

## Next Steps

1. **Test the Application:**
   - Open frontend in browser
   - Create user account
   - Test task creation
   - Try AI chat interface

2. **Monitor Application:**
   - Watch pod logs
   - Check resource usage
   - Monitor API responses

3. **Scale as Needed:**
   - Adjust replicas based on load
   - Configure resource limits
   - Enable autoscaling

4. **Deploy to Production:**
   - Use managed Kubernetes (EKS/GKE/AKS)
   - Configure CI/CD pipeline
   - Set up monitoring and alerting

---

## Quick Reference

```bash
# Start Minikube
minikube start --cpus=4 --memory=4096

# Build images
eval $(minikube docker-env)
docker build -t todo-backend:latest ./backend
docker build -t todo-frontend:latest ./frontend

# Deploy
helm install todo-chatbot ./todo-chatbot

# Access
minikube service todo-chatbot-frontend
minikube service todo-chatbot-backend

# Monitor
kubectl get pods -w
kubectl logs -f <pod-name>

# Uninstall
helm uninstall todo-chatbot

# Stop Minikube
minikube stop
```

---

🎉 **Your Todo AI Chatbot is now running on Kubernetes!**

For issues or questions, check the logs and events:
```bash
kubectl logs -l app.kubernetes.io/component=backend -f
kubectl logs -l app.kubernetes.io/component=frontend -f
kubectl get events --sort-by='.lastTimestamp'
```
