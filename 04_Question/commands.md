# Create Namespace
kubectl create namespace deployment-namespace

# Verify Namespace
kubectl get ns

# Create Deployment
kubectl apply -f deployment.yaml

# Verify Deployment
kubectl get deployments -n deployment-namespace

# Verify ReplicaSet
kubectl get rs -n deployment-namespace

# Verify Pods
kubectl get pods -n deployment-namespace

# Verify Pods with Labels
kubectl get pods -n deployment-namespace --show-labels

# Inspect Deployment
kubectl describe deployment web-app-deployment -n deployment-namespace

# Inspect ReplicaSet
kubectl describe rs -n deployment-namespace

# Inspect Pods
kubectl describe pods -n deployment-namespace

# Cleanup (-Optional-)
kubectl delete deployment web-app-deployment -n deployment-namespace
kubectl delete namespace deployment-namespace
