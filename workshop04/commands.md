# 1. Apply Kubernetes configuration
Run these commands from the directory containing your three YAML files.

## 1. Create/update Namespace, ConfigMap and Secret
```powershell
kubectl apply -f .\1_rustfs-cfg.yaml
```

## 2. Create/update StatefulSet, headless Service and ClusterIP Service
```powershell
kubectl apply -f .\2_rustfs-sts.yaml
```

## 3. Create/update Gateway and HTTPRoutes
```powershell
kubectl apply -f .\3_rustfs-gws.yaml
```

# 2. Restart RustFS and monitor startup
A ConfigMap or Secret update does not automatically restart existing Pods when the values are consumed through environment variables. Restart the StatefulSet to pick up the changes.

```powershell
# Restart RustFS Pods
kubectl rollout restart statefulset rustfs-sts -n workshop04

# Monitor Pod startup
kubectl get pods -n workshop04 -w
```

Press `Ctrl+C` after pods have stabilised

Check the rollout
```powershell
kubectl rollout status statefulset rustfs-sts -n workshop04
```

# 3. Verify StatefulSet, Pods and PVCs
```powershell
# Check StatefulSet
kubectl get statefulset -n workshop04

# Check Pods and their assigned nodes
kubectl get pods -n workshop04 -o wide

# Check persistent volume claims
kubectl get pvc -n workshop04

# Inspect the first RustFS Pod if troubleshooting is required
kubectl describe pod rustfs-sts-0 -n workshop04

# Check RustFS logs
kubectl logs rustfs-sts-0 -n workshop04
```

Expected:
- StatefulSet should have all desired replicas ready.
- Pods should show Running and READY.
- PVCs should show Bound.

# 4. Verify Gateway and HTTPRoutes
```powershell
# List Gateway
kubectl get gateway -n workshop04

# List HTTPRoutes
kubectl get httproute -n workshop04

# Inspect Gateway configuration and conditions
kubectl describe gateway rustfs-gtw -n workshop04

# Inspect API route
kubectl describe httproute rustfs-api-httproute -n workshop04

# Inspect Console route
kubectl describe httproute rustfs-console-httproute -n workshop04
```

Look for these Gateway conditions:
```txt
Accepted: True
Programmed: True
```

# 5. (Optional) Access RustFS directly without Gateway
```powershell
# Forward RustFS Service ports directly
kubectl port-forward -n workshop04 svc/rustfs-svc 9000:9000 9001:9001
```

# 6. Identify the Cilium Gateway Service
```powershell
# Find the Cilium Gateway Service
kubectl get svc -A | findstr rustfs-gtw

# Check Gateway address and programming status
kubectl get gateway rustfs-gtw -n workshop04 -o wide

# Inspect the Gateway Service
kubectl get svc cilium-gateway-rustfs-gtw -n workshop04 -o wide
```

# 7. Identify the Cilium Envoy Pod
```powershell
# List Cilium components and their assigned nodes
kubectl get pods -n kube-system -o wide | findstr cilium
```

Identify the cilium-envoy Pod running on the worker node. For example:
```txt
cilium-envoy-v92cb
```

Check whether it uses the host network:
```powershell
kubectl get pod cilium-envoy-v92cb -n kube-system -o jsonpath="{.spec.hostNetwork}"
```
If it returns `true`, use the following port-forward command.
```powershell
# Forward Windows localhost:80 to the Cilium Gateway NodePort
kubectl port-forward -n kube-system pod/cilium-envoy-v92cb 80:30363
```

# 8. Test
```powershell
# Test RustFS S3 API health
curl.exe -i http://localhost/health

# Test the root endpoint
curl.exe -v http://localhost/

# Open RustFS Console
Start-Process "http://localhost/rustfs/console/"
```