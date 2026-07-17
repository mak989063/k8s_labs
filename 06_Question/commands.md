# Kubernetes Service Lab - Commands Used

## 1. Verify the Namespace

```bash
kubectl get namespace svc-lab
```

## 2. Create the Deployment

```bash
kubectl create deployment web-deploy \
  --image=nginx \
  -n svc-lab
```

## 3. Scale the Deployment to 3 Replicas

```bash
kubectl scale deployment web-deploy \
  --replicas=3 \
  -n svc-lab
```

## 4. Verify the Deployment

```bash
kubectl get deployment web-deploy -n svc-lab
```

## 5. Verify the Pods

```bash
kubectl get pods -n svc-lab
```

View Pod IP addresses and the Nodes where the Pods are running:

```bash
kubectl get pods -n svc-lab -o wide
```

## 6. Check Pod Labels

```bash
kubectl get pods -n svc-lab --show-labels
```

## 7. Expose the Deployment as a ClusterIP Service

```bash
kubectl expose deployment web-deploy \
  --name=web-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP \
  -n svc-lab
```

## 8. Verify the Service

```bash
kubectl get svc web-service -n svc-lab
```

View detailed Service information:

```bash
kubectl describe svc web-service -n svc-lab
```

## 9. Check the Service Selector

```bash
kubectl get svc web-service \
  -n svc-lab \
  -o jsonpath='{.spec.selector}{"\n"}'
```

Compare the Service selector with the Pod labels:

```bash
kubectl get pods -n svc-lab --show-labels
```

The Service selector must match the Pod labels for Kubernetes to identify the backend Pods.

## 10. Verify Service Endpoints

```bash
kubectl get endpoints web-service -n svc-lab
```

Expected result:

```text
NAME          ENDPOINTS
web-service   10.42.0.9:80,10.42.0.10:80,10.42.0.11:80
```

The three endpoint IP addresses should correspond to the three nginx Pod IP addresses.

## 11. Verify Using EndpointSlices

EndpointSlices are the recommended modern Kubernetes API for tracking Service backends.

```bash
kubectl get endpointslices -n svc-lab
```

View the EndpointSlice associated with `web-service`:

```bash
kubectl get endpointslices \
  -n svc-lab \
  -l kubernetes.io/service-name=web-service \
  -o wide
```

## 12. Verify Service-to-Pod Communication

Create a temporary Pod and access the Service using its stable DNS name:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  -n svc-lab \
  -- curl -s http://web-service
```

Check the output:

```bash
kubectl logs curl-test -n svc-lab
```

The nginx welcome page confirms successful communication:

```text
Temporary Pod
      │
      │ http://web-service
      ▼
CoreDNS resolves Service name
      │
      ▼
web-service ClusterIP
      │
      ▼
Service networking selects an Endpoint
      │
      ▼
One of the nginx Pods
```

Delete the temporary test Pod:

```bash
kubectl delete pod curl-test -n svc-lab
```

## Complete Command Sequence

```bash
# Verify Namespace
kubectl get namespace svc-lab

# Create Deployment
kubectl create deployment web-deploy --image=nginx -n svc-lab

# Scale Deployment
kubectl scale deployment web-deploy --replicas=3 -n svc-lab

# Verify Deployment
kubectl get deployment web-deploy -n svc-lab

# Verify Pods and Pod IPs
kubectl get pods -n svc-lab
kubectl get pods -n svc-lab -o wide

# Check Pod Labels
kubectl get pods -n svc-lab --show-labels

# Create ClusterIP Service
kubectl expose deployment web-deploy --name=web-service --port=80 --target-port=80 --type=ClusterIP -n svc-lab

# Verify Service and ClusterIP
kubectl get svc web-service -n svc-lab

# Inspect Service
kubectl describe svc web-service -n svc-lab

# Check Service Selector
kubectl get svc web-service -n svc-lab -o jsonpath='{.spec.selector}{"\n"}'

# Compare Selector with Pod Labels
kubectl get pods -n svc-lab --show-labels

# Verify Endpoints
kubectl get endpoints web-service -n svc-lab

# Verify EndpointSlices
kubectl get endpointslices -n svc-lab -l kubernetes.io/service-name=web-service -o wide

# Test Service Communication
kubectl run curl-test --image=curlimages/curl --restart=Never -n svc-lab -- curl -s http://web-service

# Check Test Output
kubectl logs curl-test -n svc-lab

# Delete Test Pod
kubectl delete pod curl-test -n svc-lab
```

## Key Takeaway

```text
Deployment
    │
    │ Creates and manages 3 Pods
    ▼
Pods with Labels
    │
    │ Service Selector matches Labels
    ▼
Service
    │
    │ Provides stable ClusterIP + DNS Name
    ▼
EndpointSlices
    │
    │ Track current backend Pod IPs
    ▼
Traffic routed to matching Pods
```

> A Kubernetes Service uses label selectors to identify backend Pods. Kubernetes maintains EndpointSlices containing the current IP addresses of matching ready Pods, allowing the Service to provide stable access even when Pods are recreated and their IP addresses change.