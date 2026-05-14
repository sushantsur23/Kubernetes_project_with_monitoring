# 🚀 Live Kubernetes Project
# 📊 Monitoring with Prometheus & Grafana
# 🔁 GitOps with ArgoCD
# 🧱 Multi-Tier Voting Application (Python | NodeJS | .NET | MySQL | Redis)

## 🏗 Project Overview

This project demonstrates a complete Kubernetes DevOps setup including:
- 🖥 EC2 Infrastructure Setup
- 🐳 Kubernetes (Kind – Kubernetes in Docker)
- 📦 Application Deployment
- 📊 Prometheus Monitoring
- 📈 Grafana Visualization
- 🔁 GitOps with ArgoCD
- 📡 Node Exporter Metrics
- 🚨 AlertManager Integration

## 🧩 Architecture Overview

📸 [Add Architecture Diagram Screenshot Here]

### ☁️ Step 1: Create EC2 Instance
Instance Configuration
- Ubuntu
- Instance Type: t2.medium
- Storage: 15 GB
- Security Group:
    - Allow SSH (22)
    - Allow HTTP (80)
    - Allow HTTPS (443)

Later we will also need to open:
- 3000 (Grafana)
- 5000 (Voting App)
- 9090 (Prometheus)

Why t2.medium?
Because we are running:
- Docker
- Kind (Kubernetes in Docker)
- Prometheus
- Grafana
- ArgoCD
- Multi-tier application

This requires moderate memory.

### 🔐 Security Group Configuration

Allow inbound:
- Port 22 (SSH)
- Port 80 (HTTP)
- Port 443 (HTTPS)
- Port 3000 (Grafana)
- Port 5000 (Voting App)
- Port 9090 (Prometheus)

Port windows drive to ubuntu terminal with the below command as example
```bash
cd /mnt/c/Users/YourUsername/
```

### 🔐 Connect to EC2
```bash
chmod 400 "xxxxxxx.pem"
ssh -i your-key.pem ubuntu@<public-ip>
sudo apt-get update
```

If you face permission issue reading your pem file then use the below commands to get rid of it.
```bash
sudo cp kubernetes.pem ~/kubernetes.pem
cd ~
chmod 400 kubernetes.pem
```

### 🐳 Step 2: Install Docker
```bash
sudo apt-get install docker.io -y
docker ps
```
If permission error occurs:
```bash
sudo usermod -aG docker $USER && newgrp docker
docker ps
```


### 📥 Clone Voting Application
```bash
git clone https://github.com/LondheShubham153/k8s-kind-voting-app.git
cd k8s-kind-voting-app
```

### Now we will set up the kubernetes cluster set up 
### 🧱 Step 3: Install Kind (Kubernetes in Docker)
Download Kind
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
```
or
Create a k8s directory, create a .sh file and paste the below from the github repo
```bash

mkdir k8s-install
cd k8s-install
vim install_kind.sh

kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
- role: control-plane
  image: kindest/node:v1.30.0
- role: worker
  image: kindest/node:v1.30.0
- role: worker
  image: kindest/node:v1.30.0

chmod +x install_kind.sh
./install_kind.sh
```

Once the file is created with install_kind.sh then run the below command to provide the permission making it executable.
```bash
chmod +x install_kind.sh
./install_kind.sh
```

Validate the installation with kind --version command.
Now we need to create a kubernetes cluster with 1 control plane and 2 worker nodes.

Create another config.yml file and update the below config and save it.
```bash
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
- role: control-plane
  image: kindest/node:v1.30.0
- role: worker
  image: kindest/node:v1.30.0
- role: worker
  image: kindest/node:v1.30.0
``` 

Create 3-Node Cluster

kind create cluster --config=config.yml --name=my-cluster

Now we need kubectl to access the cluster hence install that. Create a install_kubectl.sh and update the below command.
```bash 
#!/bin/bash

# Variables
VERSION="v1.30.0"
URL="https://dl.k8s.io/release/${VERSION}/bin/linux/amd64/kubectl"
INSTALL_DIR="/usr/local/bin"

# Download and install kubectl
curl -LO "$URL"
chmod +x kubectl
sudo mv kubectl $INSTALL_DIR/
kubectl version --client

# Clean up
rm -f kubectl

echo "kubectl installation complete."
```

Make it executable.
```bash
chmod +x install_kubectl.sh
./install_kubectl.sh
```

Verify:
```bash
kubectl get nodes
```
Now cluster set up is completed.

Next we need to install Argo CD. Create a namespace for ARGOCD.

kubectl create namespace argocd

All the components of ARGO CD will get applied with the below command.
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
We check the service of ARGOCD 
kubectl get svc -n argocd
Here we see argo cd server is running on  CLuster IP we need to run this on node port mode since th eoverall cluster is created within docker. 

Expose Argo CD server using NodePort:

kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

Since the the argo cd server is running on port 30108 we need to do a port forwarding here. this is done to expose the port.
kubectl port-forward svc/argocd-server -n argocd 32087:443 --address=0.0.0.0 &
 
Next we need to open the ArgoCD i nthe browser hence we need to add the security group to the EC2 instance and then take the public IP and add 8080 and open in browser.







Once Argocd page is opened then to get the password type th ebelow command inthe terminal
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo



### 📦 Step 4: Deploy Voting Application

Go to:

k8s-specifications/

#### ⚠ Important:
Grafana runs on NodePort 31000

To avoid port clash:
Change voting app NodePort to 31002

Deploy:

kubectl apply -f .
kubectl get all

📸 [Add kubectl get all Screenshot Here]


### 📊 Step 5: Install Helm

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

### 📈 Step 6: Install Prometheus + Grafana
Add Repositories

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add stable https://charts.helm.sh/stable
helm repo update

