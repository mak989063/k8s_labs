# Question 14 - Default Deny Ingress Network Policy

## Objective

Create a secure namespace and implement a **Default Deny Ingress** Network Policy that blocks all incoming traffic to every Pod in the namespace. This establishes a **Zero Trust** baseline where communication is denied unless explicitly allowed by another Network Policy.

---

# 1. Create the Namespace

```bash
kubectl create namespace secure-project
```

Verify:

```bash
kubectl get namespaces
```

Expected:

```text
NAME              STATUS   AGE
secure-project    Active
```

---

# 2. Deploy Sample Pods (Optional for Testing)

```bash
kubectl run nginx \
  --image=nginx \
  -n secure-project
```

```bash
kubectl run busybox \
  --image=busybox \
  -n secure-project \
  --restart=Never \
  -- sleep 3600
```

Verify:

```bash
kubectl get pods -n secure-project
```

Expected:

```text
NAME      READY   STATUS
nginx     1/1     Running
busybox   1/1     Running
```

---

# 3. Apply the Default Deny Network Policy

```bash
kubectl apply -f lockdown.yaml
```

---

# 4. Verify the Network Policy

```bash
kubectl get networkpolicy -n secure-project
```

Expected:

```text
NAME             POD-SELECTOR
default-deny     <none>
```

> **Note:** `<none>` indicates an empty `podSelector`, which matches **all Pods** in the namespace.

---

# 5. Describe the Network Policy

```bash
kubectl describe networkpolicy default-deny -n secure-project
```

Verify:

- Policy Name: **default-deny**
- Namespace: **secure-project**
- Pod Selector: **<none> (all Pods)**
- Policy Type: **Ingress**
- No allowed ingress sources

---

# 6. View the Complete YAML

```bash
kubectl get networkpolicy default-deny -n secure-project -o yaml
```

---

# 7. Verify Connectivity is Blocked

Open a shell inside the BusyBox pod:

```bash
kubectl exec -it busybox -n secure-project -- sh
```

Attempt to connect to the nginx Pod:

```bash
wget -qO- http://nginx
```

or

```bash
nc -zv nginx 80
```

Expected:

```text
Connection timed out
```

or

```text
Connection refused
```

Exit:

```bash
exit
```

---

# 8. Verify Existing Network Policies

```bash
kubectl get networkpolicy -n secure-project
```

---

# 9. Delete the Network Policy (Cleanup)

```bash
kubectl delete -f lockdown.yaml
```

or

```bash
kubectl delete networkpolicy default-deny -n secure-project
```

---

# 10. Delete the Resources

```bash
kubectl delete pod nginx busybox -n secure-project
```

Delete the namespace:

```bash
kubectl delete namespace secure-project
```

---

# Complete Command Sequence

```bash
kubectl create namespace secure-project

kubectl run nginx --image=nginx -n secure-project

kubectl run busybox --image=busybox -n secure-project --restart=Never -- sleep 3600

kubectl get pods -n secure-project

kubectl apply -f lockdown.yaml

kubectl get networkpolicy -n secure-project

kubectl describe networkpolicy default-deny -n secure-project

kubectl get networkpolicy default-deny -n secure-project -o yaml

kubectl exec -it busybox -n secure-project -- sh

wget -qO- http://nginx

# or

nc -zv nginx 80

exit

kubectl delete networkpolicy default-deny -n secure-project

kubectl delete pod nginx busybox -n secure-project

kubectl delete namespace secure-project
```

---

# Expected Flow

```text
Create Namespace
        │
        ▼
Deploy Pods
        │
        ▼
Apply default-deny Network Policy
        │
        ▼
Policy Selects All Pods
(podSelector: {})
        │
        ▼
No Ingress Rules
        │
        ▼
All Incoming Traffic Blocked
        │
        ▼
Only Future Explicit Allow Policies
Can Permit Traffic
```

---

# Key Takeaways

- An empty `podSelector: {}` matches **all Pods** in the namespace.
- A Network Policy with `policyTypes: [Ingress]` and **no ingress rules** creates a **Default Deny Ingress** policy.
- This is the recommended **Zero Trust baseline** for Kubernetes namespaces.
- Additional Network Policies can later be created to allow only the required traffic between Pods.
- Default Deny policies help prevent unauthorized access and lateral movement within the cluster.