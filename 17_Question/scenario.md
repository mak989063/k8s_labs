# Scenario
    You are migrating a legacy application to Kubernetes. This application writes its logs to a local file in a custom, non-standard format (e.g., [LEGACY] <Message>). Your modern logging infrastructure expects logs to be in a structured JSON format.

    Instead of rewriting the legacy application code, you will implement the "Adapter Pattern" using a sidecar container. The sidecar will read the raw log file from a shared volume, transform the logs into JSON, and write them to a new location. This allows the legacy app to run untouched while fitting into your modern ecosystem.

## Task

### 1. Define the Shared Storage:

    Create a Pod named adapter-pod.
    Configure the Pod so that both containers can share files via a volume named logs-vol (type emptyDir).

### 2. The Legacy Application (Main Container):

    Name: legacy-app
    Image: busybox
    Requirement: This container must simulate a running app by appending a log line containing the current date to /var/log/legacy.log every 5 seconds.
    Format: The log line should look like: [LEGACY] System OK <date>.

### 3. The Adapter (Sidecar Container):

    Name: adapter
    Image: busybox
    Requirement: This container must continuously monitor the /var/log/legacy.log file created by the main container.
    Transformation: For every new line written to the legacy log, the sidecar must format it into a JSON object {"log": "<content>"} and append it to a new file named /var/log/json.log.

### 4. Verification:

    Deploy the Pod.
    Verify that /var/log/json.log inside the Pod contains valid JSON entries corresponding to the legacy logs.

## Expected Outcome
    adapter-pod is running with two containers.
    The file /var/log/json.log exists inside the pod and contains logs in the format {"log": "…"}.