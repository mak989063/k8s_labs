## Apply the Manifests

Create the resources:

```bash
kubectl apply -f api-deploy.yaml
kubectl apply -f api-service.yaml

kubectl apply -f web-deploy.yaml
kubectl apply -f web-service.yaml

kubectl apply -f app-ingress.yaml
```

Or apply everything together:

```bash
kubectl apply -f .
```

---

## Verification

### Verify Deployments

```bash
kubectl get deployments
```

Expected:

```text
NAME         READY   UP-TO-DATE   AVAILABLE
api-deploy   1/1     1            1
web-deploy   1/1     1            1
```

---

### Verify Pods

```bash
kubectl get pods --show-labels
```

Expected:

```text
NAME                         READY   STATUS    LABELS
api-deploy-xxxxx             1/1     Running   app=api
web-deploy-xxxxx             1/1     Running   app=web
```

---

### Verify Services

```bash
kubectl get svc
```

Expected:

```text
NAME          TYPE        CLUSTER-IP     PORT(S)
api-service   ClusterIP   10.x.x.x       80/TCP
web-service   ClusterIP   10.x.x.x       80/TCP
```

---

### Verify Service Endpoints

```bash
kubectl get endpoints
```

Expected:

```text
NAME          ENDPOINTS
api-service   <pod-ip>:80
web-service   <pod-ip>:80
```

---

### Verify Ingress

```bash
kubectl get ingress
```

Expected:

```text
NAME          CLASS   HOSTS             ADDRESS
app-ingress           app.example.com
```

---

### Describe the Ingress

```bash
kubectl describe ingress app-ingress
```

Expected:

```text
Host: app.example.com

/api  --> api-service:80
/web  --> web-service:80
```

---

### Test the Routing

```bash
curl -H "Host: app.example.com" http://<INGRESS-IP>/api
```

```bash
curl -H "Host: app.example.com" http://<INGRESS-IP>/web
```

> **Note:** Since the backend uses the default **nginx** image, requests to `/api` and `/web` may return **404 Not Found**. This is expected because NGINX only serves content from `/` by default. The Ingress is still routing traffic correctly to the respective backend services.