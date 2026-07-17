# Commands Used for lab-3

## Create Namespace

```bash
kubectl create namespace replica-set-namespace
```

---

## Verify Namespace

```bash
kubectl get namespaces

# or

kubectl get ns
```

---

## Create the Pod

```bash
kubectl apply -f labeled-pod.yaml
```

---

## Verify the Pod

```bash
kubectl get pods -n replica-set-namespace

kubectl get pods -n replica-set-namespace --show-labels
```

---

## Create the ReplicaSet

```bash
kubectl apply -f replica-set.yaml
```

---

## Verify ReplicaSet

```bash
kubectl get rs -n replica-set-namespace
```

---

## Verify Pods Managed by ReplicaSet

```bash
kubectl get pods -n replica-set-namespace
```

---

## Check ReplicaSet Details

```bash
kubectl describe rs my-app-replicaset -n replica-set-namespace
```

---

## Verify ReplicaSet Adopted the Existing Pod

```bash
kubectl describe pod labeled-pod -n replica-set-namespace
```

Look for:

```text
Controlled By:
ReplicaSet/my-app-replicaset
```

---

## View Pods with Labels

```bash
kubectl get pods -n replica-set-namespace --show-labels
```

---

## View Detailed Pod Information

```bash
kubectl get pods -n replica-set-namespace -o wide
```

---

## Delete the ReplicaSet

```bash
kubectl delete rs my-app-replicaset -n replica-set-namespace
```

---

## Delete the Pod

```bash
kubectl delete pod labeled-pod -n replica-set-namespace
```

---

## Delete the Namespace

```bash
kubectl delete namespace replica-set-namespace
```