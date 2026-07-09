# Apply the manifest
kubectl apply -f gauntlet.yaml

# Check Pod status
kubectl get pods

# Diagnose Scheduling Failure
kubectl describe pod gauntlet-pod

# Edit the manifest (Fix CPU & Memory Requests)
vim gauntlet.yaml

# Reapply the manifest
kubectl apply -f gauntlet.yaml

# If apply fails due to immutable fields, recreate the Pod
kubectl delete pod gauntlet-pod
kubectl apply -f gauntlet.yaml

# Verify Pod status
kubectl get pods

# Diagnose CrashLoopBackOff
kubectl logs gauntlet-pod

# View previous container logs (if required)
kubectl logs gauntlet-pod --previous

# Edit the manifest (Fix 'slpeep' -> 'sleep')
vim gauntlet.yaml

# Recreate the Pod with the corrected manifest
kubectl delete pod gauntlet-pod
kubectl apply -f gauntlet.yaml

# Verify the Pod is Running
kubectl get pods

# Verify resource requests and container command
kubectl describe pod gauntlet-pod