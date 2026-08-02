# Commands - Least Privilege RBAC for CI/CD ServiceAccount

# 1. Apply all manifests

kubectl apply -f .

---

# 2. Verify the ServiceAccount

kubectl get serviceaccount -n production

kubectl describe serviceaccount cicd-main -n production

---

# 3. Verify the ClusterRole

kubectl get clusterrole cicd-deployer

kubectl describe clusterrole cicd-deployer

---

# 4. Verify the RoleBinding

kubectl get rolebinding -n production

kubectl describe rolebinding cicd-production-binding -n production

---

# 5. Verify Allowed Permissions

# Can create deployments?

kubectl auth can-i create deployments \
--as=system:serviceaccount:production:cicd-main \
-n production

# Can list deployments?

kubectl auth can-i list deployments \
--as=system:serviceaccount:production:cicd-main \
-n production

# Can update deployments?

kubectl auth can-i update deployments \
--as=system:serviceaccount:production:cicd-main \
-n production

# Can patch deployments?

kubectl auth can-i patch deployments \
--as=system:serviceaccount:production:cicd-main \
-n production

Expected:

yes
yes
yes
yes

---

# 6. Verify Restricted Permissions

# Cannot delete deployments

kubectl auth can-i delete deployments \
--as=system:serviceaccount:production:cicd-main \
-n production

# Cannot access Secrets

kubectl auth can-i get secrets \
--as=system:serviceaccount:production:cicd-main \
-n production

# Cannot create Roles

kubectl auth can-i create roles \
--as=system:serviceaccount:production:cicd-main \
-n production

# Cannot create RoleBindings

kubectl auth can-i create rolebindings \
--as=system:serviceaccount:production:cicd-main \
-n production

Expected:

no
no
no
no

---

# 7. List All Effective Permissions (Optional)

kubectl auth can-i --list \
--as=system:serviceaccount:production:cicd-main \
-n production

---

# Summary

✔ ServiceAccount "cicd-main" created
✔ ClusterRole "cicd-deployer" created
✔ RoleBinding "cicd-production-binding" created

Allowed:
- get deployments
- list deployments
- create deployments
- update deployments
- patch deployments
- get/list/create/update/patch services
- get/list/create/update/patch configmaps

Restricted:
- delete deployments
- get/list/create/update/delete secrets
- create/update/delete roles
- create/update/delete rolebindings