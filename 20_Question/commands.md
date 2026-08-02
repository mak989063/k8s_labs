# Commands - Rolling Update Gridlock & Recovery

## 1. Create the Deployment

```bash
kubectl apply -f ai-deployment.yaml
```

---

## 2. Verify the Deployment

```bash
kubectl get deployment ai-processor
```

```bash
kubectl get pods -l app=ai-processor
```

Expected:

```text
NAME                           READY   STATUS
ai-processor-xxxxx             1/1     Running
ai-processor-yyyyy             1/1     Running
ai-processor-zzzzz             1/1     Running
```

---

## 3. Verify Rolling Update Strategy

```bash
kubectl describe deployment ai-processor
```

Expected:

```text
StrategyType:           RollingUpdate
RollingUpdateStrategy:  0 max unavailable, 2 max surge
```

---

## 4. Trigger the Rolling Update

Update the image from **nginx:1.20** to **nginx:1.21**.

```bash
kubectl set image deployment/ai-processor nginx=nginx:1.21
```

---

## 5. Watch the Rollout

```bash
kubectl rollout status deployment/ai-processor
```

or

```bash
kubectl get pods -w
```

Depending on available cluster resources, the rollout may stall.

---

## 6. Diagnose the Deployment

```bash
kubectl describe deployment ai-processor
```

Check the **Events** section for scheduling/resource errors.

---

## 7. Fix the Deployment Strategy

Allow Kubernetes to terminate one old Pod during the rollout.

```bash
kubectl patch deployment ai-processor \
-p '{"spec":{"strategy":{"rollingUpdate":{"maxUnavailable":1,"maxSurge":2}}}}'
```

---

## 8. Verify the Strategy

```bash
kubectl describe deployment ai-processor
```

Expected:

```text
StrategyType:           RollingUpdate
RollingUpdateStrategy:  1 max unavailable, 2 max surge
```

---

## 9. Wait for Rollout Completion

```bash
kubectl rollout status deployment/ai-processor
```

Expected:

```text
deployment "ai-processor" successfully rolled out
```

---

## 10. Verify Image Version

```bash
kubectl get deployment ai-processor -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Expected:

```text
nginx:1.21
```

---

## 11. Verify All Pods

```bash
kubectl get pods -l app=ai-processor
```

Expected:

```text
NAME                           READY   STATUS
ai-processor-xxxxx             1/1     Running
ai-processor-yyyyy             1/1     Running
ai-processor-zzzzz             1/1     Running
```

---

## 12. Verify Pod Images

```bash
kubectl get pods -l app=ai-processor \
-o jsonpath='{range .items[*]}{.metadata.name}{" -> "}{.spec.containers[0].image}{"\n"}{end}'
```

Expected:

```text
ai-processor-xxxxx -> nginx:1.21
ai-processor-yyyyy -> nginx:1.21
ai-processor-zzzzz -> nginx:1.21
```

---

# Summary

- Created Deployment with **3 replicas**
- Configured RollingUpdate:
  - **maxUnavailable = 0**
  - **maxSurge = 2**
- Updated image using **kubectl set image**
- Diagnosed rollout using **kubectl describe**
- Fixed deployment by changing **maxUnavailable** to **1**
- Verified all Pods are running **nginx:1.21**