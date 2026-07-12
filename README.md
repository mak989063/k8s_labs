# Kubernetes Hands-On Labs

A collection of hands-on Kubernetes labs, YAML manifests, troubleshooting exercises, and practical scenarios created to strengthen core Kubernetes administration, application deployment, networking, and debugging skills.

This repository documents my practical Kubernetes learning journey through scenario-based exercises and command-line labs.

## Topics Covered

- Pods and multi-container Pods
- Shared volumes using `emptyDir`
- Resource requests and limits
- Liveness and readiness probes
- ReplicaSets and Pod adoption
- Deployments and replica management
- Rolling updates and rollout strategies
- Manual pause and resume of Deployments
- Progressive deployment workflows
- Kubernetes Services
- ClusterIP, NodePort, and LoadBalancer Services
- Labels and Service selectors
- Endpoints and EndpointSlices
- Namespace-based resource management
- Kubernetes troubleshooting
- `Pending` Pod diagnosis
- `CrashLoopBackOff` troubleshooting

## Repository Structure

```text
k8s_labs/
│
├── Question-1/
│   ├── manifests
│   ├── scenario.md
│   └── commands.md
│
├── Question-2/
│   ├── manifests
│   ├── scenario.md
│   └── commands.md
│
├── ...
│
├── Question-N/
│   ├── my-deployment.yaml
│   ├── scenario.md
│   └── commands.md
│
├── .gitignore
├── LICENSE
└── README.md
```

Each lab contains some or all of the following:

- `scenario.md` — Lab objective, requirements, tasks, and expected outcome.
- `commands.md` — Commands used to deploy, inspect, troubleshoot, and verify Kubernetes resources.
- YAML manifests — Declarative Kubernetes resource definitions used in the lab.

## Learning Approach

The labs follow a practical workflow:

```text
Understand the Scenario
        ↓
Create Kubernetes Resources
        ↓
Apply the Configuration
        ↓
Inspect Resource State
        ↓
Troubleshoot Failures
        ↓
Fix the Configuration
        ↓
Verify the Expected Outcome
```

The focus is on understanding Kubernetes behavior through hands-on implementation rather than only studying theoretical concepts.

## Tools Used

- Kubernetes
- kubectl
- YAML
- Docker-based Kubernetes lab environments

## Key Concepts Practiced

### Workload Management

Creating and managing Pods, ReplicaSets, and Deployments while understanding desired state, self-healing, scaling, and controller behavior.

### Application Networking

Using Kubernetes Services to provide stable network access to applications and understanding the differences between ClusterIP, NodePort, and LoadBalancer Service types.

### Service Discovery

Understanding how labels, selectors, EndpointSlices, and Kubernetes DNS enable reliable communication between applications.

### Deployment Strategies

Practicing rolling updates, `maxSurge`, `maxUnavailable`, `minReadySeconds`, rollout pause/resume, and controlled progressive deployments.

### Troubleshooting

Diagnosing Kubernetes failures using commands such as:

```bash
kubectl get
kubectl describe
kubectl logs
kubectl logs --previous
kubectl get events
kubectl rollout status
```

## Goal

The goal of this repository is to build strong practical Kubernetes skills through repeatable labs, troubleshooting exercises, and scenario-based implementations relevant to DevOps, Platform Engineering, and Site Reliability Engineering roles.
