# Kubernetes Service Types Lab - Commands Used

## 1. Verify the Namespace

```bash
kubectl get namespace svc-types-lab
```

## 2. Create the Nginx Deployment

```bash
kubectl create deployment nginx-deploy \
  --image=nginx \
  -n svc-types-lab
```

## 3. Scale the Deployment to 2 Replicas

```bash
kubectl scale deployment nginx-deploy \
  --replicas=2 \
  -n svc-types-lab
```

## 4. Verify the Deployment

```bash
kubectl get deployment nginx-deploy -n svc-types-lab
```

## 5. Verify the Nginx Pods

```bash
kubectl get pods -n svc-types-lab
```

View Pod IP addresses and Node placement:

```bash
kubectl get pods -n svc-types-lab -o wide
```

## 6. Verify Pod Labels

```bash
kubectl get pods -n svc-types-lab --show-labels
```

## 7. Expose the Deployment as a ClusterIP Service

```bash
kubectl expose deployment nginx-deploy \
  --name=nginx-clusterip \
  --type=ClusterIP \
  --port=80 \
  --target-port=80 \
  -n svc-types-lab
```

## 8. Expose the Deployment as a NodePort Service

```bash
kubectl expose deployment nginx-deploy \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  -n svc-types-lab
```

## 9. Expose the Deployment as a LoadBalancer Service

```bash
kubectl expose deployment nginx-deploy \
  --name=nginx-lb \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80 \
  -n svc-types-lab
```

## 10. Verify All Services

```bash
kubectl get svc -n svc-types-lab
```

Expected Service types:

```text
nginx-clusterip   ClusterIP
nginx-nodeport    NodePort
nginx-lb          LoadBalancer
```

In a local or lab cluster without a LoadBalancer implementation, the `EXTERNAL-IP` of `nginx-lb` may remain:

```text
<pending>
```

## 11. Verify Service Endpoints

```bash
kubectl get endpoints -n svc-types-lab
```

Verify each Service individually:

```bash
kubectl get endpoints nginx-clusterip -n svc-types-lab

kubectl get endpoints nginx-nodeport -n svc-types-lab

kubectl get endpoints nginx-lb -n svc-types-lab
```

All three Services should show the same two nginx Pod IP addresses because they select the same backend Pods.

## 12. Verify Using EndpointSlices

EndpointSlices are the recommended modern Kubernetes API for tracking Service backends.

```bash
kubectl get endpointslices -n svc-types-lab
```

View EndpointSlices with backend Pod IP addresses:

```bash
kubectl get endpointslices -n svc-types-lab -o wide
```

## 13. Verify Service Selectors

```bash
kubectl get svc nginx-clusterip \
  -n svc-types-lab \
  -o jsonpath='{.spec.selector}{"\n"}'

kubectl get svc nginx-nodeport \
  -n svc-types-lab \
  -o jsonpath='{.spec.selector}{"\n"}'

kubectl get svc nginx-lb \
  -n svc-types-lab \
  -o jsonpath='{.spec.selector}{"\n"}'
```

Compare the Service selectors with Pod labels:

```bash
kubectl get pods -n svc-types-lab --show-labels
```

## 14. Inspect the Services

```bash
kubectl describe svc nginx-clusterip -n svc-types-lab

kubectl describe svc nginx-nodeport -n svc-types-lab

kubectl describe svc nginx-lb -n svc-types-lab
```

## 15. Verify NodePort Assignment

```bash
kubectl get svc nginx-nodeport -n svc-types-lab
```

Example:

```text
NAME             TYPE       CLUSTER-IP      PORT(S)
nginx-nodeport   NodePort   10.43.166.177   80:30904/TCP
```

Here:

```text
80     = Service port

30904  = NodePort

Access pattern:

NodeIP:30904
```

## Complete Command Sequence

```bash
# Verify Namespace
kubectl get namespace svc-types-lab

# Create Deployment
kubectl create deployment nginx-deploy --image=nginx -n svc-types-lab

# Scale Deployment to 2 Replicas
kubectl scale deployment nginx-deploy --replicas=2 -n svc-types-lab

# Verify Deployment
kubectl get deployment nginx-deploy -n svc-types-lab

# Verify Pods
kubectl get pods -n svc-types-lab

# View Pod IP Addresses and Node Placement
kubectl get pods -n svc-types-lab -o wide

# Check Pod Labels
kubectl get pods -n svc-types-lab --show-labels

# Create ClusterIP Service
kubectl expose deployment nginx-deploy --name=nginx-clusterip --type=ClusterIP --port=80 --target-port=80 -n svc-types-lab

# Create NodePort Service
kubectl expose deployment nginx-deploy --name=nginx-nodeport --type=NodePort --port=80 --target-port=80 -n svc-types-lab

# Create LoadBalancer Service
kubectl expose deployment nginx-deploy --name=nginx-lb --type=LoadBalancer --port=80 --target-port=80 -n svc-types-lab

# Verify All Services
kubectl get svc -n svc-types-lab

# Verify All Endpoints
kubectl get endpoints -n svc-types-lab

# Verify Individual Service Endpoints
kubectl get endpoints nginx-clusterip -n svc-types-lab
kubectl get endpoints nginx-nodeport -n svc-types-lab
kubectl get endpoints nginx-lb -n svc-types-lab

# Verify EndpointSlices
kubectl get endpointslices -n svc-types-lab -o wide

# Check ClusterIP Service Selector
kubectl get svc nginx-clusterip -n svc-types-lab -o jsonpath='{.spec.selector}{"\n"}'

# Check NodePort Service Selector
kubectl get svc nginx-nodeport -n svc-types-lab -o jsonpath='{.spec.selector}{"\n"}'

# Check LoadBalancer Service Selector
kubectl get svc nginx-lb -n svc-types-lab -o jsonpath='{.spec.selector}{"\n"}'

# Compare Service Selectors with Pod Labels
kubectl get pods -n svc-types-lab --show-labels

# Inspect Services
kubectl describe svc nginx-clusterip -n svc-types-lab
kubectl describe svc nginx-nodeport -n svc-types-lab
kubectl describe svc nginx-lb -n svc-types-lab
```

## Key Takeaway

```text
                       nginx-deploy
                            |
                    Maintains 2 Pods
                            |
                   +--------+--------+
                   |                 |
               nginx Pod 1       nginx Pod 2
                   |                 |
                   +--------+--------+
                            ^
                            |
                    Same Pod Labels
                            |
              Same Matching Service Selectors
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v

   nginx-clusterip    nginx-nodeport      nginx-lb

      ClusterIP          NodePort        LoadBalancer

   Internal Access     External via      External Load
                       NodeIP:Port        Balancer
                                         (<pending>
                                          locally)

          |                 |                 |
          +-----------------+-----------------+
                            |
                            v

              Same Backend Pod Endpoints
```

> `ClusterIP`, `NodePort`, and `LoadBalancer` differ mainly in how clients access the application. Because all three Services use selectors matching the same nginx Pods, Kubernetes automatically maintains their EndpointSlices with the same backend Pod IP addresses.