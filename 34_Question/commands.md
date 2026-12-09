# Kubernetes Security Hardening: ServiceAccount & Least Privilege RBAC

## 0. Setup Prerequisites
Ensure the `production` namespace exists before creating namespaced resources.

```bash
kubectl create namespace production --dry-run=client -o yaml | kubectl apply -f -
```

---

## Task 1: Create Hardened Service Account
Create `api-service-sa` in the `production` namespace with automatic token mounting explicitly disabled (`automountServiceAccountToken: false`).

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-service-sa
  namespace: production
automountServiceAccountToken: false
EOF
```

---

## Task 2: Define Minimal RBAC
Create a `Role` named `config-reader` allowing only `get` operations on `configmaps`, and bind it to `api-service-sa` using a `RoleBinding` named `api-config-binding`.

```bash
# 1. Create the Role
kubectl create role config-reader \
  --verb=get \
  --resource=configmaps \
  -n production

# 2. Create the RoleBinding
kubectl create rolebinding api-config-binding \
  --role=config-reader \
  --serviceaccount=production:api-service-sa \
  -n production
```

*(Alternative Declarative YAML for Task 2)*
```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: config-reader
  namespace: production
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-config-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: api-service-sa
  namespace: production
roleRef:
  kind: Role
  name: config-reader
  apiGroup: rbac.authorization.k8s.io
EOF
```

---

## Task 3: Update Application
Update the existing `api-deployment` in `production` to run using `api-service-sa`.

```bash
kubectl set serviceaccount deployment/api-deployment api-service-sa -n production
```

---

## Task 4: Verify Security

### 1. Verify Rollout & Pod Identity
```bash
# Confirm the Deployment rollout completed and Pods restarted
kubectl rollout status deployment/api-deployment -n production

# Confirm the running Pod uses api-service-sa
kubectl get pods -n production -l app=api-deployment \
  -o jsonpath='{.items[0].spec.serviceAccountName}{"\n"}'
# Expected: api-service-sa
```

### 2. Verify Token Mounting Is Disabled
```bash
# Confirm the ServiceAccount token directory does not exist inside the container
kubectl exec -n production deployment/api-deployment -- \
  ls /var/run/secrets/kubernetes.io/serviceaccount
# Expected: ls: /var/run/secrets/kubernetes.io/serviceaccount: No such file or directory
```

### 3. Verify Least Privilege RBAC
```bash
# Allowed: get configmaps in production (Expected: yes)
kubectl auth can-i get configmaps \
  --as=system:serviceaccount:production:api-service-sa \
  -n production

# Denied: list configmaps in production (Expected: no)
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:production:api-service-sa \
  -n production

# Denied: get secrets in production (Expected: no)
kubectl auth can-i get secrets \
  --as=system:serviceaccount:production:api-service-sa \
  -n production
```

---

## Cleanup (Optional)
```bash
kubectl delete rolebinding api-config-binding -n production
kubectl delete role config-reader -n production
kubectl delete serviceaccount api-service-sa -n production