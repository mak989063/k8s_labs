# Scenario:

You are architecting the access model for team-alpha.

1. The Requirement: The team-lead needs full administrative control over their namespace (team-alpha) to manage Roles, Deployments, and ConfigMaps, but must not have any permissions outside that namespace.

2. The Emergency: You also need a "Break-Glass" mechanism for the on-call-engineers group. During a cluster-wide outage, they need read-only access to everything (including Secrets) and the ability to exec/log into pods across all namespaces to debug issues.

Your Mission:

Implement these two distinct security patterns using RBAC.

# Requirements:

## 1. Namespace Admin Pattern:

Identity: ServiceAccount team-lead in team-alpha.
Pattern: Bind the built-in admin ClusterRole to this user using a RoleBinding (not ClusterRoleBinding) within the team-alpha namespace.
Constraint: Verify they cannot access the default namespace.

## 2. Break-Glass Pattern:

Identity: ServiceAccount on-call-user in default.

Role: Create a ClusterRole named break-glass-viewer.

Allow get, list, watch on all resources (*) in all API groups (*).

Allow get, create on pods/log and pods/exec.

Binding: Create a ClusterRoleBinding named incident-responders to grant this globally to on-call-user.

Environment:

Kubernetes Interface: kubectl is configured.
Target Namespace: team-alpha.

## Tasks

### Task 1: Implement Namespace Admin

Create a RoleBinding named ns-admin-binding in team-alpha.
Bind the pre-existing admin ClusterRole to the team-lead ServiceAccount.

### Task 2: Define Break-Glass Role

Create a ClusterRole named break-glass-viewer.
Grant global read access (* resources) and debug access (pods/exec, pods/log).

### Task 3: Grant Emergency Access

Create a ClusterRoleBinding named incident-responders.
Bind the break-glass-viewer role to the on-call-user.

### Task 4: Verify Patterns

Verify team-lead can create Roles in team-alpha but not in default.
Verify on-call-user can read Secrets in kube-system.

# Outcome
Implemented Delegated Administration (Namespace Admin) without granting Cluster Admin.
Established a high-privilege Emergency Access Path (Break-Glass) for incident response.
Mastered the distinction between RoleBinding (Scoped) and ClusterRoleBinding (Global).