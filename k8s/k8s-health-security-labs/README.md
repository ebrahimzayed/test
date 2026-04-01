
# Kubernetes Health Probes & Security Labs

This repository contains hands-on Kubernetes labs covering **Health Probes** and **Security concepts** used in real production environments.

These labs simulate real Kubernetes production scenarios and demonstrate important concepts required for **DevOps Engineers and CKA preparation**.

---

# Project Structure

```
k8s-health-security-labs
│
├── health-probes-lab
│   ├── liveness-exec.yaml
│   ├── liveness-http.yaml
│   ├── production-app.yaml
│   ├── ready-demo.yaml
│   └── slow-app.yaml
│
├── security-lab
│   ├── allow-frontend.yaml
│   ├── deny-all.yaml
│   ├── sa-demo.yaml
│   └── secure-pod.yaml
│
├── screenshots
│   ├── health-probes
│   └── security-lab
│
└── README.md
```

---

# Health Probes Lab

## Liveness Probe (HTTP)

The liveness probe checks if the container is still alive.
When the probe fails multiple times Kubernetes automatically restarts the container.

![Liveness HTTP Failure](screenshots/health-probes/liveness-http-failure.png)

![Liveness HTTP Restart](screenshots/health-probes/liveness-http-restart.png)

---

## Liveness Probe (Exec)

Exec probes run a command inside the container to check health.
If the command fails, Kubernetes restarts the container.

![Liveness Exec Restart](screenshots/health-probes/liveness-exec-restart.png)

---

## Readiness Probe

Readiness probes determine whether a pod is ready to receive traffic.
If the probe fails, the pod is removed from service endpoints but not restarted.

![Readiness Endpoints](screenshots/health-probes/readiness-endpoints.png)

![Readiness Pods](screenshots/health-probes/readiness-pods.png)

---

## Startup Probe

Startup probes help protect slow-starting applications from being restarted too early.

![Startup Probe](screenshots/health-probes/startup-probe.png)

---

## Production Pod (All Probes)

Example of a production container using **Liveness + Readiness + Startup probes together**.

![Production Probes](screenshots/health-probes/production-probes.png)

---

# Security Lab

## RBAC (Role & RoleBinding)

RBAC controls what users can do inside the Kubernetes cluster.

Example: user **alice** can read pods but cannot delete them.

![RBAC Alice](screenshots/security-lab/rbac-alice.png)

---

## ClusterRole & ClusterRoleBinding

ClusterRoles provide permissions at the cluster level.

Example: user **bob** can list nodes but cannot access pods.

![ClusterRole Bob](screenshots/security-lab/clusterrole-bob.png)

---

## ServiceAccount

Pods use ServiceAccounts to authenticate with the Kubernetes API server.

![ServiceAccount Token](screenshots/security-lab/serviceaccount-token.png)

---

## SecurityContext (Non-root containers)

Running containers as non-root users is a Kubernetes security best practice.

![SecurityContext](screenshots/security-lab/securitycontext-nonroot.png)

---

## NetworkPolicy

NetworkPolicies control network traffic between pods.

### Deny All Policy

![NetworkPolicy Deny](screenshots/security-lab/networkpolicy-deny.png)

### Allow Frontend Policy

![NetworkPolicy Allow](screenshots/security-lab/networkpolicy-allow.png)

### Traffic Restored

![NetworkPolicy Restored](screenshots/security-lab/networkpolicy-allow-restored.png)

---

## kubeconfig Inspection

Inspecting cluster contexts and configuration.

![Kubeconfig View](screenshots/security-lab/kubeconfig-view.png)

![Kubeconfig Grep](screenshots/security-lab/kubeconfig-grep.png)

![Kubeconfig Error](screenshots/security-lab/kubeconfig-browser-error.png)

---

# Key Kubernetes Concepts Demonstrated

| Concept | Description |
|------|------|
| Liveness Probe | Restarts unhealthy containers |
| Readiness Probe | Removes pods from service endpoints |
| Startup Probe | Protects slow-starting applications |
| RBAC | Controls user permissions |
| ServiceAccounts | Pod identity for API access |
| SecurityContext | Secure container runtime settings |
| NetworkPolicy | Pod network security |
| kubeconfig | Cluster access configuration |

---

# Author

**Ebrahim Ashraf**  
DevOps / Kubernetes Engineer

---

# Notes

These labs represent practical Kubernetes exercises covering health checks, security policies, and cluster access concepts used in real production environments.
