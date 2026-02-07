# 🔧 WSL2 Minikube Access Fix

## Problem
Windows browser cannot access Minikube services running in WSL2 due to network isolation.

## Solution Options

### ✅ Option 1: Port Forwarding (Recommended)

Use kubectl port-forward to expose services to Windows:

#### Start Port Forwarding

Open **TWO separate WSL terminals** and run:

**Terminal 1 (Frontend):**
```bash
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0
```

**Terminal 2 (Backend):**
```bash
kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0
```

Keep both terminals open!

#### Access URLs

From Windows browser:
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8000
- **API Docs:** http://localhost:8000/docs

---

### Option 2: PowerShell Port Forwarding Script

Create this PowerShell script in Windows to automatically forward ports:

**File:** `start-port-forward.ps1`

```powershell
# Start port forwarding in background

Write-Host "Starting Kubernetes port forwarding..." -ForegroundColor Green

# Frontend port forward
Start-Job -Name "frontend-forward" -ScriptBlock {
    wsl -d Ubuntu bash -c "kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0"
}

# Backend port forward
Start-Job -Name "backend-forward" -ScriptBlock {
    wsl -d Ubuntu bash -c "kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0"
}

Write-Host "Port forwarding started!" -ForegroundColor Green
Write-Host "Frontend: http://localhost:3000" -ForegroundColor Cyan
Write-Host "Backend: http://localhost:8000" -ForegroundColor Cyan
Write-Host ""
Write-Host "To stop, run: Get-Job | Stop-Job" -ForegroundColor Yellow

# Keep jobs running
Get-Job
```

**Run in PowerShell:**
```powershell
powershell -ExecutionPolicy Bypass -File start-port-forward.ps1
```

**Stop forwarding:**
```powershell
Get-Job | Stop-Job
Get-Job | Remove-Job
```

---

### Option 3: WSL IP Access (Alternative)

Get WSL IP and access directly:

#### Get WSL IP Address

In WSL:
```bash
hostname -I | awk '{print $1}'
```

Or in Windows PowerShell:
```powershell
wsl hostname -I
```

Example output: `172.x.x.x`

#### Access via WSL IP

**This requires additional setup:**

1. In WSL, run:
```bash
# Allow connections from Windows
sudo iptables -A INPUT -p tcp --dport 3000 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8000 -j ACCEPT
```

2. Port forward in WSL:
```bash
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 &
kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0 &
```

3. Access from Windows:
```
http://<WSL-IP>:3000  (Frontend)
http://<WSL-IP>:8000  (Backend)
```

---

### Option 4: Minikube Service Command (Quick Test)

This opens a tunnel temporarily:

In WSL:
```bash
# This will open browser in WSL (may not work in headless WSL)
minikube service todo-chatbot-frontend

# Or get URL
minikube service todo-chatbot-frontend --url
```

---

## 🎯 Recommended Workflow

### Quick Start (Best for Development)

1. **Start Port Forwarding (in WSL):**

   Open WSL terminal:
   ```bash
   cd "/mnt/e/Quarter_4_of_GIAIC/Hackathon Projects/Hackathon-2/Copy/Phase-4/Hackathon-2-The-Evolution-of-Todo-App"

   # Run both in one command
   kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 &
   kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0 &
   ```

2. **Access in Windows Browser:**
   - Frontend: http://localhost:3000
   - Backend: http://localhost:8000/docs

3. **View Logs (separate terminal):**
   ```bash
   kubectl logs -l "app.kubernetes.io/component=frontend" -f
   kubectl logs -l "app.kubernetes.io/component=backend" -f
   ```

---

## 🔍 Verification Steps

### Check if Port Forwarding is Active

In WSL:
```bash
ps aux | grep port-forward
```

Should show:
```
kubectl port-forward svc/todo-chatbot-frontend 3000:3000
kubectl port-forward svc/todo-chatbot-backend 8000:8000
```

### Test Connectivity from Windows

In Windows PowerShell:
```powershell
# Test frontend
curl http://localhost:3000

# Test backend
curl http://localhost:8000/health
```

### Check if Pods are Running

In WSL:
```bash
kubectl get pods
```

Should show both as Running (1/1).

---

## 🛑 Stop Port Forwarding

### Kill port-forward processes:

In WSL:
```bash
pkill -f "port-forward"
```

Or find and kill specific processes:
```bash
ps aux | grep port-forward
kill <PID>
```

---

## 🚨 Troubleshooting

### Port Already in Use

If you get "port already in use" error:

**In WSL:**
```bash
# Find what's using the port
lsof -i :3000
lsof -i :8000

# Kill the process
kill -9 <PID>
```

**In Windows PowerShell:**
```powershell
# Find what's using the port
netstat -ano | findstr :3000
netstat -ano | findstr :8000

# Kill the process
taskkill /PID <PID> /F
```

### Connection Refused

1. Check if pods are running:
   ```bash
   kubectl get pods
   ```

2. Check if services exist:
   ```bash
   kubectl get svc
   ```

3. Check pod logs:
   ```bash
   kubectl logs <pod-name>
   ```

### Port Forward Keeps Dying

Add `--v=6` for debugging:
```bash
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 --v=6
```

### Pods Not Ready

```bash
# Check pod status
kubectl describe pod <pod-name>

# Check logs
kubectl logs <pod-name>

# Restart deployment
kubectl rollout restart deployment todo-chatbot-frontend
kubectl rollout restart deployment todo-chatbot-backend
```

---

## 📝 Permanent Solution Script

Create this bash script in your project root:

**File:** `start-k8s-access.sh`

```bash
#!/bin/bash

echo "🚀 Starting Kubernetes Services Access..."

# Kill any existing port forwards
pkill -f "port-forward" 2>/dev/null

# Start port forwarding in background
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 > /tmp/frontend-forward.log 2>&1 &
FRONTEND_PID=$!

kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0 > /tmp/backend-forward.log 2>&1 &
BACKEND_PID=$!

# Wait for ports to be ready
sleep 3

echo ""
echo "✅ Port forwarding active!"
echo ""
echo "📱 Access URLs (from Windows):"
echo "   Frontend:  http://localhost:3000"
echo "   Backend:   http://localhost:8000"
echo "   API Docs:  http://localhost:8000/docs"
echo ""
echo "📊 Process IDs:"
echo "   Frontend: $FRONTEND_PID"
echo "   Backend:  $BACKEND_PID"
echo ""
echo "🛑 To stop: pkill -f port-forward"
echo ""

# Keep script running
tail -f /tmp/frontend-forward.log /tmp/backend-forward.log
```

**Make it executable and run:**
```bash
chmod +x start-k8s-access.sh
./start-k8s-access.sh
```

---

## 🎉 Success!

Once port forwarding is active, you can access your application from Windows:

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8000
- **Swagger Docs:** http://localhost:8000/docs

The application is fully functional with:
- ✅ Kubernetes orchestration
- ✅ Auto-healing
- ✅ Scalability
- ✅ Health monitoring
- ✅ Load balancing

---

## 📖 Additional Resources

- Check deployment: `kubectl get all`
- View logs: `kubectl logs -f <pod-name>`
- Scale: `kubectl scale deployment <name> --replicas=3`
- Update: `helm upgrade todo-chatbot ./todo-chatbot`
- Uninstall: `helm uninstall todo-chatbot`

---

**Quick Reference:**

```bash
# Start access
kubectl port-forward svc/todo-chatbot-frontend 3000:3000 --address 0.0.0.0 &
kubectl port-forward svc/todo-chatbot-backend 8000:8000 --address 0.0.0.0 &

# Check status
kubectl get pods
kubectl get svc

# View logs
kubectl logs -l app.kubernetes.io/component=frontend -f

# Stop
pkill -f port-forward
```

🚀 **Your application is now accessible from Windows!**
