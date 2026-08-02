# Scenario:

    You are architecting a classic two-tier application: a Frontend Web Server and a Backend Database.

    The Frontend crashes if it tries to start before the Database is fully initialized and accepting connections.
    The Security team mandates a "Zero-Trust" policy: absolutely no pod in the cluster is allowed to communicate with the Database except the Frontend web pods.
    Finally, the Frontend must be exposed to external traffic via an Ingress controller.
    Your Mission:

    You must deploy the backend and frontend, enforce the startup sequence using an Init Container, lock down the backend using a strict NetworkPolicy, and expose the frontend via an Ingress resource.

# Requirements:

## 1. Infrastructure Preparation:
Perform all work in the k8s-lab namespace.

## 2. The Backend (Mock DB):
Deploy a Deployment named backend-db with the label app: backend. (Use the nginx:stable image on port 80 to act as our mock database answering HTTP pings).
Expose it internally with a Service named backend-svc on port 80.

## 3. The Frontend & Init Container:
Deploy a Deployment named frontend-app with the label app: frontend.
Init Container: Name it wait-for-db. Use the busybox:stable image. It must run a loop checking the backend service until it gets a successful HTTP response (e.g., wget -q -O- http://backend-svc).
Main Container: Name it web. Use the nginx:stable image on port 80.
Expose it internally with a Service named frontend-svc on port 80.

## 4. Zero-Trust Security (NetworkPolicy):
Create a NetworkPolicy named db-access-policy.
It must target the backend pods (app: backend).
It must explicitly allow Ingress traffic ONLY from pods bearing the label app: frontend. (By default, selecting a pod in a NetworkPolicy drops all other unapproved traffic).

## 5. External Routing (Ingress):
Create an Ingress named frontend-ingress.
Configure it to route all HTTP traffic (/ prefix) to your frontend-svc on port 80.

# Outcome
Mastered Init Containers to poll internal DNS and prevent race conditions between microservices.
Implemented Network Policies to establish microsegmentation and block unauthorized lateral cluster traffic.
Configured Ingress resources for Layer 7 external traffic routing.