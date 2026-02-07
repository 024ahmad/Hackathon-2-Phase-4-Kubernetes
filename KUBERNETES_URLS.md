# 🌐 Kubernetes Deployment - Access URLs & Dashboard

## ✅ Haan! Aapka Project Kubernetes Par Chal Raha Hai!

Your **Todo AI Chatbot** is successfully running on **Kubernetes (Minikube)** with all components deployed and healthy.

---

## 📊 Kubernetes Resources Status

### 🎯 Deployed Components

| Component | Type | Status | Replicas | Age |
|-----------|------|--------|----------|-----|
| **Backend Deployment** | Deployment | ✅ Running | 1/1 | 20+ minutes |
| **Frontend Deployment** | Deployment | ✅ Running | 1/1 | 20+ minutes |
| **Backend Service** | LoadBalancer | ✅ Active | - | 20+ minutes |
| **Frontend Service** | LoadBalancer | ✅ Active | - | 20+ minutes |

### 📦 Pods (Running Containers)

| Pod Name | Status | IP | Node |
|----------|--------|-----|------|
| **todo-chatbot-backend-84cd7fc8d4-x5ftd** | ✅ Running (1/1) | 10.244.0.5 | minikube |
| **todo-chatbot-frontend-5f4495cfcf-5bgb8** | ✅ Running (1/1) | 10.244.0.4 | minikube |

### 🔌 Services (Network Endpoints)

| Service | Type | Cluster IP | External IP | Ports | NodePort |
|---------|------|------------|-------------|-------|----------|
| **todo-chatbot-backend** | LoadBalancer | 10.101.194.84 | 127.0.0.1 | 8000 | 30800 |
| **todo-chatbot-frontend** | LoadBalancer | 10.101.167.126 | 127.0.0.1 | 3000 | 30300 |

---

## 🌐 Application Access URLs

### Your Deployed Application URLs (Windows Browser)

#### 🎨 Frontend Application
```
http://localhost:3000
```
**Features:**
- User Sign Up / Sign In
- Task Management Dashboard
- AI Chat Interface
- Responsive UI

#### ⚙️ Backend API
```
http://localhost:8000
```
**Features:**
- RESTful API endpoints
- Health check endpoint
- JWT authentication

#### 📚 API Documentation (Swagger UI)
```
http://localhost:8000/docs
```
**Interactive API documentation where you can:**
- View all API endpoints
- Test API calls directly
- See request/response schemas
- Try authentication

#### 📊 Alternative API Docs (ReDoc)
```
http://localhost:8000/redoc
```

---

## 🎛️ Kubernetes Dashboard

### Access Kubernetes Dashboard (Web UI)

**Dashboard URL:**
```
http://localhost:9090
```

**What You Can See:**
- All deployed resources (Pods, Services, Deployments)
- Resource usage (CPU, Memory)
- Logs for each pod
- Events and status
- Scale deployments
- View YAML configurations

### Dashboard Features:

1. **Workloads** → View Deployments, Pods, ReplicaSets
2. **Services** → View Service endpoints
3. **Config and Storage** → ConfigMaps, Secrets
4. **Cluster** → Nodes, Namespaces, Events

---

## 🔍 Kubernetes Internal URLs

### Cluster-Internal URLs (Within Kubernetes)

These URLs work **inside Kubernetes cluster**:

#### Backend Service (Internal)
```
http://todo-chatbot-backend.default.svc.cluster.local:8000
```
**Or short form:**
```
http://todo-chatbot-backend:8000
```

#### Frontend Service (Internal)
```
http://todo-chatbot-frontend.default.svc.cluster.local:3000
```
**Or short form:**
```
http://todo-chatbot-frontend:3000
```

---

## 🚀 Access Methods

### Method 1: Port Forwarding (Current - Active ✅)

**How it works:** WSL Kubernetes → Windows localhost

**Active Port Forwards:**
```bash
Frontend: localhost:3000 → K8s Service → Pod (10.244.0.4)
Backend:  localhost:8000 → K8s Service → Pod (10.244.0.5)
Dashboard: localhost:9090 → K8s Dashboard
```

**PIDs (Process IDs):**
- Frontend: 11633
- Backend: 11634
- Dashboard: 13080

**Check Status:**
```bash
ps aux | grep port-forward | grep -v grep
```

### Method 2: NodePort (Alternative)

**Using Minikube IP directly:**
```
Minikube IP: 192.168.49.2
Frontend: http://192.168.49.2:30300
Backend:  http://192.168.49.2:30800
```

**Note:** This may not work from Windows due to WSL2 networking. Port forwarding is recommended.

### Method 3: Minikube Service Command

**Get URLs:**
```bash
minikube service todo-chatbot-frontend --url
minikube service todo-chatbot-backend --url
```

**Open in browser:**
```bash
minikube service todo-chatbot-frontend
minikube service todo-chatbot-backend
```

### Method 4: LoadBalancer (Current Setup)

**External IPs assigned:**
```
Frontend: 127.0.0.1:3000
Backend:  127.0.0.1:8000
```

Via `minikube tunnel` (running in background).

---

## 📋 Verification Commands

### Check if Your App is Running on Kubernetes

```bash
# View all resources
kubectl get all

# View pods
kubectl get pods

# View services
kubectl get svc

# View deployments
kubectl get deployments

# Detailed view with IPs
kubectl get pods -o wide

# Check pod health
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Real-time logs
kubectl logs -l app.kubernetes.io/component=backend -f
kubectl logs -l app.kubernetes.io/component=frontend -f
```

### Verify Port Forwarding

```bash
# Check if port forwarding is active
ps aux | grep port-forward

# Test connections
curl http://localhost:3000
curl http://localhost:8000/health
curl http://localhost:9090
```

---

## 🎯 Complete Architecture

```
┌─────────────────────────────────────────────────┐
│           Windows Browser                        │
│  http://localhost:3000 (Frontend)               │
│  http://localhost:8000 (Backend API)            │
│  http://localhost:9090 (K8s Dashboard)          │
└──────────────────┬──────────────────────────────┘
                   │ Port Forwarding
                   ↓
┌─────────────────────────────────────────────────┐
│              WSL2 / Minikube                     │
│                                                  │
│  ┌────────────────────────────────────────┐    │
│  │   Kubernetes Cluster (Minikube)        │    │
│  │                                         │    │
│  │  ┌──────────────────────────────────┐ │    │
│  │  │  Namespace: default               │ │    │
│  │  │                                   │ │    │
│  │  │  Services:                        │ │    │
│  │  │  - todo-chatbot-backend   :8000   │ │    │
│  │  │  - todo-chatbot-frontend  :3000   │ │    │
│  │  │                                   │ │    │
│  │  │  Pods:                            │ │    │
│  │  │  - Backend Pod   (10.244.0.5)    │ │    │
│  │  │  - Frontend Pod  (10.244.0.4)    │ │    │
│  │  └──────────────────────────────────┘ │    │
│  │                                         │    │
│  │  ┌──────────────────────────────────┐ │    │
│  │  │  Namespace: kubernetes-dashboard  │ │    │
│  │  │  - Dashboard Pod  :9090          │ │    │
│  │  └──────────────────────────────────┘ │    │
│  └────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────┐
│         External Services (Internet)             │
│  - Neon PostgreSQL (Cloud Database)             │
│  - Google Gemini API                             │
│  - Cohere API                                    │
└─────────────────────────────────────────────────┘
```

---

## 📊 Resource Details

### Backend Deployment

```yaml
Name: todo-chatbot-backend
Replicas: 1
Image: todo-backend:latest
Container Port: 8000
Service Type: LoadBalancer
NodePort: 30800
Resources:
  Limits: CPU 500m, Memory 512Mi
  Requests: CPU 250m, Memory 256Mi
```

**Environment Variables:**
- DATABASE_URL → Neon PostgreSQL
- GEMINI_API_KEY → Google AI
- COHERE_API_KEY → Cohere
- BETTER_AUTH_SECRET → JWT
- DEBUG → True

### Frontend Deployment

```yaml
Name: todo-chatbot-frontend
Replicas: 1
Image: todo-frontend:latest
Container Port: 3000
Service Type: LoadBalancer
NodePort: 30300
Resources:
  Limits: CPU 500m, Memory 512Mi
  Requests: CPU 250m, Memory 256Mi
```

**Environment Variables:**
- NEXT_PUBLIC_API_URL → Backend URL
- BETTER_AUTH_SECRET → JWT
- NEXT_PUBLIC_DEBUG → true

---

## 🎮 Management & Monitoring

### View Logs

```bash
# Backend logs (real-time)
kubectl logs -l app.kubernetes.io/component=backend -f

# Frontend logs (real-time)
kubectl logs -l app.kubernetes.io/component=frontend -f

# Specific pod logs
kubectl logs todo-chatbot-backend-84cd7fc8d4-x5ftd -f
kubectl logs todo-chatbot-frontend-5f4495cfcf-5bgb8 -f

# Dashboard logs
kubectl logs -n kubernetes-dashboard -l k8s-app=kubernetes-dashboard
```

### Scale Application

```bash
# Scale backend to 3 replicas
kubectl scale deployment todo-chatbot-backend --replicas=3

# Scale frontend to 3 replicas
kubectl scale deployment todo-chatbot-frontend --replicas=3

# Check scaling
kubectl get pods -w
```

### Restart Deployments

```bash
# Restart backend (rolling update)
kubectl rollout restart deployment todo-chatbot-backend

# Restart frontend (rolling update)
kubectl rollout restart deployment todo-chatbot-frontend

# Check status
kubectl rollout status deployment todo-chatbot-backend
```

### Resource Usage

```bash
# View CPU/Memory usage
kubectl top pods

# View node resources
kubectl top nodes

# Detailed pod metrics
kubectl describe pod <pod-name>
```

---

## 🔧 Troubleshooting

### Port Forwarding Not Working

```bash
# Check if running
ps aux | grep port-forward

# Kill and restart
pkill -f port-forward

# Start again
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 &
kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0 &
kubectl port-forward -n kubernetes-dashboard svc/kubernetes-dashboard 9090:80 --address 0.0.0.0 &
```

### Pods Not Running

```bash
# Check pod status
kubectl get pods

# Describe pod to see events
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Delete and recreate
kubectl delete pod <pod-name>
```

### Dashboard Not Accessible

```bash
# Check dashboard status
kubectl get pods -n kubernetes-dashboard

# Restart dashboard
kubectl rollout restart -n kubernetes-dashboard deployment kubernetes-dashboard

# Check port forward
ps aux | grep dashboard
```

---

## 📖 Quick Reference

### All Active URLs

```
✅ Frontend App:    http://localhost:3000
✅ Backend API:     http://localhost:8000
✅ API Docs:        http://localhost:8000/docs
✅ K8s Dashboard:   http://localhost:9090
```

### Common Commands

```bash
# View everything
kubectl get all

# Check logs
kubectl logs -f <pod-name>

# Execute command in pod
kubectl exec -it <pod-name> -- /bin/sh

# Delete deployment
helm uninstall todo-chatbot

# Restart port forwarding
./start-k8s-access.sh  # (if script exists)
```

---

## 🎉 Confirmation

### YES! Your Project is Running on Kubernetes!

✅ **Kubernetes Cluster:** Minikube (Local)
✅ **Namespace:** default
✅ **Pods:** 2 (Backend + Frontend)
✅ **Services:** 2 (LoadBalancer type)
✅ **Deployments:** 2 (with 1 replica each)
✅ **ReplicaSets:** 2 (managing pods)
✅ **Dashboard:** Enabled and accessible
✅ **Monitoring:** Metrics server enabled

---

## 📱 Access Now!

**Open these URLs in your Windows browser:**

1. **Frontend:** http://localhost:3000
2. **Backend API Docs:** http://localhost:8000/docs
3. **Kubernetes Dashboard:** http://localhost:9090

---

**Your Todo AI Chatbot is fully deployed on Kubernetes! 🚀☸️**
