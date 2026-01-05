# Prometheus-Grafana
Project-Of- Prometheus-Grafana
### Create one instance select image t2.medium
### Take ssh in Command promnt
### Installation of package
* sudo apt-get update -y
* sudo apt-get install docker.io -y
* sudo usermod -aG docker $USER
* newgrp docker
* git clone <repository>
* cd kind_cluster
* install kind_cluster
* chmod +x install_kind
* bash install_kind
* kind create cluster --config=config.yml --name=my-cluster
* chmod +x install_kubectl.sh
* bash install_kubectl.sh
* kubectl get nodes
* kubectl apply -f .
* kubectl get all
## Install Helm
* curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
* chmod 700 get_helm.sh
* ./get_helm.sh
## Install Prometheus
* helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
* helm repo add stable https://charts.helm.sh/stable
* helm repo update
* kubectl create namespace monitoring
* helm install kind-prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --set prometheus.service.nodePort=30000 --set prometheus.service.type=NodePort --set grafana.service.nodePort=31000 --set grafana.service.type=NodePort --set alertmanager.service.nodePort=32000 --set alertmanager.service.type=NodePort --set prometheus-node-exporter.service.nodePort=32001 --set prometheus-node-exporter.service.type=NodePort
* kubectl get svc -n monitoring
* kubectl get namespace
### Check pods and svc
* kubectl get pods -n monitoring
* kubectl get svc -n monitoring
* kubectl port-forward svc/kind-prometheus-kube-prome-prometheus -n monitoring 9090:9090 --address=0.0.0.0 &
* 

