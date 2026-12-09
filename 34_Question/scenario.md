
# Scenario:

A security audit revealed that your api-service application in production is running with the default Service Account. Worse, it automatically mounts an API token that it doesn't need. The Risk: If an attacker compromises the pod, they can steal this token and use it to query the Kubernetes API Server to discover other internal resources or launch further attacks.

Your Mission:

Harden the application identity by implementing Least Privilege and Disabling Token Mounting.

# Requirements:

1. Dedicated Identity: Create a Service Account named api-service-sa in the production namespace.

2. Hardening (Crucial): Explicitly disable the automatic mounting of the Service Account token (automountServiceAccountToken: false) for this identity. The application does not need to talk to the Kubernetes API.

3. Minimal Permissions: Create a Role named config-reader that only allows get operations on configmaps. Bind it to the new Service Account.

4. Deployment Update: Update the existing deployment named api-deployment to use this new, hardened Service Account.

# Environment:

Kubernetes Interface: kubectl is configured.
Target Namespace: production.
Target Deployment: api-deployment.

# Tasks
## Task 1: Create Hardened Service Account

Create api-service-sa in production.
Set automountServiceAccountToken: false in the manifest.

## Task 2: Define Minimal RBAC

Create a Role named config-reader allowing only get on configmaps.
Create a RoleBinding named api-config-binding to link the Role to api-service-sa.

## Task 3: Update Application

Modify the existing api-deployment to use serviceAccountName: api-service-sa.

## Task 4: Verify Security

Verify the Pods have restarted.
Security Check: Confirm that the Service Account token is NOT mounted inside the new pods.

# Outcome
Eliminated the Default Service Account risk.
Prevented Credential Theft by disabling token auto-mounting.
Enforced Least Privilege access for application workloads.