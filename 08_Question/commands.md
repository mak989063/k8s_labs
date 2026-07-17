# Manual Canary Deployment Lab - Commands Used

## 1. Apply the Deployment

```bash
kubectl apply -f progressive-deployment.yaml
```

## 2. Verify the Deployment

```bash
kubectl get deployment auth-api
```

## 3. Wait for the Initial Deployment to Become Ready

```bash
kubectl rollout status deployment/auth-api
```

## 4. Verify the Initial Pods

```bash
kubectl get pods
```

Verify that all Pods are running the initial `nginx:1.20` image:

```bash
kubectl get pods \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'
```

## 5. Verify the Initial ReplicaSet

```bash
kubectl get rs
```

## 6. Trigger the Rolling Update

Update the container image from `nginx:1.20` to `nginx:1.21`.

```bash
kubectl set image deployment/auth-api nginx=nginx:1.21
```

> The container name `nginx` must match the container name defined in `progressive-deployment.yaml`.

## 7. Immediately Pause the Rollout

```bash
kubectl rollout pause deployment/auth-api
```

The update and pause commands should be executed quickly:

```bash
kubectl set image deployment/auth-api nginx=nginx:1.21

kubectl rollout pause deployment/auth-api
```

## 8. Verify the Deployment Is Paused

```bash
kubectl get deployment auth-api \
  -o jsonpath='{.spec.paused}{"\n"}'
```

Expected output:

```text
true
```

## 9. Verify the Mixed Pod State

```bash
kubectl get pods
```

View the image used by each Pod:

```bash
kubectl get pods \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'
```

The expected state is a mixture of:

```text
nginx:1.20
nginx:1.21
```

The exact number of Pods running each version depends on how quickly the rollout was paused.

## 10. Verify Multiple ReplicaSets

```bash
kubectl get rs
```

There should be:

```text
Old ReplicaSet
      ↓
Pods running nginx:1.20

New ReplicaSet
      ↓
Pods running nginx:1.21
```

## 11. Inspect Deployment Details

```bash
kubectl describe deployment auth-api
```

Check:

```text
StrategyType: RollingUpdate

RollingUpdateStrategy:
1 max unavailable
1 max surge

MinReadySeconds:
10
```

## 12. Verify minReadySeconds

```bash
kubectl get deployment auth-api \
  -o jsonpath='{.spec.minReadySeconds}{"\n"}'
```

Expected output:

```text
10
```

## 13. Verify the Current Deployment Image

```bash
kubectl get deployment auth-api \
  -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
```

Expected output:

```text
nginx:1.21
```

## 14. Final Verification Before Lab Submission

```bash
kubectl get deployment auth-api

kubectl get deployment auth-api \
  -o jsonpath='{.spec.paused}{"\n"}'

kubectl get deployment auth-api \
  -o jsonpath='{.spec.minReadySeconds}{"\n"}'

kubectl get rs

kubectl get pods \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'
```

Expected conditions:

```text
Deployment Name     = auth-api

Replicas            = 10

minReadySeconds     = 10

Deployment Paused   = true

Old ReplicaSet      = nginx:1.20

New ReplicaSet      = nginx:1.21

Multiple Active ReplicaSets Exist
```

## Important

Do **not** execute the following command before submitting the lab for verification:

```bash
kubectl rollout resume deployment/auth-api
```

The verification script expects:

```text
.spec.paused = true
```

Resuming the Deployment will cause the rolling update to continue and may fail the lab verification.

## Optional: Resume the Rollout After Lab Verification

After the lab has been marked successful:

```bash
kubectl rollout resume deployment/auth-api
```

Monitor the rollout:

```bash
kubectl rollout status deployment/auth-api
```

Verify all Pods are running the new image:

```bash
kubectl get pods \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'
```

## Complete Command Sequence

```bash
# Apply Deployment
kubectl apply -f progressive-deployment.yaml

# Verify Deployment
kubectl get deployment auth-api

# Wait for Initial Deployment to Become Ready
kubectl rollout status deployment/auth-api

# Verify Initial Pods
kubectl get pods

# Verify Initial Pod Images
kubectl get pods -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'

# Verify Initial ReplicaSet
kubectl get rs

# Trigger Rolling Update
kubectl set image deployment/auth-api nginx=nginx:1.21

# Immediately Pause Rollout
kubectl rollout pause deployment/auth-api

# Verify Deployment Is Paused
kubectl get deployment auth-api -o jsonpath='{.spec.paused}{"\n"}'

# Verify Mixed Pod Versions
kubectl get pods -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,STATUS:.status.phase'

# Verify Multiple ReplicaSets
kubectl get rs

# Inspect Deployment
kubectl describe deployment auth-api

# Verify minReadySeconds
kubectl get deployment auth-api -o jsonpath='{.spec.minReadySeconds}{"\n"}'

# Verify Current Deployment Template Image
kubectl get deployment auth-api -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'

# IMPORTANT:
# Do NOT resume before lab verification.

# Optional: Resume only after successful lab verification
kubectl rollout resume deployment/auth-api

# Monitor Rollout Completion
kubectl rollout status deployment/auth-api
```

## Key Takeaway

```text
Initial State

auth-api Deployment
        |
        | replicas: 10
        | image: nginx:1.20
        | minReadySeconds: 10
        v

10 x v1 Pods


Trigger Update

nginx:1.20
     |
     | kubectl set image
     v
nginx:1.21


RollingUpdate Begins

Old ReplicaSet                    New ReplicaSet

nginx:1.20                        nginx:1.21
Majority of Pods                  Small number of Pods

             |
             | kubectl rollout pause
             v

        Deployment PAUSED

             |
             v

Human Verification

Logs
Metrics
Application Behavior


After Successful Lab Verification

kubectl rollout resume

             |
             v

Rolling Update Continues
```

> `minReadySeconds: 10` intentionally slows rollout progress by requiring a newly Ready Pod to remain Ready for 10 seconds before Kubernetes considers it Available. This provides time to pause the Deployment while old and new ReplicaSets are both active.