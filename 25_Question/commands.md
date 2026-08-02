# Commands - Init Container with Shared emptyDir Volume

# 1. Apply the Deployment

kubectl apply -f web-app-deploy.yaml

---

# 2. Verify the Deployment

kubectl get deployment -n k8s-lab

Expected:

NAME                READY   UP-TO-DATE   AVAILABLE
web-app-deploy      1/1     1            1

---

# 3. Verify the Pod

kubectl get pods -n k8s-lab

Expected:

NAME                                  READY   STATUS
web-app-deploy-xxxxxxxxxx-xxxxx        1/1     Running

---

# 4. Verify the Init Container

kubectl describe pod <pod-name> -n k8s-lab

Expected:

Init Containers:
  content-fetcher

State:
  Terminated

Reason:
  Completed

Exit Code:
  0

---

# 5. Verify the Main Container

kubectl describe pod <pod-name> -n k8s-lab

Expected:

Container:
  nginx-web

Image:
  nginx:stable

---

# 6. Verify the Shared Volume

kubectl describe pod <pod-name> -n k8s-lab

Expected:

Volumes:

shared-data
Type: EmptyDir

---

# 7. Verify the Generated HTML File

kubectl exec -it <pod-name> \
-c nginx-web \
-n k8s-lab -- \
cat /usr/share/nginx/html/index.html

Expected:

<h1>Welcome to the Interview Lab</h1>

---

# 8. Verify the File Exists

kubectl exec -it <pod-name> \
-c nginx-web \
-n k8s-lab -- \
ls -l /usr/share/nginx/html

Expected:

index.html

---

# 9. Verify Through NGINX

kubectl port-forward deployment/web-app-deploy 8080:80 -n k8s-lab

Open another terminal:

curl http://localhost:8080

Expected:

<h1>Welcome to the Interview Lab</h1>

---

# 10. Verify Deployment YAML

kubectl get deployment web-app-deploy -n k8s-lab -o yaml

---

# Summary

✔ Deployment "web-app-deploy" created

✔ Namespace: k8s-lab

✔ Init Container "content-fetcher" executed successfully

✔ emptyDir volume "shared-data" shared between Init Container and NGINX

✔ HTML page generated before NGINX started

✔ NGINX serves:

<h1>Welcome to the Interview Lab</h1>