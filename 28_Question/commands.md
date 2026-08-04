# Commands

## 1. Deploy the Corrupted Baseline

```bash
kubectl apply -f 01-corrupted-baseline.yaml
```

---

## 2. Verify Namespace

```bash
kubectl get ns base64-lab
```

---

## 3. Verify Secret

```bash
kubectl get secret db-credentials -n base64-lab
```

```bash
kubectl describe secret db-credentials -n base64-lab
```

---

## 4. Verify Deployment

```bash
kubectl get deployment db-client -n base64-lab
```

---

## 5. Verify Pod Status

```bash
kubectl get pods -n base64-lab
```

Expected:

```text
CrashLoopBackOff
```

> If you encounter `CreateContainerConfigError`, inspect the Events section to identify issues such as missing Secret keys.

---

## 6. Diagnose Pod Failure

```bash
kubectl describe pod <pod-name> -n base64-lab
```

Check the **Events** section.

View container logs:

```bash
kubectl logs <pod-name> -n base64-lab
```

Expected:

```text
Authentication Failed
```

---

## 7. Diagnose the Corrupted Secret

View the Base64 value:

```bash
kubectl get secret db-credentials -n base64-lab \
-o jsonpath='{.data.DB_PASS}'
```

Decode it:

```bash
kubectl get secret db-credentials -n base64-lab \
-o jsonpath='{.data.DB_PASS}' | base64 --decode
```

Display hidden characters:

```bash
kubectl get secret db-credentials -n base64-lab \
-o jsonpath='{.data.DB_PASS}' | base64 --decode | cat -A
```

Expected:

```text
admin123$
```

The `$` indicates a trailing newline.

---

## 8. Generate Clean Base64 String

```bash
echo -n "admin123" | base64
```

Expected:

```text
YWRtaW4xMjM=
```

---

## 9. Apply Sanitized Secret

```bash
kubectl apply -f 02-sanitized-secret.yaml
```

---

## 10. Verify Updated Secret

```bash
kubectl get secret db-credentials -n base64-lab \
-o jsonpath='{.data.DB_PASS}' | base64 --decode | cat -A
```

Expected:

```text
admin123
```

---

## 11. Restart Deployment

```bash
kubectl rollout restart deployment db-client -n base64-lab
```

---

## 12. Verify Rollout

```bash
kubectl rollout status deployment db-client -n base64-lab
```

---

## 13. Verify New Pod

```bash
kubectl get pods -n base64-lab
```

Expected:

```text
Running
```

---

## 14. Verify Environment Variables

```bash
kubectl exec -it <pod-name> -n base64-lab -- env | grep DB_
```

Expected:

```text
DB_USER=admin
DB_PASS=admin123
```

---

## 15. Verify Application Logs

```bash
kubectl logs <pod-name> -n base64-lab
```

Expected:

```text
Connected!
```

---

# Summary

- Created `base64-lab` namespace.
- Created a Secret containing a corrupted Base64-encoded password.
- Deployed the `db-client` application.
- Diagnosed the hidden newline by decoding the Secret.
- Generated a clean Base64 string using `echo -n`.
- Updated the Secret.
- Restarted the Deployment.
- Verified the application started successfully.

# Interview Takeaway

- `echo "admin123"` adds a newline (`\n`) before Base64 encoding.
- `echo -n "admin123"` does **not** append a newline.
- Hidden newline characters in Secrets can cause authentication failures that are difficult to diagnose.