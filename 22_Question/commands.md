# Commands - Cross Namespace Service Discovery using CoreDNS

## 1. Create the Namespace

```bash
kubectl apply -f production-namespace.yaml
```

Verify:

```bash
kubectl get namespaces
```

Expected:

```text
NAME
default
kube-system
production
```

---

## 2. Deploy the API Application

```bash
kubectl apply -f prod-api-deployment.yaml
```

Verify:

```bash
kubectl get deployment -n production
kubectl get pods -n production
```

Expected:

```text
NAME
prod-api

NAME
prod-api-xxxxx   Running
```

---

## 3. Create the ClusterIP Service

```bash
kubectl apply -f prod-api-service.yaml
```

Verify:

```bash
kubectl get svc -n production
```

Expected:

```text
NAME               TYPE        CLUSTER-IP      PORT(S)
prod-api-service   ClusterIP   10.x.x.x        80/TCP
```

---

## 4. Verify Service Endpoints

```bash
kubectl get endpoints -n production
```

Expected:

```text
NAME               ENDPOINTS
prod-api-service   <pod-ip>:80
```

---

## 5. Deploy the Cross Namespace Client

```bash
kubectl apply -f client-pod.yaml
```

Verify:

```bash
kubectl get pod cross-ns-client
```

Expected:

```text
NAME               READY   STATUS
cross-ns-client    1/1     Running
```

---

## 6. Verify the Pod Command

```bash
kubectl describe pod cross-ns-client
```

Expected command:

```text
sh -c
while true; do
wget -qO- prod-api-service.production.svc.cluster.local;
sleep 5;
done
```

---

## 7. Verify Cross-Namespace DNS Resolution

View the client logs:

```bash
kubectl logs cross-ns-client
```

Expected:

```text
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

This confirms the Pod is successfully reaching:

```text
prod-api-service.production.svc.cluster.local
```

---

## 8. (Optional) Test from Inside the Pod

Open a shell:

```bash
kubectl exec -it cross-ns-client -- sh
```

Inside the Pod:

```sh
wget -qO- prod-api-service.production.svc.cluster.local
```

or

```sh
nslookup prod-api-service.production.svc.cluster.local
```

Exit:

```sh
exit
```

---

# Verification Summary

Verify Namespace:

```bash
kubectl get ns
```

Verify Deployment:

```bash
kubectl get deployment -n production
```

Verify Pods:

```bash
kubectl get pods -n production
kubectl get pod cross-ns-client
```

Verify Service:

```bash
kubectl get svc -n production
```

Verify Endpoints:

```bash
kubectl get endpoints -n production
```

Verify Cross-Namespace Communication:

```bash
kubectl logs cross-ns-client
```

---

# DNS Structure

```text
<ServiceName>.<Namespace>.svc.cluster.local
```

Example:

```text
prod-api-service.production.svc.cluster.local
```

This is the Fully Qualified Domain Name (FQDN) used by CoreDNS for cross-namespace service discovery.