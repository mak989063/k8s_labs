# Question 16 - Multi-Container Pod with Sidecar Logging

## Objective

Deploy a multi-container Pod consisting of:

- An **Nginx** container serving a web application.
- A **BusyBox sidecar** container continuously streaming the Nginx access logs.
- A shared **emptyDir** volume for log sharing.
- Verify the Pod, access the application using port forwarding, and inspect logs from the sidecar container.

---

# Step 1: Create the Namespace

Create the namespace:

```bash
kubectl apply -f namespace.yaml
```

Verify:

```bash
kubectl get namespaces
```

Expected:

```text
NAME                   STATUS   AGE
assignment-namespace   Active
```

---

# Step 2: Create the Multi-Container Pod

Deploy the Pod:

```bash
kubectl apply -f pod.yaml
```

Verify:

```bash
kubectl get pods -n assignment-namespace
```

Expected:

```text
NAME             READY   STATUS    RESTARTS   AGE
web-server-pod   2/2     Running   0          20s
```

---

# Step 3: Inspect the Pod

View Pod details:

```bash
kubectl describe pod web-server-pod -n assignment-namespace
```

List container names:

```bash
kubectl get pod web-server-pod \
-n assignment-namespace \
-o jsonpath='{.spec.containers[*].name}'
```

Expected:

```text
nginx-container log-sidecar
```

View container ports:

```bash
kubectl get pod web-server-pod \
-n assignment-namespace \
-o jsonpath='{range .spec.containers[*]}{.name}{" -> "}{.ports[*].containerPort}{"\n"}{end}'
```

Expected:

```text
nginx-container -> 80
log-sidecar ->
```

---

# Step 4: Port Forward the Nginx Application

Forward local port **8080** to container port **80**:

```bash
kubectl port-forward pod/web-server-pod 8080:80 -n assignment-namespace
```

Expected:

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

> **Note:** In browser-based lab environments, `kubectl port-forward` occupies the terminal. If only one terminal is available, run it in the background:

```bash
kubectl port-forward pod/web-server-pod 8080:80 -n assignment-namespace &
```

Verify:

```bash
curl http://localhost:8080
```

Expected:

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

---

# Step 5: View Logs from the Sidecar Container

Display logs:

```bash
kubectl logs web-server-pod \
-n assignment-namespace \
-c log-sidecar
```

Expected:

```text
127.0.0.1 - - [17/Jul/2026:18:44:50 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.14.1" "-"
```

This confirms that:

- Nginx is writing access logs.
- Both containers are sharing the same `emptyDir` volume.
- The sidecar container is continuously streaming the logs.

---

# Verify Shared Volume

View Pod configuration:

```bash
kubectl describe pod web-server-pod -n assignment-namespace
```

Confirm:

- Shared volume: `shared-logs`
- Mounted in:
  - `nginx-container`
  - `log-sidecar`

---

# Cleanup

Delete the Pod:

```bash
kubectl delete pod web-server-pod -n assignment-namespace
```

Delete the Namespace:

```bash
kubectl delete namespace assignment-namespace
```

---

# Flow Diagram

```text
                    Client
                       │
                 HTTP Request
                       │
                       ▼
                nginx-container
                       │
        Writes access.log to shared volume
                       │
              emptyDir (shared-logs)
                       │
                       ▼
               log-sidecar (tail -f)
                       │
                       ▼
                kubectl logs -c log-sidecar
```

---

# Key Takeaways

- A Pod can contain multiple containers that work together.
- Containers inside the same Pod share the same network namespace.
- `emptyDir` provides temporary shared storage for containers within a Pod.
- The Sidecar pattern enables auxiliary functionality such as logging, monitoring, and proxying.
- `kubectl port-forward` allows local access to applications running inside Pods.
- `kubectl logs -c <container-name>` retrieves logs from a specific container in a multi-container Pod.