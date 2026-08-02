# Description
## Scenario:

    Your organization uses a CI/CD pipeline to deploy applications to the production namespace. The Incident: Last month, a compromised CI/CD credential was used to delete the entire production database and steal API keys. The Fix: You must implement a Least Privilege security model for the pipeline.

    Your Mission:

    Create a secure identity for the CI/CD system that can Deploy and Update applications but is strictly forbidden from Deleting them or accessing Secrets.

## Requirements:

## 1. Identity: 
    Create a ServiceAccount named cicd-main in the production namespace.

### 2. Permissions (ClusterRole): Create a ClusterRole named cicd-deployer with the following rules:

    Allowed Resources: deployments, services, configmaps (API groups: apps, "").

    Allowed Verbs: get, list, create, update, patch.

    Forbidden Verbs: delete.

    Forbidden Resources: secrets, roles, rolebindings.

### 3. Scope (RoleBinding): 
    Bind this ClusterRole to the cicd-main ServiceAccount only within the production namespace. Name the binding cicd-production-binding.

### 4: Verify Security

    Use kubectl auth can-i to verify:

    Can cicd-main create deployments? (Should be yes)

    Can cicd-main delete deployments? (Should be no)

    Can cicd-main read secrets? (Should be no)

## Outcome
    Implemented Least Privilege for automated systems.
    Secured critical infrastructure against Accidental Deletion.
    Prevented Secret Exfiltration via CI/CD pipelines.