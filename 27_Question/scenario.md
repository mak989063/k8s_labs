# Scenario:

    You are managing a legacy microservice. The application relies heavily on environment variables for its configuration. A developer asks you to urgently change the application's logging verbosity from INFO to DEBUG to troubleshoot a live production issue.

    You correctly identify that the application reads this value from a Kubernetes ConfigMap. You update the ConfigMap in the cluster and tell the developer the change is live. However, the developer reports that the application is still logging at the INFO level.

    You have fallen into the Environment Variable Trap: Kubernetes injects environment variables only once, during the container startup sequence. Modifying the ConfigMap after the pod is running does absolutely nothing to the active process memory.

    Your Mission:

    Deploy the baseline configuration and the application. Update the ConfigMap to the new log level, observe the silent failure, and execute a zero-downtime deployment restart to force the running pods to ingest the new configuration.


# Tasks

## Task 1: 
Deploy the Baseline. Create a namespace named cm-secret-lab. Inside it, deploy a ConfigMap named app-config with the key log_level set to "INFO".

## Task 2: 
Deploy the Application. Deploy a Deployment named demo-env-app with pod template label app=demo-env. It must run the busybox image (using a sleep command to keep it alive) and inject the LOG_LEVEL environment variable by referencing the app-config ConfigMap.

## Task 3: 
The Trap (Update the ConfigMap). The developer requests the logs be changed to DEBUG. Update your app-config ConfigMap so that log_level is set to "DEBUG". Apply the change.

## Task 4: 
The Rescue (Force Synchronization). If you check the active Pod's environment right now, it will still say INFO. You must execute a command to trigger a zero-downtime rolling restart of the demo-env-app Deployment, forcing Kubernetes to spawn new pods that will ingest the DEBUG value.

## File-wise Requirements
### 01-baseline.yaml

    Create the cm-secret-lab Namespace.
    Create the app-config ConfigMap (log_level: "INFO").
    Create the demo-env-app Deployment.
    Image: busybox, Command: ["/bin/sh", "-c", "while true; do sleep 3600; done"]
    Map the environment variable LOG_LEVEL

### 02-update.yaml

    Define the exact same app-config ConfigMap, but change the value to log_level: "DEBUG".

## Expected Outcome:

The ConfigMap is successfully updated in the cluster.
A rollout restart is triggered on the Deployment.
The newly spawned Pods correctly display LOG_LEVEL=DEBUG when their internal environment variables are inspected.