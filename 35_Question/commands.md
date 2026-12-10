# Kubernetes RBAC & Subresources Lab — Commands Walkthrough

## 1. Deploy the Baseline Architecture

Apply the Namespace and CustomResourceDefinition (CRD), then deploy the `my-app` Custom Resource, RBAC manifests, and mock Operator Pod:

```bash
kubectl apply -f /home/user/crd.yaml
kubectl apply -f /home/user/workload.yaml
```

Check the Operator pod status and inspect its logs to observe the `403 Forbidden` errors on the `appconfigs/status` subresource:

```bash
kubectl get pods -n rbac-lab
kubectl logs pod/mock-operator -n rbac-lab --tail=20
```

---

## 2. Diagnose the Current RBAC Role

Inspect the existing `operator-role` in the `rbac-lab` namespace:

```bash
kubectl get role operator-role -n rbac-lab -o yaml
```

* **Root Cause:** `operator-role` grants permissions on `appconfigs`, which only covers the main resource (`/spec`). Because the CRD enables the `status` subresource, Kubernetes treats `appconfigs/status` as a separate API endpoint requiring explicit RBAC rules.

---

## 3. Fix the RBAC Role (Least Privilege)

Update `operator-role` so `appconfigs` is read-only (`get`, `list`, `watch`) and `appconfigs/status` grants write permissions (`get`, `patch`, `update`):

```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: operator-role
  namespace: rbac-lab
rules:
- apiGroups:
  - https://example.com
  resources:
  - appconfigs
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - https://example.com
  resources:
  - appconfigs/status
  verbs:
  - get
  - patch
  - update
EOF
```

---

## 4. Verify the Reconciliation

Confirm the updated Role rules, check the Operator logs for a successful reconciliation cycle, and verify that `my-app` now reports `status.phase: Ready`:

```bash
# 1. Verify the updated Role
kubectl get role operator-role -n rbac-lab -o yaml

# 2. Check Operator logs (403 errors should stop)
kubectl logs pod/mock-operator -n rbac-lab --tail=15

# 3. Verify the Custom Resource status is updated to Ready
kubectl get appconfigs my-app -n rbac-lab -o yaml
kubectl get appconfigs my-app -n rbac-lab -o jsonpath='{.status.phase}{"\n"}'
```