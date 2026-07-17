# HPA Lab - Commands Used

## 1. Apply the Deployment

```bash
kubectl apply -f api-deployment.yaml
```

## 2. Verify the Deployment

```bash
kubectl get deployment api-service
```

## 3. Verify the Initial Pod

```bash
kubectl get pods
```

View Pod details, IP address, and Node placement:

```bash
kubectl get pods -o wide
```

## 4. Apply the HorizontalPodAutoscaler

```bash
kubectl apply -f api-hpa.yaml
```

## 5. Verify the HPA

```bash
kubectl get hpa api-service
```

## 6. Inspect HPA Details and Events

```bash
kubectl describe hpa api-service
```

Check:

```text
Reference:         Deployment/api-service
Min replicas:      2
Max replicas:      10
Target CPU:        50%
```

## 7. Verify Deployment Scaling

```bash
kubectl get deployment api-service
```

The Deployment initially specifies:

```text
replicas: 1
```

The HPA specifies:

```text
minReplicas: 2
```

Therefore, the HPA should increase the Deployment's desired replica count to at least `2`.

## 8. Verify the Pods

```bash
kubectl get pods
```

Expected result:

```text
2 api-service Pods Running
```

## 9. Watch the Scaling Process

```bash
kubectl get pods -w
```

Press `Ctrl+C` to stop watching.

## 10. Verify the Deployment Replica Count

```bash
kubectl get deployment api-service
```

Or check the replica values directly:

```bash
kubectl get deployment api-service \
  -o custom-columns='NAME:.metadata.name,DESIRED:.spec.replicas,CURRENT:.status.replicas,READY:.status.readyReplicas'
```

## 11. Verify the CPU Request

```bash
kubectl get deployment api-service \
  -o jsonpath='{.spec.template.spec.containers[*].resources.requests.cpu}{"\n"}'
```

Expected output:

```text
100m
```

## 12. Verify HPA Configuration

```bash
kubectl get hpa api-service -o yaml
```

Check:

```text
minReplicas: 2

maxReplicas: 10

averageUtilization: 50
```

## Complete Command Sequence

```bash
# Apply Deployment
kubectl apply -f api-deployment.yaml

# Verify Deployment
kubectl get deployment api-service

# Verify Initial Pod
kubectl get pods

# View Pod Details
kubectl get pods -o wide

# Apply HPA
kubectl apply -f api-hpa.yaml

# Verify HPA
kubectl get hpa api-service

# Inspect HPA Configuration, Conditions, and Events
kubectl describe hpa api-service

# Verify Deployment Scaled to at Least 2 Replicas
kubectl get deployment api-service

# Verify Pods
kubectl get pods

# Watch Pod Scaling
kubectl get pods -w

# Verify Deployment Replica Counts
kubectl get deployment api-service \
  -o custom-columns='NAME:.metadata.name,DESIRED:.spec.replicas,CURRENT:.status.replicas,READY:.status.readyReplicas'

# Verify CPU Request
kubectl get deployment api-service \
  -o jsonpath='{.spec.template.spec.containers[*].resources.requests.cpu}{"\n"}'

# Verify Complete HPA Configuration
kubectl get hpa api-service -o yaml
```

## Key Observation

```text
api-deployment.yaml
        |
        | replicas: 1
        | CPU request: 100m
        v
   api-service Deployment
        |
        v
      1 Pod

api-hpa.yaml
        |
        | minReplicas: 2
        | maxReplicas: 10
        | CPU target: 50%
        v
       HPA
        |
        | Updates Deployment replica count
        v
   Deployment replicas >= 2
        |
        v
   At least 2 Pods Running
```

## Key Takeaway

> The HPA controls the desired replica count of the target Deployment within the configured minimum and maximum range. Even though the Deployment manifest initially specifies `replicas: 1`, the HPA enforces `minReplicas: 2` and scales the Deployment to at least two replicas.

> CPU-based HPA scaling requires CPU resource requests because utilization is calculated relative to the requested CPU. A working resource metrics pipeline is required for CPU-based scaling decisions.