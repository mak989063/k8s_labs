# Question 13 - Zero Trust Network Policy

## Objective

Implement a Zero Trust Network Policy that protects the Database by allowing traffic **only** from the authorized API pod on **TCP port 5432**.

---

# 1. Create the Namespace

```bash
kubectl create namespace secure-db
```

Verify:

```bash
kubectl get ns
```

---

# 2. Deploy the API and Database Pods

```bash
kubectl apply -f api-pod.yaml
kubectl apply -f db-pod.yaml
```

Verify:

```bash
kubectl get pods -n secure-db
```

Expected:

```text
NAME    READY   STATUS
api     1/1     Running
db      1/1     Running
```

---

# 3. Verify Pod Labels

```bash
kubectl get pods -n secure-db --show-labels
```

Expected:

```text
api   app=api
db    app=db
```

---

# 4. Apply the Network Policy

```bash
kubectl apply -f db-allow.yaml
```

---

# 5. Verify the Network Policy

```bash
kubectl get networkpolicy -n secure-db
```

Expected:

```text
NAME       POD-SELECTOR
db-guard   app=db
```

---

# 6. Describe the Network Policy

```bash
kubectl describe networkpolicy db-guard -n secure-db
```

Verify:

- Policy Name: **db-guard**
- Namespace: **secure-db**
- Pod Selector: **app=db**
- Policy Type: **Ingress**
- Allowed Pod: **app=api**
- Allowed Port: **TCP 5432**

---

# 7. View the Complete YAML

```bash
kubectl get networkpolicy db-guard -n secure-db -o yaml
```

---

# 8. Verify Connectivity from the API Pod

Open a shell inside the API pod:

```bash
kubectl exec -it api -n secure-db -- sh
```

Test connectivity:

```bash
nc -zv db 5432
```

Expected:

```text
Connection succeeded
```

Exit:

```bash
exit
```

---

# 9. (Optional) Verify Unauthorized Access

Create a temporary pod:

```bash
kubectl run attacker \
  --image=busybox \
  -n secure-db \
  --restart=Never \
  -it -- sh
```

Test access:

```bash
nc -zv db 5432
```

Expected:

```text
Connection timed out
```

Exit:

```bash
exit
```

Delete the test pod:

```bash
kubectl delete pod attacker -n secure-db
```

---

# 10. Delete the Network Policy (Cleanup)

```bash
kubectl delete -f db-allow.yaml
```

or

```bash
kubectl delete networkpolicy db-guard -n secure-db
```

---

# 11. Delete the Resources

```bash
kubectl delete -f api-pod.yaml
kubectl delete -f db-pod.yaml
kubectl delete namespace secure-db
```

---

# Complete Command Sequence

```bash
kubectl create namespace secure-db

kubectl apply -f api-pod.yaml
kubectl apply -f db-pod.yaml

kubectl get pods -n secure-db

kubectl get pods -n secure-db --show-labels

kubectl apply -f db-allow.yaml

kubectl get networkpolicy -n secure-db

kubectl describe networkpolicy db-guard -n secure-db

kubectl get networkpolicy db-guard -n secure-db -o yaml

kubectl exec -it api -n secure-db -- sh

nc -zv db 5432

exit

kubectl run attacker --image=busybox -n secure-db --restart=Never -it -- sh

nc -zv db 5432

exit

kubectl delete pod attacker -n secure-db

kubectl delete networkpolicy db-guard -n secure-db

kubectl delete -f api-pod.yaml
kubectl delete -f db-pod.yaml

kubectl delete namespace secure-db
```

---

# Expected Flow

```text
Default Allow
      │
      ▼
Database Accessible
from Any Pod
      │
      ▼
Apply NetworkPolicy
(db-guard)
      │
      ▼
Ingress Restricted
      │
      ▼
Only Pods
Label: app=api
      │
      ▼
TCP Port 5432
      │
      ▼
Database Protected
(Zero Trust)
```

---

# Key Takeaways

- Kubernetes Network Policies act as a firewall for Pods.
- Once an Ingress Network Policy selects a Pod, all other inbound traffic is denied unless explicitly allowed.
- `podSelector` controls which Pods can communicate.
- `ports` restrict communication to specific protocols and ports.
- Zero Trust networking follows the principle of **deny by default and allow only required traffic**.
- In this lab, only the **API pod (`app=api`)** can connect to the **Database pod (`app=db`)** on **TCP port 5432**.