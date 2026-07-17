# Scenario:

    You are the Lead Security Engineer for a fintech startup. Your application stack consists of an API service that processes transactions and a Database that stores sensitive customer financial records.

    During a recent security audit, it was discovered that the cluster is operating in a "Default Allow" mode—meaning any pod in the namespace (including potential rogue pods) can connect to the database. This is a critical vulnerability.

## Objective:

    Your task is to implement a Zero Trust architecture for the database. You must create a Network Policy that acts as a strict firewall, ensuring that only the authorized API pod can communicate with the Database.

## Tasks:

## 1. Implement the Firewall:

    Create a Network Policy manifest named db-allow.yaml.
    The policy must be named db-guard.
    It must be created in the secure-db namespace.
    Target: Apply this policy to the Database pod (Label: app: db).
    Rule: Allow Ingress (incoming) traffic only from the API pod (Label: app: api).
    Port: Restrict the traffic to TCP port 5432.

# Expected Outcome:

A NetworkPolicy named db-guard exists in the secure-db namespace.
The policy selects the db pod.
The policy contains a single Ingress rule allowing the api pod on port 5432.