# Question 15 - Egress Network Policy (Allow Database and DNS)

## Objective

Implement an **Egress Network Policy** that follows the **Principle of Least Privilege** by allowing the API pod to communicate only with:

- The **Database** on **TCP port 5432**
- The **Cluster DNS (CoreDNS)** on **UDP port 53**

All other outbound traffic should be denied.

---

# 1. Create the Namespace

```bash
kubectl create namespace secure-dns
```

Verify:

```bash
kubectl get namespaces
```

Expected:

```text
NAME           STATUS   AGE
secure-dns     Active
```

---

# 2. Label the kube-system Namespace

Label the namespace so it can be selected by the Network Policy.

```bash
kubectl label namespace kube-system name=kube-system
```

If the label already exists, overwrite it:

```bash
kubectl label namespace kube-system name=kube-system --overwrite
```

Verify:

```bash
kubectl get namespace kube-system --show-labels
```

Expected:

```text
NAME          STATUS   LABELS
kube-system   Active   ...,name=kube-system
```

---

# 3. Deploy the API and Database Pods

```bash
kubectl apply -f api-pod.yaml
kubectl apply -f db-pod.yaml
```

Verify:

```bash
kubectl get pods -n secure-dns
```

Expected:

```text
NAME    READY   STATUS
api     1/1     Running
db      1/1     Running
```

---

# 4. Verify Pod Labels

```bash
kubectl get pods -n secure-dns --show-labels
```

Expected:

```text
api   app=api
db    app=db
```

---

# 5. Apply the Egress Network Policy

```bash
kubectl apply -f api-egress.yaml
```

---

# 6. Verify the Network Policy

```bash
kubectl get networkpolicy -n secure-dns
```

Expected:

```text
NAME               POD-SELECTOR
allow-db-and-dns   app=api
```

---

# 7. Describe the Network Policy

```bash
kubectl describe networkpolicy allow-db-and-dns -n secure-dns
```

Verify:

- Policy Name: **allow-db-and-dns**
- Namespace: **secure-dns**
- Pod Selector: **app=api**
- Policy Type: **Egress**
- Rule 1: Database access on **TCP 5432**
- Rule 2: DNS access on **UDP 53**

---

# 8. View the Complete YAML

```bash
kubectl get networkpolicy allow-db-and-dns -n secure-dns -o yaml
```

---

# 9. Test Database Connectivity

Open a shell inside the API pod:

```bash
kubectl exec -it api -n secure-dns -- sh
```

Test database connectivity:

```bash
nc -zv db 5432
```

Expected:

```text
Connection succeeded
```

---

# 10. Test DNS Resolution

Inside the API pod:

```bash
nslookup db
```

or

```bash
nslookup kubernetes.default
```

Expected:

```text
Server:    <CoreDNS IP>

Name:      db
Address:   <Cluster IP>
```

Exit the pod:

```bash
exit
```

---

# 11. Verify Other Outbound Traffic is Blocked (Optional)

Create a temporary BusyBox pod:

```bash
kubectl run tester \
  --image=busybox \
  -n secure-dns \
  --restart=Never \
  -it -- sh
```

Attempt internet access:

```bash
wget google.com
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
kubectl delete pod tester -n secure-dns
```

---

# 12. Delete the Network Policy (Cleanup)

```bash
kubectl delete networkpolicy allow-db-and-dns -n secure-dns
```

or

```bash
kubectl delete -f api-egress.yaml
```

---

# 13. Delete the Resources

```bash
kubectl delete -f api-pod.yaml
kubectl delete -f db-pod.yaml

kubectl delete namespace secure-dns
```

---

# Complete Command Sequence

```bash
kubectl create namespace secure-dns

kubectl label namespace kube-system name=kube-system --overwrite

kubectl apply -f api-pod.yaml
kubectl apply -f db-pod.yaml

kubectl get pods -n secure-dns

kubectl get pods -n secure-dns --show-labels

kubectl apply -f api-egress.yaml

kubectl get networkpolicy -n secure-dns

kubectl describe networkpolicy allow-db-and-dns -n secure-dns

kubectl get networkpolicy allow-db-and-dns -n secure-dns -o yaml

kubectl exec -it api -n secure-dns -- sh

nc -zv db 5432

nslookup db

exit

kubectl delete networkpolicy allow-db-and-dns -n secure-dns

kubectl delete -f api-pod.yaml
kubectl delete -f db-pod.yaml

kubectl delete namespace secure-dns
```

---

# Expected Flow

```text
Create Namespace
        │
        ▼
Label kube-system Namespace
        │
        ▼
Deploy API and Database Pods
        │
        ▼
Apply Egress Network Policy
        │
        ▼
API Pod
        │
        ├────────► Database (TCP 5432) ✓
        │
        ├────────► CoreDNS (UDP 53) ✓
        │
        └────────► Everything Else ✗
```

---

# Key Takeaways

- **Egress Network Policies** control outbound traffic from Pods.
- Without explicitly allowing **DNS (UDP 53)**, applications cannot resolve service names such as `db` or `kubernetes.default`.
- `namespaceSelector` matches namespaces based on **labels**, not namespace names.
- Combining `namespaceSelector` and `podSelector` in the same `to` entry restricts traffic to specific Pods within a specific namespace.
- This policy follows the **Principle of Least Privilege** by allowing only the minimum outbound traffic required for the application to function.
```