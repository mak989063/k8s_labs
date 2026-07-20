# Commands – Adapter Pattern (Legacy Log → JSON Adapter)

## 1. Create the Pod

```bash
kubectl apply -f adapter-pod.yaml
```

---

## 2. Verify Pod Status

```bash
kubectl get pods
```

Expected:

```text
NAME          READY   STATUS    RESTARTS   AGE
adapter-pod   2/2     Running   0          20s
```

---

## 3. Verify Container Names

```bash
kubectl get pod adapter-pod -o jsonpath='{.spec.containers[*].name}'
```

Expected:

```text
legacy-app adapter
```

---

## 4. Check Legacy Log

```bash
kubectl exec adapter-pod -c legacy-app -- cat /var/log/legacy.log
```

Expected:

```text
[LEGACY] System OK Thu Jul 17 20:15:31 UTC 2026
[LEGACY] System OK Thu Jul 17 20:15:36 UTC 2026
```

---

## 5. Check JSON Log Produced by Adapter

```bash
kubectl exec adapter-pod -c adapter -- cat /var/log/json.log
```

Expected:

```json
{"log":"[LEGACY] System OK Thu Jul 17 20:15:31 UTC 2026"}
{"log":"[LEGACY] System OK Thu Jul 17 20:15:36 UTC 2026"}
```

---

## 6. Watch JSON Log Continuously

```bash
kubectl exec adapter-pod -c adapter -- tail -f /var/log/json.log
```

Press **Ctrl+C** to stop.

---

## 7. View Container Logs

Legacy application:

```bash
kubectl logs adapter-pod -c legacy-app
```

Adapter:

```bash
kubectl logs adapter-pod -c adapter
```

---

## 8. Describe the Pod

```bash
kubectl describe pod adapter-pod
```

---

## 9. Verify Shared Volume

Legacy container:

```bash
kubectl exec adapter-pod -c legacy-app -- ls -l /var/log
```

Adapter container:

```bash
kubectl exec adapter-pod -c adapter -- ls -l /var/log
```

Both containers should see:

- legacy.log
- json.log

---

## 10. Open Interactive Shell

Legacy container:

```bash
kubectl exec -it adapter-pod -c legacy-app -- sh
```

Adapter container:

```bash
kubectl exec -it adapter-pod -c adapter -- sh
```

Exit:

```bash
exit
```

---

## 11. Delete the Pod

```bash
kubectl delete pod adapter-pod
```

---

# Flow Diagram

```
                +----------------------------+
                |        adapter-pod         |
                |                            |
                |  +----------------------+  |
                |  | legacy-app          |  |
                |  | Writes legacy.log   |  |
                |  +----------+----------+  |
                |             |             |
                |        emptyDir Volume    |
                |             |             |
                |  +----------v----------+  |
                |  | adapter             |  |
                |  | Reads legacy.log    |  |
                |  | Converts to JSON    |  |
                |  | Writes json.log     |  |
                |  +---------------------+  |
                +----------------------------+
```

---

# Key Takeaways

- Demonstrates the **Adapter Pattern** in Kubernetes.
- `legacy-app` writes logs in a legacy text format.
- `adapter` converts legacy logs into structured JSON.
- Both containers share an `emptyDir` volume.
- No changes are required in the legacy application.
- The adapter acts as a translation layer between the application and downstream log consumers.
