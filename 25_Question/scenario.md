# Scenario:

You are deploying a frontend web application for your company. However, the static HTML assets are not baked into the Nginx Docker image. Before the web server starts, the application must dynamically generate or fetch its content. If the web server starts before the content is ready, users will receive a 404 error.

Your Mission:

You must deploy a Kubernetes Deployment that uses an Init Container as a "Site Prep Crew." The Init Container will write a specific HTML payload to a shared temporary volume. Only after the Init Container successfully exits should the main Nginx container start, mounting that exact same volume to serve the web page.

# Requirements:

## 1. Namespace Preparation:

All resources must be created in the k8s-lab namespace.

## 2. Deployment Configuration:

Create a Deployment named web-app-deploy with 1 replica.
Volume: Define an emptyDir volume named shared-data at the Pod level.

## 3. The Init Container (The Fetcher):

Add an initContainers block to the Pod spec.
Name: content-fetcher
Image: busybox:stable
Volume Mount: Mount shared-data to /app-data.
Command: Execute a shell command that writes an HTML file: sh -c 'echo "<h1>Welcome to the Interview Lab</h1>" > /app-data/index.html'

## 4. The Main Container (The Web Server):

Add a containers block for the main application.
Name: nginx-web
Image: nginx:stable
Volume Mount: Mount shared-data to /usr/share/nginx/html (the default Nginx web root).
Port: Expose container port 80.
NOTE: Sudo Password if needed-user@123!

# Outcome
Mastered Init Containers to enforce strict startup sequencing and handle prerequisites.
Implemented Shared Volumes (emptyDir) to pass state seamlessly between different containers within the same Pod lifecycle.
Escalated basic Pod concepts to production-grade Deployments.