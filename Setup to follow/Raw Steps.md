Setting up a live Kubernetes project with monitoring with Prometheus and Graphana with ArgoCD as Gitops Tool.

https://www.youtube.com/watch?v=Kbvch_swZWA&list=PLlfy9GnSVerQ4bsDWsPcAkzttrI38Pnoj&index=11


The application we will deploy would be based on python, nodejs, .NET, mysql and redis.

1) Create an EC2 instance with ubuntu instance type t2.medium since multiple libraries or tools would need to be installed. Use a specific key pair Click the below options.
Allow SSH traffic from anywhere
Allow HTTPs traffic from the internet
Allow HTTP traffic from the internet
Configure storage to be 15gb. Finally Launch the instance


Understanding ArgoCD 
it will take the kubernetes manifest file from github and deploy in kubernetes automated. Gitops is all operations is taken care by git no need to create separate cicdd pipeline.

Set up of ArgoCD is also a mandate here.

Prometheus and Graphana 
Observability is divided in to monitring, logging, Alrets and Tracing.
when i visualize all the metrics received above like CPU, memory, network 
prometheus is fo rmonitpring tracing. 
for visualization we use grpahana.

Click on the EC2 instance started, Connect to it with SSH client option. 
 

Once instance start put the below command 
sudo apt-get update

next need ot install docker, installing this becasue the Kubernetes cluster would be a kind cluster which can be easily used on local machine as well.(kubernetes in docker) 
sudo apt-get install docker.io -y


check the issues with next command 
docker ps

we need to solve this issue. here we are appending to a group called docker and refreshing it
sudo usermod -aG docker $USER && newgrp docker
again try and check everythig will be fine now
docker ps 

git clone https://github.com/LondheShubham153/k8s-kind-voting-app.git

go inside the folder k8s-voting-app, in the kind cluster directoy there are some files. in the config.yml I need to create kubernetes cluster with one control plane and 2 worker node. Kind will create docker container for control plane and worker nodes. we need to install kind

use command 
cat config.yml

Giving permissions executale to install kind
chmod +x ./kind


If not work then try
# 1. Download the kind binary for AMD64 (most common)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64

# 2. Make the binary executable
chmod +x ./kind

./install_kind.sh

Create a 3-node Kubernetes cluster using Kind:
kind create cluster --config=config.yml --name=my_cluster

need to install kubectl to manage the cluster
ls 
check executable files

chmod +x install_kubectl.sh

./install_kubestl.sh 

kubectl get nodes

Now i need ot install the application o nthe cluster created above whihc can be done either oif the 2 ways
1) With ASrgoCD
2) directly deploy kubernetes manifest

we go with popint 2.
go to k8s specifications dircetory

we need to keep in mind that our Graphana server runs on node 31000 but our vote application also need to be available on 31000, but if the yboth are same will be a clash hence we can change the port for our application to 31002. get rid of port clashes. 

next command to deploy
kubectl apply -f .
  
Run below command
kubectl get all 
get status of pod, service, deployment 

Now we need to monitor our application
we will use prometheus to extract the metric of the application, it has a time series db, wihch keeps the time way metrics extraction happens with the node executor. data is stored in the tie series db. prometheus has multiple servers to scrap the data and another to query the data extracted.

installing kuberneters and setting up connection is hassle so we will need multiple manifest and config files. we can create package for the same files to mange with installation, uninstallation easier. Kubernetes Package manager is Helm whoch give prometheus, Argocd, grphana etc gives one click installation. we can manage multiple repositories with helm wihch need to be deployed in kubernetes. 

Come outside voting app directory and Install HELM
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
chmod +x get_helm.sh
./get_helm.sh


Now we will need helm charts which will have manifest files for various packages.
 Install Kube Prometheus Stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

creating prometheus community named repository where all the prometheus all helm charts will get added. 
will install a stable chart also
helm repo add stable https://charts.helm.sh/stable
check with below command
helm repo list

all the charts are getting the latest updates
helm repo update

we will create a namespace as monitoring name inthis kubernetes and graphana will be installed
kubectl create namespace monitoring

helm install kind-prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --set prometheus.service.nodePort=30000 --set prometheus.service.type=NodePort --set grafana.service.nodePort=31000 --set grafana.service.type=NodePort --set alertmanager.service.nodePort=32000 --set alertmanager.service.type=NodePort --set prometheus-node-exporter.service.nodePort=32001 --set prometheus-node-exporter.service.type=NodePort
kubectl get svc -n monitoring
kubectl get namespace

in the above command prometheus in nodeport mode running with port number 30000 and graphana will also have nodeport will run on port 31000 alrt manager will run on port 32000 with nodeport mode with node exporter with which the data will be shared to prometheus. Here node exporter will send all the metrics of the nodes to prometheus.  

Run the below command to see all the pods inside the namespace
kubectl get pods --namespace monitoring

kubectl --namespace monitoring get pods -l "release=kind-prometheus"

kubectl port-forward svc/kind-prometheus-kube-prome-prometheus -n monitoring 9090:9090 --address=0.0.0.0 &


Error is Service kind prometheus does not have  a service port 30000 
we will get an error since if we set this up on the EKS cluster then we dont face the port forwarding issues. Since we are using a kind cluster which is within docker. Prometheus internal port is 9090 runs with nodeport on 30000.  hence we will bind on 9090 port, it means if i go to my EC2 instance if port number is 9090 is exposed in outbound rules I will be able to see or acces prometheus. 
Once i open the Public IP of the ec2 instance with 9090 port I will be able to see pormetheus. 
Now we need to go to status and ytargets in promethsus screen to validate if hte kubernetes cluster is sending data to prometheus. if Alert manager and API server is up that means everything is set up correctly.

On the main screen there is a box to write an expression to execute where we have the option to write PromQL query and execute it. 

if we go the IP address/9090/metrics there we can see all the metrics sent to prometheus.

Sample Prometheus Queries
this is to see the cpu usage rate on the default namespace in secs. Here the data can be seen i nthe form of table and better way to see would graphical way clicking on the graph tab.
sum (rate (container_cpu_usage_seconds_total{namespace="default"}[1m])) / sum (machine_cpu_cores) * 100

to see the memory usage in bytes 
sum (container_memory_usage_bytes{namespace="default"}) by (pod)

sum(rate(container_network_receive_bytes_total{namespace="default"}[5m])) by (pod)
sum(rate(container_network_transmit_bytes_total{namespace="default"}[5m])) by (pod)

Lets try to run th voting application in order to check if the CPU metrics rises

kubectl get svc 
kubectl port-forward svc/vote 5000:5000 --address=0.0.0.0 &
Above command I m exposing my application.

In the EC2 instance Security setting inbound rules I will add inbound rules as ading 5000 port. 
go to browser IP address:5000
keep clicking to increse CPU usage. the traffic on the prometheus screen would show a drastic increase due to this.
But we will need a proper dashboard to see all the metrics hence we wil need to take the metrics for much better visualization to graphana.

kubectl get svc -n monitoring
here we see grafana is mapped to port 31000

here i have mapped to 3000 port
kubectl port-forward svc/kind-prometheus-grafana -n monitoring 3000:80 --address=0.0.0.0 &

Add in the EC2 instance Security setting inbound rules I will add inbound rules as ading 3000 port.
go to browser type below
IP address:3000

add ID admin
Add password prom-operator

Grafana lets us add datad sources and build co mplex dashboard as per requirement.

how to take out ID and password?

Once logge in we can go to administration tab and add users, teams, service accounts for better access control. Check the change role option for access control as needed. Under connections tab i can add any data source we have a wide variety list.
But under data source we will already be able to see prometheus and Alert manager.

Under Dashboards we can add visualizations as needed. Add relevant query, metric, and label filters. there would be different visuals and Suggestions available right side as per screenshot.  
https://grafana.com/grafana/dashboards/

Refer the above link to get precompleted templates which will be a better way to kick start. we can filter by name as with respect to which tool i want to check the available dashboard like kubernetes. we need to copy the ID of that specific dashboard, go to grafana screen. Under dashboard use the import option and ad the ID there. select the data source it will be loaded.  

