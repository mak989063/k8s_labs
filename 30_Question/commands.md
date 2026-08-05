# Commands

## 1. Deploy the Broken Baseline

```bash
kubectl apply -f 01-baseline.yaml
```

---

## 2. Verify Namespace

```bash
kubectl get ns rbac-blindspot
```

---

## 3. Verify Deployment

```bash
kubectl get deployment backend-app -n rbac-blindspot
```

---

## 4. Verify Pod Status

```bash
kubectl get pods -n rbac-blindspot
```

Expected:

```text
CreateContainerConfigError
```

---

## 5. Diagnose the Failure

```bash
kubectl describe pod <pod-name> -n rbac-blindspot
```

Expected Event:

```text
Error: secret "db-creds" not found
```

---

## 6. Verify the Secret Does Not Exist

```bash
kubectl get secret -n rbac-blindspot
```

Expected:

```text
No resources found
```

---

## 7. Apply the Security Patch

```bash
kubectl apply -f 02-security-patch.yaml
```

This creates:

- ServiceAccount `backend-sa`
- Secret `db-creds`
- Updated Deployment using `backend-sa`

---

## 8. Verify ServiceAccount

```bash
kubectl get sa -n rbac-blindspot
```

```bash
kubectl describe sa backend-sa -n rbac-blindspot
```

---

## 9. Verify Secret

```bash
kubectl get secret db-creds -n rbac-blindspot
```

Decode the password:

```bash
kubectl get secret db-creds -n rbac-blindspot \
-o jsonpath='{.data.password}' | base64 --decode
```

Expected:

```text
supersecret
```

---

## 10. Verify Deployment

```bash
kubectl get deployment backend-app -n rbac-blindspot
```

---

## 11. Verify Pod Status

```bash
kubectl get pods -n rbac-blindspot
```

Expected:

```text
Running
```

---

## 12. Verify ServiceAccount Used by the Pod

```bash
kubectl get pod <pod-name> -n rbac-blindspot \
-o jsonpath='{.spec.serviceAccountName}'
```

Expected:

```text
backend-sa
```

---

## 13. Verify Environment Variable

```bash
kubectl exec -it <pod-name> -n rbac-blindspot -- env | grep DB_PASSWORD
```

Expected:

```text
DB_PASSWORD=supersecret
```

---

## 14. Verify Secret Reference

```bash
kubectl describe pod <pod-name> -n rbac-blindspot
```

Check:

- Service Account
- Environment Variables
- Events

---

## 15. Verify Rollout

```bash
kubectl rollout status deployment backend-app -n rbac-blindspot
```

---

# Summary

- Deployed the application without the Secret.
- Observed `CreateContainerConfigError`.
- Created a dedicated ServiceAccount (`backend-sa`).
- Created the missing Secret (`db-creds`).
- Updated the Deployment to use the custom ServiceAccount.
- Verified the Pod reached the **Running** state.
- Verified the Secret was injected successfully.

# Interview Takeaways

### Why did the Pod fail?

```text
CreateContainerConfigError
```

because the referenced Secret did not exist.

---

### Why doesn't the developer need `get secrets` permission?

The application only references the Secret.

The **Kubelet** retrieves the Secret from the API Server on behalf of the Pod.

The application never executes:

```bash
kubectl get secret
```

---

### Best Practice

Never use the **default ServiceAccount** in production.

Create a dedicated ServiceAccount with the minimum RBAC permissions required by the workload.

---

### Useful Commands

Check ServiceAccount:

```bash
kubectl get pod <pod-name> \
-o jsonpath='{.spec.serviceAccountName}'
```

Decode Secret:

```bash
kubectl get secret db-creds \
-o jsonpath='{.data.password}' | base64 --decode
```

Inspect Pod:

```bash
kubectl describe pod <pod-name>
```