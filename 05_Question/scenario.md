# Scenario
    You have been handed a "Golden Manifest" for a critical production application named gauntlet-pod. However, the manifest is riddled with misconfigurations that prevent it from running.

    The deployment fails in two distinct stages:

    Scheduling Failure: The Pod refuses to be placed on any node.

    Runtime Failure: Once scheduled, the application crashes immediately and repeatedly.

    Your task is to act as the Site Reliability Engineer (SRE). You must apply the manifest, diagnose the errors layer-by-layer using Kubernetes debugging tools, and modify the YAML until the Pod is successfully Running.

## Task
    Working directory: /home/user

### 1. The Scheduling Block (Pending State):

    A manifest named gauntlet.yaml has been generated in your directory. Apply it.

    Observe that the Pod is stuck in the Pending state.

    Diagnose: Use the relevant kubectl command and look at the Events section to find the reason.

    Fix: Edit gauntlet.yaml to reduce the Memory Request to 64Mi and the CPU Request to 100m. Reapply the manifest.

### 2. The CrashLoopBackOff (Runtime Failure):

    Once the resource requests are fixed and you re-apply, the Pod will schedule, but it will quickly enter CrashLoopBackOff.

    Diagnose: Use relevant kubectl command to find the error message.

    Fix: You will see a "not found" error. Edit gauntlet.yaml and look at the command array. Fix the typo in the shell command (change slpeep to sleep) so the container can run successfully.

### 3. Verification:

    Apply the final fixed manifest (or delete and recreate it).

    Verify gauntlet-pod enters the Running state and stays there.

## Expected Outcome
    gauntlet-pod is Running.
    The resource requests are set to 64Mi/100m.
    The container command successfully executes sleep 3600.