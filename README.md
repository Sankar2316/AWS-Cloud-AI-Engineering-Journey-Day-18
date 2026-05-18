# 🚀 Day 18 – AWS EKS & Kubernetes Fundamentals

---

# 📌 Overview

On Day 18, I explored Kubernetes fundamentals and Amazon EKS (Elastic Kubernetes Service), AWS’s managed Kubernetes platform.

This day focused on:

* Kubernetes architecture
* Containers & orchestration
* Pods & deployments
* Services & scaling
* EKS clusters
* Monitoring & security

---

# ☸️ What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to:

* Deploy containers
* Scale applications
* Manage workloads
* Automate deployments

---

# 🔑 Benefits of Kubernetes

* Automatic scaling
* Self-healing containers
* High availability
* Rolling updates
* Container orchestration

---

# ☁️ What is Amazon EKS?

Amazon EKS (Elastic Kubernetes Service) is AWS’s managed Kubernetes platform.

It helps:

* Deploy Kubernetes clusters
* Manage container workloads
* Simplify orchestration
* Integrate with AWS services

---

# 🧱 Kubernetes Core Components

## 1. Pod

Smallest deployable unit in Kubernetes.

---

## 2. Node

Worker machine running containers.

---

## 3. Cluster

Group of nodes managed together.

---

## 4. Deployment

Defines application deployment rules.

---

## 5. Service

Provides network access to pods.

---

# ⚙️ Kubernetes Workflow

```plaintext id="z8h3kp"
Application
    ↓
Docker Container
    ↓
Kubernetes Pod
    ↓
EKS Cluster
    ↓
Users Access Application
```

---

# 🌐 Real-World Project – Kubernetes Web Application

---

# 🏗️ Project Objective

Build a scalable Kubernetes-based application where:

* Docker containers run inside pods
* EKS manages the cluster
* Load Balancer exposes services
* CloudWatch monitors workloads

---

# 🧠 Project Architecture

```plaintext id="x5f0n2"
Users
   ↓
Load Balancer
   ↓
EKS Cluster
   ↓
Pods & Containers
   ↓
CloudWatch Monitoring
```

---

# 🔐 Security Features

* IAM Roles for Service Accounts
* Security Groups
* Private networking
* Kubernetes RBAC

---

# 📊 Monitoring & Scaling

## CloudWatch Metrics

* Pod CPU usage
* Node health
* Memory utilization
* Cluster performance

---

## Kubernetes Scaling

* Horizontal Pod Autoscaler
* Cluster Autoscaler

---

# 🔟 Real-World Use Cases

1. Microservices platforms
2. SaaS applications
3. AI/ML model serving
4. Enterprise applications
5. DevOps CI/CD pipelines
6. Streaming platforms
7. API services
8. Gaming systems
9. Batch processing
10. Cloud-native applications

---

# 💻 Example kubectl Commands

## Check Pods

```bash id="n9m2wr"
kubectl get pods
```

---

## Deploy Application

```bash id="3w5ztq"
kubectl apply -f deployment.yaml
```

---

# 🧪 Hands-On Tasks

## Task 1

Create EKS cluster.

---

## Task 2

Deploy Kubernetes pod.

---

## Task 3

Create deployment & service.

---

## Task 4

Expose application using Load Balancer.

---

## Task 5

Monitor workloads using CloudWatch.

---

# 🧠 What I Learned

* Kubernetes fundamentals
* EKS architecture
* Pod & deployment management
* Container orchestration
* Cloud-native scalability

---

# 🚀 Next Step (Day 19)

* Terraform & Infrastructure as Code (IaC)

---

# 📌 Author

**Sankar S**
Cloud & AI Learning Journey 🚀
