# Pod RestartPolicy Lab - Commands Used

## 1. Create the Pod with `restartPolicy: Always`

Apply the manifest:

```bash
kubectl apply -f pod-always.yaml
```

Verify the Pod:

```bash
kubectl get pod pod-always
```

---

## 2. Create the Pod with `restartPolicy: OnFailure`

Apply the manifest:

```bash
kubectl apply -f pod-onfailure.yaml
```

Verify the Pod:

```bash
kubectl get pod pod-onfailure
```

---

## 3. Verify Both Pods

```bash
kubectl get pods
```

Wait approximately **15 seconds** and check again:

```bash
kubectl get pods
```

Or continuously watch the status:

```bash
kubectl get pods -w
```

Press **Ctrl + C** to stop watching.

---

## 4. Inspect Pod Details

Describe the `Always` Pod:

```bash
kubectl describe pod pod-always
```

Describe the `OnFailure` Pod:

```bash
kubectl describe pod pod-onfailure
```

---

## 5. View Container Logs

Current logs:

```bash
kubectl logs pod-always
kubectl logs pod-onfailure
```

Previous logs (after restart):

```bash
kubectl logs pod-always --previous
```

---

## 6. Verify Restart Counts

```bash
kubectl get pods
```

Expected:

```text
pod-always
STATUS: CrashLoopBackOff / Running
RESTARTS: >=1

pod-onfailure
STATUS: Completed (Succeeded)
RESTARTS: 0
```

---

## 7. Delete the Pods (Cleanup)

```bash
kubectl delete pod pod-always pod-onfailure
```

---

# Complete Command Sequence

```bash
# Apply Pods
kubectl apply -f pod-always.yaml
kubectl apply -f pod-onfailure.yaml

# Verify Pods
kubectl get pods

# Watch Pod Status
kubectl get pods -w

# Inspect Pod Details
kubectl describe pod pod-always
kubectl describe pod pod-onfailure

# View Logs
kubectl logs pod-always
kubectl logs pod-always --previous
kubectl logs pod-onfailure

# Verify Restart Count
kubectl get pods

# Cleanup
kubectl delete pod pod-always pod-onfailure
```

---

# Expected Outcome

```text
pod-always

restartPolicy: Always
        │
sleep 5
        │
Exit Code = 0
        │
Container Restarts
        │
Restart Count >= 1


pod-onfailure

restartPolicy: OnFailure
        │
sleep 5
        │
Exit Code = 0
        │
No Restart
        │
Status = Completed (Succeeded)
        │
Restart Count = 0
```

---

## Key Takeaway

- **restartPolicy: Always**
  - Restarts the container regardless of the exit code.
  - Suitable for long-running applications (web servers, APIs, microservices).

- **restartPolicy: OnFailure**
  - Restarts the container **only if it exits with a non-zero exit code**.
  - Suitable for batch jobs and one-time tasks that should stop after successful completion.