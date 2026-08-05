# Kubernetes Hands-On Labs

A comprehensive collection of hands-on Kubernetes labs, production-style troubleshooting scenarios, and declarative YAML manifests designed to build practical Kubernetes administration and platform engineering skills.

This repository documents my Kubernetes learning journey through scenario-driven exercises covering application deployment, networking, security, configuration management, RBAC, storage, and real-world troubleshooting.

---

## What You'll Find

- 🚀 **50+ Production-inspired Kubernetes Labs**
- 🔧 **Hands-on troubleshooting** for Pods, Deployments, Services, and networking
- 🔐 **RBAC, ServiceAccounts & Kubernetes Security** implementations
- ⚙️ **ConfigMaps, Secrets & Configuration Management**
- 🌐 **Services, Ingress, DNS & Network Policies**
- 📦 **Volumes, Init Containers & Storage** use cases
- 🩺 **Real-world Kubernetes debugging** with `kubectl` and production workflows
- 🎯 **Interview-oriented scenarios** for DevOps, Platform Engineering & SRE professionals

---

# Topics Covered

## Core Workloads

- Pods and Multi-Container Pods
- ReplicaSets and Pod Adoption
- Deployments and Replica Management
- Scaling and Self-Healing
- Rolling Updates and Rollbacks
- Progressive Deployment Strategies
- Pause and Resume Deployments

---

## Configuration Management

- ConfigMaps
- Secrets
- Environment Variable Injection
- Volume-mounted ConfigMaps
- Secret Management
- ConfigMap Live Synchronization
- `subPath` Limitations
- Base64 Encoding & Decoding
- Secret Injection Troubleshooting

---

## Storage & Volumes

- `emptyDir`
- Shared Volumes
- Init Containers
- Volume Mounts
- `subPath`
- Configuration File Injection

---

## Networking

- ClusterIP Services
- NodePort Services
- LoadBalancer Services
- Labels & Selectors
- Endpoints & EndpointSlices
- Kubernetes DNS
- Ingress
- TLS Secrets
- Service Discovery

---

## Security & RBAC

- ServiceAccounts
- Roles
- ClusterRoles
- RoleBindings
- Least Privilege Access
- RBAC Impersonation
- Secret Access Patterns
- Workload Identity Best Practices

---

## Network Security

- Network Policies
- Pod-to-Pod Communication
- Namespace Isolation
- Micro-Segmentation

---

## Resource Management

- Resource Requests & Limits
- ResourceQuota
- Namespace Resource Isolation
- Noisy Neighbor Prevention

---

## Kubernetes Administration

- Namespaces
- Labels
- Selectors
- Annotations
- YAML Resource Management
- Rolling Restarts
- Patch Operations
- Exporting Live Resources

---

## Troubleshooting Scenarios

- Pending Pods
- CrashLoopBackOff
- CreateContainerConfigError
- ImagePullBackOff
- Init Container Failures
- ConfigMap Synchronization Issues
- Secret Injection Failures
- ResourceQuota Violations
- RBAC Permission Troubleshooting
- Service Selector Mismatches
- Deployment Rollout Failures
- Pod Scheduling Issues

---

# Repository Structure

```text
k8s_labs/
│
├── Question-01/
│   ├── scenario.md
│   ├── commands.md
│   ├── 01-baseline.yaml
│   ├── 02-fix.yaml
│   └── ...
│
├── Question-02/
│   ├── scenario.md
│   ├── commands.md
│   └── ...
│
├── ...
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# Each Lab Contains

- **scenario.md** – Problem statement, objectives, tasks, and expected outcome.
- **commands.md** – Deployment, verification, debugging, and troubleshooting commands.
- **YAML manifests** – Declarative Kubernetes resource definitions.
- **Production troubleshooting scenarios** – Real-world issues and remediation steps.

---

# Learning Workflow

```text
Understand the Scenario
          ↓
Design Kubernetes Resources
          ↓
Deploy Using YAML
          ↓
Validate Resource State
          ↓
Investigate Failures
          ↓
Apply Fixes
          ↓
Verify Expected Outcome
          ↓
Capture Operational Learnings
```

---

# Tools Used

- Kubernetes
- kubectl
- YAML
- Docker-based Kubernetes Lab Environment
- BusyBox
- NGINX
- OpenSSL (TLS Labs)

---

# Skills Practiced

## Workload Management

Deploying and managing Pods, ReplicaSets, Deployments, rolling updates, scaling, rollout history, and controller reconciliation.

---

## Configuration Management

Managing ConfigMaps and Secrets, environment variables, mounted volumes, live configuration updates, and production configuration patterns.

---

## Kubernetes Networking

Implementing Services, DNS-based service discovery, Ingress resources, TLS termination, labels, selectors, and traffic routing.

---

## Security

Applying RBAC, Roles, ClusterRoles, RoleBindings, ServiceAccounts, least-privilege access, Secret management, and NetworkPolicies.

---

## Cluster Operations

Managing namespaces, ResourceQuotas, rolling restarts, patch operations, YAML exports, and declarative resource management.

---

## Troubleshooting

Diagnosing Kubernetes issues using:

```bash
kubectl get
kubectl describe
kubectl logs
kubectl logs --previous
kubectl exec
kubectl get events
kubectl rollout status
kubectl auth can-i
kubectl top
kubectl patch
kubectl rollout restart
```

---

# Goal

The goal of this repository is to build production-ready Kubernetes skills through repeatable hands-on labs, troubleshooting exercises, and scenario-based implementations aligned with modern **DevOps**, **Platform Engineering**, **Cloud Infrastructure**, and **Site Reliability Engineering (SRE)** practices.

This repository emphasizes practical learning by reproducing real-world operational scenarios, debugging Kubernetes failures, implementing security best practices, and understanding how Kubernetes behaves in production environments.
