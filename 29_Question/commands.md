# Commands

## 1. Deploy the Deadlocked Baseline

```bash
kubectl apply -f 01-baseline.yaml
```

---

## 2. Verify Namespace

```bash
kubectl get ns subpath-lab
```

---

## 3. Verify ConfigMap

```bash
kubectl get configmap app-settings -n subpath-lab
```

```bash
kubectl describe configmap app-settings -n subpath-lab
```

Expected:

```text
config.txt: Version 1
```

---

## 4. Verify Deployment

```bash
kubectl get deployment demo-app -n subpath-lab
```

---

## 5. Verify Pod

```bash
kubectl get pods -n subpath-lab
```

---

## 6. Verify Mounted File (Initial)

```bash
kubectl exec -it <pod-name> -n subpath-lab -- cat /etc/app/config.txt
```

Expected:

```text
Version 1
```

---

## 7. Update ConfigMap to Version 2

```bash
kubectl edit configmap app-settings -n subpath-lab
```

Change:

```text
Version 1
```

to

```text
Version 2
```

Or apply an updated ConfigMap manifest through update_cm.yaml

---

## 8. Verify ConfigMap

```bash
kubectl describe configmap app-settings -n subpath-lab
```

Expected:

```text
config.txt: Version 2
```

---

## 9. Observe the subPath Deadlock

```bash
kubectl exec -it <pod-name> -n subpath-lab -- cat /etc/app/config.txt
```

Expected:

```text
Version 1
```

**Explanation:**

The ConfigMap is updated, but the mounted file never changes because it is mounted using **subPath**.

---

## 10. Apply Refactored Deployment

```bash
kubectl apply -f 02-refactor.yaml
```

---

## 11. Verify Rollout

```bash
kubectl rollout status deployment demo-app -n subpath-lab
```

---

## 12. Verify New Pod

```bash
kubectl get pods -n subpath-lab
```

---

## 13. Verify New Mount Location

```bash
kubectl exec -it <new-pod-name> -n subpath-lab -- ls -l /etc/app-config
```

Expected:

```text
config.txt
```

---

## 14. Read Configuration

```bash
kubectl exec -it <new-pod-name> -n subpath-lab -- cat /etc/app-config/config.txt
```

Expected:

```text
Version 2
```

---

## 15. Update ConfigMap to Version 3

```bash
kubectl edit configmap app-settings -n subpath-lab
```

Change:

```text
Version 2
```

to

```text
Version 3
```
through update_cm.yaml
---

## 16. Verify ConfigMap

```bash
kubectl describe configmap app-settings -n subpath-lab
```

Expected:

```text
config.txt: Version 3
```

---

## 17. Observe Live Synchronization

Immediately after updating:

```bash
kubectl exec -it <new-pod-name> -n subpath-lab -- cat /etc/app-config/config.txt
```

Wait up to 60 seconds:

```bash
sleep 60
```

Read again:

```bash
kubectl exec -it <new-pod-name> -n subpath-lab -- cat /etc/app-config/config.txt
```

Expected:

```text
Version 3
```

No Pod restart is required.

---

# Summary

- Created `subpath-lab` namespace.
- Created `app-settings` ConfigMap.
- Mounted the ConfigMap using **subPath**.
- Updated the ConfigMap to **Version 2**.
- Verified the mounted file remained **Version 1** (subPath deadlock).
- Refactored the Deployment to mount the ConfigMap to `/etc/app-config` without `subPath`.
- Updated the ConfigMap to **Version 3**.
- Verified Kubernetes automatically synchronized the mounted file without restarting the Pod.

# Interview Takeaway

- **Using `subPath` disables live ConfigMap updates.**
- `subPath` binds to a specific file (inode), preventing kubelet from updating it.
- Mounting the entire ConfigMap as a volume to a dedicated directory allows kubelet to automatically synchronize updates.
- **Avoid using `subPath` for configuration files that are expected to change at runtime.**