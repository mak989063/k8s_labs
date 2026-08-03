# Commands

## 1. Apply the Baseline Resources

```bash
kubectl apply -f 01-baseline.yaml
```

---

## 2. Verify Namespace

```bash
kubectl get ns cm-secret-lab
```

Expected:

```text
cm-secret-lab   Active
```

---

## 3. Verify ConfigMap

```bash
kubectl get configmap app-config -n cm-secret-lab
```

```bash
kubectl describe configmap app-config -n cm-secret-lab
```

Expected:

```text
log_level: INFO
```

---

## 4. Verify Deployment

```bash
kubectl get deployment demo-env-app -n cm-secret-lab
```

Expected:

```text
NAME            READY   UP-TO-DATE   AVAILABLE
demo-env-app    1/1     1            1
```

---

## 5. Verify Pod

```bash
kubectl get pods -n cm-secret-lab
```

---

## 6. Verify Environment Variable (Before ConfigMap Update)

```bash
kubectl exec <pod-name> -n cm-secret-lab -- env | grep LOG_LEVEL
```

Expected:

```text
LOG_LEVEL=INFO
```

---

## 7. Apply Updated ConfigMap

```bash
kubectl apply -f 02-update.yaml
```

---

## 8. Verify Updated ConfigMap

```bash
kubectl describe configmap app-config -n cm-secret-lab
```

Expected:

```text
log_level: DEBUG
```

---

## 9. Verify Running Pod Still Uses Old Environment Variable

```bash
kubectl exec <pod-name> -n cm-secret-lab -- env | grep LOG_LEVEL
```

Expected:

```text
LOG_LEVEL=INFO
```

**Reason:** Environment variables are injected only during container startup.

---

## 10. Trigger Zero-Downtime Rolling Restart

```bash
kubectl rollout restart deployment demo-env-app -n cm-secret-lab
```

---

## 11. Verify Rollout

```bash
kubectl rollout status deployment/demo-env-app -n cm-secret-lab
```

---

## 12. Verify New Pod

```bash
kubectl get pods -n cm-secret-lab
```

---

## 13. Verify Updated Environment Variable

```bash
kubectl exec <new-pod-name> -n cm-secret-lab -- env | grep LOG_LEVEL
```

Expected:

```text
LOG_LEVEL=DEBUG
```

---

## 14. Verify Rollout History (Optional)

```bash
kubectl rollout history deployment demo-env-app -n cm-secret-lab
```

---

## Summary

- Created `cm-secret-lab` namespace.
- Created `app-config` ConfigMap with `log_level=INFO`.
- Deployed `demo-env-app` using ConfigMap as an environment variable.
- Updated ConfigMap to `log_level=DEBUG`.
- Verified the running Pod still showed `LOG_LEVEL=INFO`.
- Performed a rolling restart using `kubectl rollout restart`.
- Verified the newly created Pod loaded `LOG_LEVEL=DEBUG`.