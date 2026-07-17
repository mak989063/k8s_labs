# Init Container Pattern Lab - Commands Used

## 1. Apply the Pod Manifest

```bash
kubectl apply -f gate-pod.yaml
```

---

## 2. Verify the Pod

```bash
kubectl get pods
```

Expected:

```text
gate-pod   0/1   Init:0/1
```

---

## 3. Watch the Pod Status

```bash
kubectl get pods -w
```

The Pod remains in the **Init:0/1** state because the Init Container is waiting for the database Service to become available.

Press **Ctrl + C** to stop watching.

---

## 4. Inspect the Pod

```bash
kubectl describe pod gate-pod
```

Verify:

- Init Container: `wait-for-db`
- Main Container: `web-app`
- Init Container is repeatedly checking DNS resolution for:
  - `db-service.default.svc.cluster.local`

---

## 5. View Init Container Logs

```bash
kubectl logs gate-pod -c wait-for-db
```

You should see output similar to:

```text
Waiting for database service...
Waiting for database service...
Waiting for database service...
```

---

## 6. Create the Database Service

```bash
kubectl create service clusterip db-service --tcp=80:80
```

---

## 7. Verify the Service

```bash
kubectl get svc
```

Expected:

```text
NAME         TYPE        CLUSTER-IP      PORT(S)
db-service   ClusterIP   <cluster-ip>    80/TCP
```

---

## 8. Verify the Pod is Running

```bash
kubectl get pods
```

Expected:

```text
gate-pod   1/1   Running
```

---

## 9. Verify Init Container Completed

```bash
kubectl describe pod gate-pod
```

Expected:

```text
Init Containers:
  wait-for-db
    State: Terminated
    Reason: Completed

Containers:
  web-app
    State: Running
```

---

## 10. View Main Container Logs

```bash
kubectl logs gate-pod -c web-app
```

---

## 11. View Complete Pod YAML

```bash
kubectl get pod gate-pod -o yaml
```

---

# Complete Command Sequence

```bash
# Apply the Pod manifest
kubectl apply -f gate-pod.yaml

# Verify Pod
kubectl get pods

# Watch Pod status
kubectl get pods -w

# Inspect Pod
kubectl describe pod gate-pod

# View Init Container logs
kubectl logs gate-pod -c wait-for-db

# Create the missing dependency
kubectl create service clusterip db-service --tcp=80:80

# Verify Service
kubectl get svc

# Verify Pod becomes Running
kubectl get pods

# Inspect Pod again
kubectl describe pod gate-pod

# View application logs
kubectl logs gate-pod -c web-app

# View complete Pod YAML
kubectl get pod gate-pod -o yaml
```

---

# Expected Flow

```text
Apply Pod
      │
      ▼
Init Container Starts
      │
      ▼
DNS Lookup
db-service.default.svc.cluster.local
      │
      ▼
Service Not Found
      │
      ▼
Pod Status = Init:0/1
      │
      ▼
Create Service
kubectl create service clusterip db-service --tcp=80:80
      │
      ▼
CoreDNS Resolves Service
      │
      ▼
Init Container Completes
      │
      ▼
Main Container Starts
      │
      ▼
Pod Status = Running
```

---

# Key Takeaways

- Init Containers always execute **before** the main application containers.
- The main container does **not** start until all Init Containers complete successfully.
- Init Containers are ideal for waiting on dependencies such as databases, message brokers, or external services.
- In this lab, the Init Container repeatedly performs a DNS lookup for the fully qualified domain name (FQDN):
  - `db-service.default.svc.cluster.local`
- Once the `db-service` ClusterIP Service is created, CoreDNS resolves the FQDN, the Init Container exits successfully, and Kubernetes starts the `web-app` container.