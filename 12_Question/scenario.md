# Scenario
    You are deploying a microservice architecture where your frontend web application relies on a backend database. A common race condition occurs during startup: if the web app starts before the database is ready, it crashes and enters a restart loop.

    To prevent this, you will implement the "Init Container Pattern". You will configure the web application Pod to wait patiently until the database service is discoverable before it even attempts to start the main application container.

## Knowledge Byte: 
### What is a "Service"?
    Since we haven't covered Services in depth yet, here is a quick primer: In Kubernetes, Pods come and go, getting new IP addresses each time. A Service provides a stable, permanent address (like a nickname) for a group of Pods.

### Why do we need it here? 
    Your Init Container needs to check if the Database is ready. It does this by looking for the Database's Service Name.
### How to create one? 
    You don't need to write a complex YAML for this yet. We will provide a simple one-line command (kubectl create service…) to create it instantly.

## Task

### 1. Define the Workload:

    Create a Pod named gate-pod.
    Main Container: Use the image nginx (representing the web app). Name it web-app. * Init Container: Add an init container named wait-for-db using the image busybox.

### 2. Configure the Gate Logic:

    The Init Container must prevent the main app from starting until a Service named db-service is resolved. * Command: Configure the Init Container to run a shell script that loops indefinitely until the DNS lookup for db-service.default.svc.cluster.local succeeds.

    Note: You must use the Fully Qualified Domain Name (FQDN) (db-service.default.svc.cluster.local) to ensure the check works reliably in the lab environment.

### 3. Deploy and Observe:

    Apply the Pod manifest.
    Verify that the Pod is stuck in the status Init:0/1 (because the service doesn't exist yet).

### 4. Open the Gate:

    Action: Run the following command to manually create the missing dependency:
    kubectl create service clusterip db-service --tcp=80:80
    Observation: Watch the Pod status. Once the command is run, the Init Container should succeed, and the Pod should transition to Running.

## Expected Outcome
    gate-pod is currently in the Running state.
    A Service named db-service exists in the namespace.