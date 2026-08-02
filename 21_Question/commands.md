# Commands - Vertical Pod Autoscaler (VPA)

## 1. Create the Deployment

```bash
kubectl apply -f api-deployment.yaml
```

---

## 2. Verify the Deployment

```bash
kubectl get deployment api-service
```

```bash
kubectl get pods -l app=api-service
```

Expected:

```text
NAME                           READY   STATUS
api-service-xxxxx              1/1     Running
```

---

## 3. Verify Initial Resource Requests

```bash
kubectl describe deployment api-service
```

Expected:

```text
Requests:
  cpu:     500m
  memory:  1Gi
```

---

## 4. Create the VPA (Observation Mode)

```bash
kubectl apply -f api-vpa.yaml
```

---

## 5. Verify the VPA

```bash
kubectl get vpa
```

Expected:

```text
NAME      MODE   CPU   MEM
api-vpa   Off
```

---

## 6. Describe the VPA

```bash
kubectl describe vpa api-vpa
```

Expected:

```text
Update Mode: Off
Target Ref:
  Kind: Deployment
  Name: api-service
```

---

## 7. Update VPA to Auto Mode

Edit the manifest:

```yaml
updatePolicy:
  updateMode: Auto
```

Re-apply:

```bash
kubectl apply -f api-vpa.yaml
```

---

## 8. Verify the Updated Configuration

```bash
kubectl describe vpa api-vpa
```

Expected:

```text
Update Mode: Auto
```

---

## 9. View the VPA YAML

```bash
kubectl get vpa api-vpa -o yaml
```

Verify:

```yaml
updatePolicy:
  updateMode: Auto
```

---

## 10. Verify Deployment Still Exists

```bash
kubectl get deployment api-service
```

---

## 11. Verify Pods

```bash
kubectl get pods -l app=api-service
```

---

# Summary

- Created Deployment **api-service**
- Configured initial resource requests:
  - CPU: **500m**
  - Memory: **1Gi**
- Created VPA **api-vpa**
- Started in **Off** mode
- Updated VPA to **Auto** mode
- Verified active configuration