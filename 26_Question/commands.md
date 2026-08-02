# Commands - Two-Tier Application with Init Container, NetworkPolicy and Ingress

# 1. Apply all manifests

kubectl apply -f .

---

# 2. Verify Namespace

kubectl get ns k8s-lab

---

# 3. Verify Backend Deployment

kubectl get deployment backend-db -n k8s-lab

kubectl get pods -n k8s-lab -l app=backend

Expected:

backend-db Running

---

# 4. Verify Backend Service

kubectl get svc backend-svc -n k8s-lab

kubectl get endpoints backend-svc -n k8s-lab

Expected:

backend-svc
<POD-IP>:80

---

# 5. Verify Frontend Deployment

kubectl get deployment frontend-app -n k8s-lab

kubectl get pods -n k8s-lab -l app=frontend

Expected:

frontend-app Running

---

# 6. Verify Init Container

kubectl describe pod <frontend-pod-name> -n k8s-lab

Expected:

Init Containers:

wait-for-db

State:
Completed

Exit Code:
0

---

# 7. Verify Init Container Logs

kubectl logs <frontend-pod-name> \
-c wait-for-db \
-n k8s-lab

Expected:

Init container exits successfully after backend-svc becomes reachable.

---

# 8. Verify Frontend Service

kubectl get svc frontend-svc -n k8s-lab

kubectl get endpoints frontend-svc -n k8s-lab

Expected:

frontend-svc
<POD-IP>:80

---

# 9. Verify NetworkPolicy

kubectl get networkpolicy -n k8s-lab

kubectl describe networkpolicy db-access-policy -n k8s-lab

Expected:

Pod Selector:
app=backend

Ingress Allowed From:
app=frontend

Policy Type:
Ingress

---

# 10. Verify Allowed Traffic

kubectl exec -it <frontend-pod-name> \
-n k8s-lab -- \
wget -qO- http://backend-svc

Expected:

<html>...
(or NGINX page)

---

# 11. Verify Blocked Traffic

Create a temporary pod:

kubectl run test-client \
--image=busybox:stable \
--restart=Never \
-n k8s-lab \
-- sh -c "sleep 3600"

Exec into the pod:

kubectl exec -it test-client -n k8s-lab -- sh

Inside the pod:

wget -qO- http://backend-svc

Expected:

Connection timeout
or

Connection refused

Exit:

exit

Delete test pod:

kubectl delete pod test-client -n k8s-lab

---

# 12. Verify Ingress

kubectl get ingress -n k8s-lab

kubectl describe ingress frontend-ingress -n k8s-lab

Expected:

Path:
/

Backend:
frontend-svc:80

Ingress Class:
traefik (or your controller)

---

# 13. Verify Ingress Routing

kubectl get ingress frontend-ingress -n k8s-lab

curl http://<INGRESS-IP>/

or

wget -qO- http://<INGRESS-IP>/

Expected:

Frontend application page
(or NGINX welcome page)

---

# 14. Overall Resource Verification

kubectl get all -n k8s-lab

Expected:

Deployment/backend-db

Deployment/frontend-app

Service/backend-svc

Service/frontend-svc

Ingress/frontend-ingress

Pods Running

---

# Summary

✔ Backend Deployment and Service created

✔ Frontend Deployment and Service created

✔ Init Container waits for backend-svc before starting frontend

✔ NetworkPolicy restricts backend access to frontend Pods only

✔ Ingress routes "/" to frontend-svc

✔ Two-tier application deployed successfully