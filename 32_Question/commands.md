# Kubernetes Lab: Host-Based Ingress Routing

## 1. Objective

Deploy two applications in the Kubernetes cluster and expose them through a single Ingress using host-based routing.

### Expected routing

| Domain | Backend Service | Container Image | Expected Response |
|---|---|---|---|
| api.company.com | api-service | nginx:alpine | Welcome to nginx |
| admin.company.com | admin-service | httpd:alpine | It works! |

**Namespace:** default

**Ingress:** host-ingress

---

## 2. Verify Kubernetes Cluster

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

Check whether the Ingress Controller is running:

```bash
kubectl get pods -A
kubectl get ingressclass
```

---

## 3. Task 1 – Deploy Backend Applications

### Step 1: Create API Deployment

```bash
kubectl create deployment api-app --image=nginx:alpine
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

### Step 2: Expose API Deployment

```bash
kubectl expose deployment api-app \
  --name=api-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Verify:

```bash
kubectl get svc api-service
```

### Step 3: Create Admin Deployment

```bash
kubectl create deployment admin-app --image=httpd:alpine
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

### Step 4: Expose Admin Deployment

```bash
kubectl expose deployment admin-app \
  --name=admin-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Verify:

```bash
kubectl get svc
```

Expected services:

```text
NAME            TYPE        CLUSTER-IP      PORT(S)
api-service     ClusterIP   <cluster-ip>    80/TCP
admin-service   ClusterIP   <cluster-ip>    80/TCP
```

---

## 4. Task 2 – Configure Host-Based Ingress

### Step 1: Create manifest

```bash
vi host-ingress.yaml
```

### Step 2: Add Ingress configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  rules:
    - host: api.company.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80

    - host: admin.company.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 80
```

### Step 3: Apply manifest

```bash
kubectl apply -f host-ingress.yaml
```

Expected output:

```text
ingress.networking.k8s.io/host-ingress created
```

### Step 4: Verify Ingress

```bash
kubectl get ingress
kubectl describe ingress host-ingress
```

Check backend services:

```bash
kubectl get svc
```

---

## 5. Task 3 – Verify Host-Based Routing

### Step 1: Test API routing

```bash
curl -H "Host: api.company.com" http://localhost
```

Expected response:

```text
Welcome to nginx!
```

### Step 2: Test Admin routing

```bash
curl -H "Host: admin.company.com" http://localhost
```

Expected response:

```html
<html>
<body>
<h1>It works!</h1>
</body>
</html>
```

**Note:** The exact Nginx welcome page can contain additional HTML. Apache returns its default HTML page.

If localhost does not connect, inspect the Ingress Controller Service:

```bash
kubectl get svc -A
```

Use the actual externally accessible IP and port of the Ingress Controller instead of localhost.

---

## 6. Troubleshooting Commands

### Check Pods

```bash
kubectl get pods -o wide
kubectl describe pods
```

### Check Deployments

```bash
kubectl get deployments
kubectl describe deployment api-app
kubectl describe deployment admin-app
```

### Check Services

```bash
kubectl get svc
kubectl describe svc api-service
kubectl describe svc admin-service
```

### Check Ingress

```bash
kubectl get ingress
kubectl describe ingress host-ingress
```

### Check EndpointSlices

```bash
kubectl get endpointslices
```

### Check Ingress Controller Logs

```bash
kubectl get pods -A
```

Identify the Ingress Controller pod and inspect its logs:

```bash
kubectl logs -n <controller-namespace> <controller-pod-name>
```

---

## 7. Complete Verification

Run all commands:

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
kubectl get ingress
kubectl get endpointslices
```

Test both domains:

```bash
curl -H "Host: api.company.com" http://localhost

curl -H "Host: admin.company.com" http://localhost
```

### Expected Architecture

```text
                 External Traffic
                        |
                        |
                 Single External IP
                        |
                        |
                 Ingress Controller
                        |
                  host-ingress
                   /        \
                  /          \
       api.company.com    admin.company.com
               |                  |
               |                  |
          api-service        admin-service
               |                  |
               |                  |
           api-app             admin-app
               |                  |
           nginx:alpine       httpd:alpine
```

---

## 8. Important Kubernetes Concepts

| Concept | Explanation |
|---|---|
| Deployment | Manages application Pods |
| Service | Provides stable networking for Pods |
| ClusterIP | Exposes service internally within the cluster |
| Ingress | Manages HTTP/HTTPS routing |
| Host-based routing | Routes traffic based on HTTP Host header |
| pathType: Prefix | Matches a URL path and its subpaths |
| Ingress Controller | Implements Ingress routing rules |

### Interview Questions

1. What is Kubernetes Ingress?
2. What is the difference between Ingress and Ingress Controller?
3. Why do we use ClusterIP services behind Ingress?
4. What is host-based routing?
5. What is the difference between host-based and path-based routing?
6. How does an Ingress Controller identify the correct backend?
7. Why do we use the HTTP Host header with curl?
8. Can multiple domains share one external IP address?
9. Does creating an Ingress resource automatically install an Ingress Controller?
10. What happens if the backend Service does not have healthy endpoints?

---

## 9. Cleanup

Remove the lab resources after completion:

```bash
kubectl delete ingress host-ingress
kubectl delete svc api-service admin-service
kubectl delete deployment api-app admin-app
```

Verify cleanup:

```bash
kubectl get all
kubectl get ingress
```

**Lab Status:** Host-Based Ingress Routing – Completed when both curl tests return their expected application responses.