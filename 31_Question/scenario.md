# Scenario:

    You are managing a data platform. Every night, a massive Extract, Transform, Load (ETL) batch script processes customer reports. To execute this, you need a scheduled workload.

    During the job execution, the application requires a temporary scratch space to write intermediate log files before finalizing the report. Additionally, your cluster administrator has noticed severe API server slowdowns caused by "Etcd Bloat"—thousands of old, completed Jobs are piling up in the cluster database. You must configure this new job to automatically self-destruct shortly after it finishes.

    Your Mission:

    Deploy a CronJob that executes on a schedule, uses an emptyDir volume for temporary file writing, and utilizes the modern TTL feature to clean up after itself.

# Requirements:

## 1. Infrastructure Preparation:

    Perform all work in the k8s-lab namespace.

## 2. The CronJob Definition:

    Create a CronJob named etl-job.
    Set the schedule to run every minute. Note: We use every minute for lab testing purposes so you don't have to wait 24 hours to see it run!)

## 3. The Job Template (Etcd Bloat Prevention):

    Inside the Job template specification, configure ttlSecondsAfterFinished: 60. This ensures the Job and its Pods are deleted 10 seconds after completion.

## 4. The Pod Template (Workload & Volumes):

    Volume: Define an emptyDir volume named scratch-space.
    Container Name: etl-worker
    Image: busybox:stable
    Command: ["/bin/sh", "-c", "echo 'Processing ETL data…' > /data/report.log && sleep 10 && echo 'Success!'"]
    Volume Mount: Mount scratch-space to /data.
    Restart Policy: Ensure the Pod restart policy is set to Never or OnFailure. (Batch jobs cannot use the default Always policy).

# Outcome
Mastered CronJobs as the native Kubernetes scheduler for recurring batch workloads.
Implemented emptyDir volumes to provide fast, ephemeral scratch space for data processing.
Resolved a major production pitfall (Etcd Bloat) by enforcing automated resource cleanup using ttlSecondsAfterFinished.