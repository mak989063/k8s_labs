# Scenario - 2
    You are deploying a web application that takes a few seconds to initialize its database connections before it can serve traffic. Without a readiness check, Kubernetes might mistakenly treat a starting Pod as "Ready" and send user traffic to it, resulting in "502 Bad Gateway" errors.

    To prevent this, you must configure a Readiness Probe. This instructs Kubernetes to check a specific endpoint (like /) and only mark the Pod as "Ready" (1/1) once the application actually responds successfully.

## Task
Working directory: /home/user

### 1. Create the Deployment:

        Create a manifest named web-app-deployment.yaml.

        Define a Deployment named web-app in the default namespace.

        Specifications:

        Replicas: 3

        Image: nginx:latest

        Label: app: web-app

        Readiness Probe Configuration:

        Type: HTTP GET check on path / on port 80.

        Initial Delay: 5 seconds (Wait 5s before first check).

        Period: 5 seconds (Check every 5s thereafter).

        Timeout: 1 second.

        Failure Threshold: 3.

### 2. Apply and Verify:

        Apply the manifest.
        Watch the Pods status. You should see them start as Running but 0/1 Ready.
        After the delay passes and the probe succeeds, they should transition to 1/1 Ready.

## Expected Outcome
    A Deployment web-app exists.
    The Pod spec contains a readinessProbe matching the requirements.
    All 3 replicas eventually reach the Ready state.