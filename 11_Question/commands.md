# Resource Requests & Limits Lab - Commands Used

## 1. Verify the Namespace

Check if the namespace exists:

```bash
kubectl get ns limits-lab
```

Create it if it does not exist:

```bash
kubectl create namespace limits-lab
```

---

## 2. Apply the Pod Manifest

```bash
kubectl apply -f nginx-limits-pod.yaml
```

---

## 3. Verify the Pod

```bash
kubectl get pods -n limits-lab
```

View Pod details:

```bash
kubectl get pods -n limits-lab -o wide
```

Watch until the Pod reaches the **Running** state:

```bash
kubectl get pods -n limits-lab -w
```

Press **Ctrl + C** to stop watching.

---

## 4. Inspect the Pod

```bash
kubectl describe pod nginx-limits-pod -n limits-lab
```

Verify:

```text
Image: nginx:1.21

Requests:
  cpu: 100m
  memory: 128Mi

Limits:
  cpu: 200m
  memory: 256Mi
```

---

## 5. Verify Requests and Limits Using JSONPath

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources}'
```

---

## 6. Verify Complete Pod YAML

```bash
kubectl get pod nginx-limits-pod -n limits-lab -o yaml
```

---

## 7. Verify Container Image

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].image}{"\n"}'
```

Expected:

```text
nginx:1.21
```

---

## 8. Verify Resource Requests

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.requests.cpu}{"\n"}'
```

Expected:

```text
100m
```

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.requests.memory}{"\n"}'
```

Expected:

```text
128Mi
```

---

## 9. Verify Resource Limits

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.limits.cpu}{"\n"}'
```

Expected:

```text
200m
```

```bash
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.limits.memory}{"\n"}'
```

Expected:

```text
256Mi
```

---

# Complete Command Sequence

```bash
# Verify namespace
kubectl get ns limits-lab

# Create namespace if it doesn't exist
kubectl create namespace limits-lab

# Apply Pod manifest
kubectl apply -f nginx-limits-pod.yaml

# Verify Pod
kubectl get pods -n limits-lab
kubectl get pods -n limits-lab -o wide
kubectl get pods -n limits-lab -w

# Inspect Pod
kubectl describe pod nginx-limits-pod -n limits-lab

# Verify resources
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources}'

# Verify complete YAML
kubectl get pod nginx-limits-pod -n limits-lab -o yaml

# Verify image
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].image}{"\n"}'

# Verify requests
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.requests.cpu}{"\n"}'

kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.requests.memory}{"\n"}'

# Verify limits
kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.limits.cpu}{"\n"}'

kubectl get pod nginx-limits-pod -n limits-lab \
-o jsonpath='{.spec.containers[*].resources.limits.memory}{"\n"}'
```

---

# Expected Outcome

```text
Namespace
limits-lab
        │
        ▼
Pod
nginx-limits-pod
        │
        ▼
Image
nginx:1.21
        │
        ▼
Requests
CPU:    100m
Memory: 128Mi
        │
        ▼
Limits
CPU:    200m
Memory: 256Mi
        │
        ▼
Status
Running
```

---

## Key Takeaways

- **Requests** determine the **minimum CPU and memory** guaranteed to a container and are used by the scheduler to place Pods on suitable nodes.
- **Limits** define the **maximum CPU and memory** a container can consume.
- If a container exceeds its **CPU limit**, Kubernetes throttles CPU usage.
- If a container exceeds its **memory limit**, it is typically **OOMKilled** (Out Of Memory Killed).
- Setting both **requests** and **limits** helps ensure predictable scheduling and stable resource usage in a Kubernetes cluster.