# Scenario:

Your company has two distinct services: a public-facing API and an internal Admin Dashboard.

The Problem: You want to host both services on the same cluster and expose them via a single external IP address to save costs, but they must be accessed via different domain names.

The Solution: Configure an Ingress Resource with Host-Based Routing. This acts as a Layer 7 virtual host, routing traffic based on the Host header in the HTTP request.

Your Mission:

Deploy two applications and configure a single Ingress to route traffic as follows:

http://api.company.com --> Routes to api-service (Nginx - Returns "Welcome to nginx")
http://admin.company.com --> Routes to admin-service (Apache - Returns "It works!")
Requirements:

## 1. Deploy Applications:

API App: Create a Deployment named api-app using the image nginx:alpine. Expose it as a Service named api-service on Port 80.
Admin App: Create a Deployment named admin-app using the image httpd:alpine. Expose it as a Service named admin-service on Port 80.

## 2. Configure Ingress:

Create an Ingress resource named host-ingress.
Rule 1: Traffic for host api.company.com must go to api-service on Port 80.
Rule 2: Traffic for host admin.company.com must go to admin-service on Port 80.
Environment:

Kubernetes Interface: kubectl is configured.
Target Namespace: default.
Ingress Controller: Pre-installed (Traefik/Nginx).
Tasks
Task 1: Deploy Backends

Deploy the api (Nginx) and admin (Apache) workloads and their corresponding Services.

Task 2: Create Ingress Resource

Create a file named host-ingress.yaml.
Define the spec.rules section to map the two domains to their respective backend services.
Apply the manifest.

Task 3: Verify Routing

Use curl with the Host Header to simulate DNS resolution (since we don't have real DNS records):
curl -H "Host: api.company.com" http://localhost
curl -H "Host: admin.company.com" http://localhost

# Outcome
Implemented Virtual Hosting in Kubernetes.
Consolidated multiple domains behind a Single LoadBalancer.
Mastered Host Header Manipulation for testing and debugging.