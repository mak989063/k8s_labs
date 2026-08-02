# Scenario
    You have deployed two separate microservices: an API service and a Web frontend. Currently, exposing them using standard LoadBalancer Services would require provisioning two separate cloud load balancers, which is cost-inefficient.

    Your task is to implement Layer 7 Load Balancing using an Ingress Resource. You will configure a single entry point that routes traffic to the correct backend service based on the URL path.

## Task

### 1. Deploy the "API" Application

    Create a Deployment named api-deploy.
    Image: nginx
    Replicas: 1
    Service: Expose it as a ClusterIP Service named api-service on port 80.
    
### 2. Deploy the "Web" Application

    Create a Deployment named web-deploy.
    Image: httpd (Apache)
    Replicas: 1
    Service: Expose it as a ClusterIP Service named web-service on port 80.

### 3. Configure Ingress Routing

    Create a manifest named app-ingress.yaml.
    Define an Ingress resource named app-ingress.
    Host Rule: The Ingress must handle traffic for the host app.example.com.
    Path Rules:
    Path /api (Prefix) forwards to api-service on port 80.
    Path /web (Prefix) forwards to web-service on port 80.

### Expected Outcome
    Two backend Services (api-service, web-service) are running.
    An Ingress resource app-ingress is active.
    Traffic to app.example.com/api routes to the API service, and /web routes to the Web service.