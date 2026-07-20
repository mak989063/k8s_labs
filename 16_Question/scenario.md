# Description
    This lab will help you understand how to create and manage multi-container Pods in Kubernetes. You will deploy a Pod that has two containers:

    An Nginx container serving a simple web application.
    A sidecar logging container that continuously reads the Nginx access logs.
    Both containers will share a common directory using an emptyDir volume, which allows them to write and read log files. You will also practice working with Namespaces, Pod verification, port forwarding, and log inspection.

## Important Note:

    If you are unfamiliar with Kubernetes YAML structure, refer to the official Kubernetes documentation.
    Understanding YAML indentation and structure is critical. Even small formatting errors can cause resource creation to fail.

## Tasks

### 1. Create a Namespace

    Write a YAML file to define a new namespace called assignment-namespace.
    Apply the file and verify that the namespace was created successfully.

### 2. Create a Multi-Container Pod

    Write a YAML file that defines a Pod named web-server-pod inside assignment-namespace.

    The Pod should have two containers:

    nginx-container using the nginx image, exposing port 80, and writing logs into /var/log/nginx.

    log-sidecar using the busybox image, running a command to continuously read (tail) the Nginx access log file.

    Use a shared emptyDir volume named shared-logs mounted at /var/log/nginx in both containers.

    Apply this Pod YAML to create the Pod in the cluster.

### 3. Verify Pod Creation

    Check that the Pod was successfully created in the assignment-namespace.
    Inspect its status to confirm that both containers are running.

### 4. Access the Nginx Application

    Set up port forwarding from your local system to the Nginx container inside the Pod.
    Verify access by making a request (e.g., via browser or curl) to http://localhost:<forwarded-port> and ensure the Nginx welcome page is displayed.

### 5. View Logs from the Log Sidecar

    Retrieve logs from the log-sidecar container inside the Pod.
    Confirm that the logs contain Nginx access log entries, demonstrating that the sidecar is correctly streaming logs from the shared volume.

## Outcome
    By completing this lab, you will:

    Learn how to create and work with Kubernetes Namespaces.
    Understand how to define and deploy multi-container Pods using YAML manifests.
    Gain hands-on experience with shared volumes (emptyDir) for container-to-container communication.
    Practice exposing applications via port forwarding.
    Learn how to collect and analyze logs using a logging sidecar container.
    This exercise reinforces the concept of sidecar design patterns in Kubernetes and helps you understand how different containers in a Pod can collaborate by sharing resources.