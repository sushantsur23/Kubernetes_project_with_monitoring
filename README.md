# Kubernetes_project_with_monitoring

# 🚀 End-to-End Kubernetes DevOps Project

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-6495ED?style=for-the-badge&logo=argo&logoColor=white)](https://argoproj.github.io/cd/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)

A production-grade demonstration of a **Multi-Tier Voting Application** deployed on Kubernetes using **GitOps (ArgoCD)** and fully monitored with **Prometheus & Grafana**.

---

## 🏗 Project Highlights

This project showcases a complete DevSecOps lifecycle, including:
*   **Infrastructure:** AWS EC2 + Kind (Kubernetes in Docker).
*   **Application:** Multi-tier architecture using Python, Node.js, .NET, Redis, and MySQL.
*   **GitOps:** Continuous Deployment via **ArgoCD**.
*   **Observability:** Full monitoring stack with **Prometheus**, **Grafana**, and **Node Exporter**.
*   **Automation:** Shell scripts for cluster setup and tool installation.


## 🧩 Architecture Overview

The application follows a microservices pattern:
1.  **Voting App:** Front-end in Python (Users vote).
2.  **Redis:** In-memory queue.
3.  **Worker:** .NET app (Processes votes).
4.  **Database:** MySQL (Persistent storage).
5.  **Result App:** Node.js app (Displays results).

---

## 📖 How to Get Started

For a comprehensive, step-by-step guide on how to set up the EC2 environment, install dependencies, and deploy the stack, please refer to our detailed documentation:

### 👉 [**View Detailed Setup Guide (process.md)**](./Setup%20to%20follow/process.md)

---

## 🛠 Tech Stack

| Category | Tools |
| :--- | :--- |
| **Cloud/Infrastructure** | AWS EC2, Kind, Docker |
| **Orchestration** | Kubernetes (k8s) |
| **GitOps** | ArgoCD |
| **Monitoring** | Prometheus, Grafana, AlertManager |
| **Package Manager** | Helm |

---

## 📊 Monitoring Dashboard

Once deployed, you can access your monitoring stack to track cluster health and application metrics:
*   **Grafana:** Visualization and Dashboards (Port 3000)
*   **Prometheus:** Metrics Collection (Port 9090)
*   **ArgoCD:** Deployment Management (Port 8080/443)

---

## 🤝 Contributing

Feel free to fork this repository, report issues, or submit pull requests to improve the automation scripts or documentation!

---
