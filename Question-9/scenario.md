# Scenario:

    Your api-service currently runs with a static number of replicas. However, traffic patterns are unpredictable. If traffic spikes, a single pod becomes overloaded. If traffic drops, you waste money on idle resources.

    To solve this, you need to implement a Horizontal Pod Autoscaler (HPA). The HPA will automatically adjust the number of pods based on CPU utilization.

## Objective:

    Write the Kubernetes manifests to deploy the application with proper resource requests and configure a HorizontalPodAutoscaler to manage its replicas.

## Tasks:

### 1. Deploy the Application:

    Create a Deployment manifest named api-deployment.yaml.
    Name: api-service
    Image: nginx
    Replicas: 1
    Resource Requests: Set the CPU request for the container to 100m.

### 2. Configure the Autoscaler:

    Create an HPA manifest named api-hpa.yaml.
    Name: api-service
    Target: Target the api-service Deployment.
    Target CPU Utilization: 50 (50%)
    Minimum Replicas: 2
    Maximum Replicas: 10

### 3. Verification:
    Apply both manifests.
    Even though your deployment specifies 1 replica, the HPA's minReplicas constraint should immediately trigger a scale-up event.
    Verify that the deployment scales up to at least 2 replicas.

## Expected Outcome:

    A Deployment api-service exists with CPU requests set to 100m.
    An HPA api-service exists.
    The Deployment has automatically scaled to at least 2 replicas to satisfy the HPA's minimum requirement.