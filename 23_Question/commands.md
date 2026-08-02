# Commands - RBAC Role and RoleBinding

# Apply the manifests

kubectl apply -f .

---

# Verify the Role

kubectl get role pod-reader

kubectl describe role pod-reader

---

# Verify the RoleBinding

kubectl get rolebinding pod-reader-binding

kubectl describe rolebinding pod-reader-binding

---

# Verify Allowed Permissions (User: default)

kubectl auth can-i get pods --as=default

kubectl auth can-i list pods --as=default

kubectl auth can-i watch pods --as=default

Expected:

yes
yes
yes

---

# Verify Restricted Permissions

kubectl auth can-i create pods --as=default

kubectl auth can-i delete pods --as=default

Expected:

no
no

---

# List All Permissions for the User (Optional)

kubectl auth can-i --list --as=default

---

# Verify Namespace Resources

kubectl get role

kubectl get rolebinding

kubectl get pods

---

# Summary

✔ Role "pod-reader" created
✔ RoleBinding "pod-reader-binding" created
✔ User "default" can:
    - get pods
    - list pods
    - watch pods
✘ User "default" cannot:
    - create pods
    - delete pods