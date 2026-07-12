# Scenario
    You are managing a highly critical authentication service. In the past, automated rolling updates have caused outages because the new version contained bugs that health checks didn't catch immediately.

    To prevent this, you want to implement a Manual Canary workflow using standard Kubernetes Deployments. You want the deployment to update a small number of pods and then automatically pause so a human engineer can verify the logs and metrics before proceeding.

# Task
    Working directory: /home/user

## 1. Create the Deployment:

        Create a manifest named progressive-deployment.yaml.
        Name: auth-api.
        Replicas: 10.
        Image: nginx:1.20 (Simulating v1).
        Strategy: RollingUpdate with maxUnavailable: 1 and maxSurge: 1.
        Critical Constraint: Set minReadySeconds to 10. This forces Kubernetes to wait 10 seconds after a pod is Ready before counting it as "Available", giving you a window to pause the rollout.
        Note: We use minReadySeconds: 10 here to intentionally slow down the rollout so you have time to pause it.

## 2. Trigger the Update & Pause:

        Apply the deployment and wait for it to be ready.
        Update the image to nginx:1.21 (Simulating v2).
        Immediately after triggering the update, issue the command to pause the rollout.
        Goal: Catch the deployment in a "mixed" state where some v2 pods are running, but the majority are still v1.

## 3. Submit for Verification:

        IMPORTANT: Do NOT resume the rollout yet. The verification script checks if the deployment is successfully PAUSED.
        Once the lab is marked correct, you can manually resume it to finish the update if you wish.

## Expected Outcome
    A Deployment auth-api exists with minReadySeconds: 10.
    The Deployment spec has .spec.paused set to true.
    There are multiple active ReplicaSets (one for v1, one for v2).