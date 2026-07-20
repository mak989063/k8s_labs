# Commands – Kubernetes Resource Requests and Limits

## 1. Verify Namespace Exists

```bash
kubectl get namespaces
```

or

```bash
kubectl get ns limits-lab
```

---

## 2. Create the Pod

```bash
kubectl apply -f nginx-limits-pod.yaml
```

---

## 3. Verify Pod Status

```bash
kubectl get pods -n limits-lab
```

Expected:

```text
NAME               READY   STATUS    RESTARTS   AGE
nginx-limits-pod   1/1     Running   0          20s
```

---

## 4. Describe the Pod

```bash
kubectl describe pod nginx-limits-pod -n limits-lab
```

Verify:

- Requests
  - CPU: 100m
  - Memory: 128Mi

- Limits
  - CPU: 200m
  - Memory: 256Mi

---

## 5. View the Pod YAML

```bash
kubectl get pod nginx-limits-pod -n limits-lab -o yaml
```

Verify the following section:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "200m"
    memory: "256Mi"
```

---

## 6. View Resource Requests and Limits

```bash
kubectl describe pod nginx-limits-pod -n limits-lab | grep -A6 "Limits"
```

or

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o=jsonpath='{.spec.containers[0].resources}'
```

---

## 7. Verify Container Image

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o=jsonpath='{.spec.containers[0].image}'
```

Expected:

```text
nginx:1.21
```

---

## 8. Verify Container Name

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o=jsonpath='{.spec.containers[0].name}'
```

Expected:

```text
nginx
```

---

## 9. Verify Requests

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o=jsonpath='{.spec.containers[0].resources.requests}'
```

Expected:

```text
{"cpu":"100m","memory":"128Mi"}
```

---

## 10. Verify Limits

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o=jsonpath='{.spec.containers[0].resources.limits}'
```

Expected:

```text
{"cpu":"200m","memory":"256Mi"}
```

---

## 11. Open an Interactive Shell

```bash
kubectl exec -it nginx-limits-pod -n limits-lab -- sh
```

Exit:

```bash
exit
```

---

## 12. View Pod Events

```bash
kubectl describe pod nginx-limits-pod -n limits-lab
```

Scroll to the **Events** section to verify successful scheduling.

---

## 13. Delete the Pod

```bash
kubectl delete pod nginx-limits-pod -n limits-lab
```

---

# Flow Diagram

```
                     Developer
                         │
                         ▼
               Apply Pod Manifest
                         │
                         ▼
                  Kubernetes API
                         │
                         ▼
                    Scheduler
                         │
        Uses Resource Requests (100m,128Mi)
                         │
                         ▼
          Selects Suitable Worker Node
                         │
                         ▼
                    Kubelet
                         │
                         ▼
               Starts nginx Container
                         │
                         ▼
       CPU Limit = 200m (Throttled if exceeded)
       Memory Limit = 256Mi (OOMKilled if exceeded)
```

---

# Key Takeaways

- **Resource Requests** define the minimum CPU and memory required by a container.
- The Kubernetes Scheduler uses **requests** to select an appropriate worker node.
- **Resource Limits** define the maximum CPU and memory a container can consume.
- CPU usage beyond the limit is **throttled**.
- Memory usage beyond the limit results in the container being **OOMKilled**.
- Properly configuring requests and limits improves cluster stability and resource utilization.
- Defining both requests and limits is a Kubernetes best practice for production workloads.