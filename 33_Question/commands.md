# Kubernetes RBAC: Namespace Admin & Break-Glass Patterns

## 0. Setup Prerequisites
Ensure the target namespace and required ServiceAccounts exist in the cluster.

```bash
kubectl create namespace team-alpha --dry-run=client -o yaml | kubectl apply -f -
kubectl create serviceaccount team-lead -n team-alpha --dry-run=client -o yaml | kubectl apply -f -
kubectl create serviceaccount on-call-user -n default --dry-run=client -o yaml | kubectl apply -f -
```

---

## Task 1: Implement Namespace Admin
Create a `RoleBinding` named `ns-admin-binding` in `team-alpha` binding the built-in `admin` `ClusterRole` to `team-lead`.

```bash
kubectl create rolebinding ns-admin-binding \
  --clusterrole=admin \
  --serviceaccount=team-alpha:team-lead \
  -n team-alpha
```

---

## Task 2: Define Break-Glass Role
Create a `ClusterRole` named `break-glass-viewer` with global read access (`*` resources/API groups) and pod debug access (`pods/log`, `pods/exec`).

```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: break-glass-viewer
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods/log", "pods/exec"]
  verbs: ["get", "create"]
EOF
```

---

## Task 3: Grant Emergency Access
Create a `ClusterRoleBinding` named `incident-responders` granting `break-glass-viewer` globally to `on-call-user` in the `default` namespace.

```bash
kubectl create clusterrolebinding incident-responders \
  --clusterrole=break-glass-viewer \
  --serviceaccount=default:on-call-user
```

---

## Task 4: Verify Patterns

### 1. Verify `team-lead` Namespace Isolation
```bash
# Expected: yes
kubectl auth can-i create roles \
  --as=system:serviceaccount:team-alpha:team-lead \
  -n team-alpha

# Expected: no
kubectl auth can-i create roles \
  --as=system:serviceaccount:team-alpha:team-lead \
  -n default
```

### 2. Verify `on-call-user` Break-Glass Access
```bash
# Expected: yes (Global read including Secrets in kube-system)
kubectl auth can-i get secrets \
  --as=system:serviceaccount:default:on-call-user \
  -n kube-system

# Expected: yes (Pod logs access)
kubectl auth can-i get pods --subresource=log \
  --as=system:serviceaccount:default:on-call-user \
  -n team-alpha

# Expected: yes (Pod exec access)
kubectl auth can-i create pods --subresource=exec \
  --as=system:serviceaccount:default:on-call-user \
  -n team-alpha

# Expected: no (Ensure destructive actions remain blocked)
kubectl auth can-i delete pods \
  --as=system:serviceaccount:default:on-call-user \
  -n kube-system
```

---

## Cleanup (Optional)
```bash
kubectl delete clusterrolebinding incident-responders
kubectl delete clusterrole break-glass-viewer
kubectl delete rolebinding ns-admin-binding -n team-alpha
kubectl delete serviceaccount on-call-user -n default
kubectl delete namespace team-alpha
```