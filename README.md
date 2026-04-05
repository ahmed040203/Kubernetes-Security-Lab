# 🔐 Kubernetes Security Lab (S09)

A comprehensive **hands-on lab** focused on Kubernetes Security, covering essential concepts required for the **CKA (Certified Kubernetes Administrator)** exam.

---

## 📌 Overview

- **Session:** S09  
- **Level:** CKA  
- **Duration:** ⏱ 60 minutes  
- **Total Score:** 📊 100 Points  

This lab focuses on three critical areas:

- 🔑 Identity Management  
- 🛡️ Workload Hardening  
- 🌐 Network Isolation  

---

## 🧠 Learning Modules

### 🔑 Identity & Access Management (40 pts)

Control **who can access the cluster** and **what actions they can perform**.

- **RBAC (Role-Based Access Control)**
  - Create Roles (namespace level)
  - Create ClusterRoles (cluster level)

- **Service Accounts**
  - Assign identities to Pods
  - Verify token mounting inside containers

- **Permission Testing**
  ```bash
  kubectl auth can-i <action> <resource>
  ```

---

### 🛡️ Workload & Network Security (60 pts)

Secure workloads and control traffic between services.

- **Security Context**
  - Run containers as non-root (UID 1000)
  - Drop Linux capabilities
  - Enable read-only root filesystem

- **Network Policies**
  - Start with Deny All
  - Allow specific traffic (e.g., frontend → backend)

- **Kubeconfig Management**
  ```bash
  kubectl config get-contexts
  kubectl config use-context <context-name>
  ```

---

## 🚀 Tasks

| # | Task | Difficulty |
|--|------|----------|
| 1 | Role & RoleBinding (Read-only) | ⭐ Easy |
| 2 | ClusterRole & ClusterRoleBinding | ⭐⭐ Medium |
| 3 | ServiceAccount with Pod | ⭐⭐ Medium |
| 4 | SecurityContext (Non-root) | ⭐⭐ Medium |
| 5 | NetworkPolicy (Deny All) | ⭐⭐⭐ Hard |
| 6 | Kubeconfig Management | ⭐ Easy |

---

## 🧪 Example Commands

```bash
# Check permissions
kubectl auth can-i get pods

# Create service account
kubectl create serviceaccount my-sa

# Run pod with service account
kubectl run mypod --image=nginx --serviceaccount=my-sa
```

---

## 📋 Prerequisites

Before starting, make sure you have:

- ✅ Kubernetes Cluster (Minikube / Kubeadm / Cloud)
- ✅ kubectl installed and configured
- ✅ Basic knowledge of:
  - YAML
  - Linux commands

---

## 🎯 Goal

By completing this lab, you will:

- Understand Kubernetes security fundamentals  
- Apply RBAC and ServiceAccounts  
- Secure workloads using SecurityContext  
- Control traffic using Network Policies  

---

## ⭐ Notes

- This lab is designed to simulate **real CKA exam scenarios**
- Focus on **hands-on practice**, not just theory
- Try to complete all tasks within **60 minutes**

