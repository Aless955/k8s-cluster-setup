Installazione di un Cluster Kubernetes v1.30 su Bare Metal
Questa è la procedura completa che ho seguito per mettere in piedi un cluster Kubernetes composto da due nodi: un Control Plane e un Worker. L’obiettivo era avere un ambiente pulito, con containerd come runtime, Calico come CNI, Helm, Ingress NGINX e lo stack Prometheus/Grafana per il monitoraggio, oltre a Loki per la gestione dei log.

Architettura del cluster
Master (Control Plane)  
IP: 192.168.1.43
Hostname: alessandro

Worker  
IP: 192.168.1.44
Hostname: marilena

Versione Kubernetes: v1.30

1. Preparazione dei nodi
Prima di tutto ho sistemato entrambi i server (master e worker) disattivando lo swap e abilitando i moduli necessari al networking dei container.

Swap off e configurazione kernel
Su entrambi i nodi:

bash

sudo swapoff -a

sudo sed -i '/ swap / s/^/#/' /etc/fstab

sudo sed -i '/swap.img/ s/^/#/' /etc/fstab

Poi ho abilitato i moduli richiesti da Kubernetes:

bash

sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF

E ho applicato i parametri sysctl:

bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-ip6tables=1
net.bridge.bridge-nf-call-iptables=1
net.ipv4.ip_forward=1
EOF

sudo sysctl --system
2. Installazione di containerd Su entrambi i nodi:

bash

sudo apt-get update

sudo apt-get install -y containerd

sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml

Ho modificato la configurazione per usare systemd come gestore dei cgroups:

bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

E poi ho riavviato il servizio:

bash

sudo systemctl restart containerd

sudo systemctl enable containerd

3. Installazione di kubeadm, kubelet e kubectl , Sempre su entrambi i nodi:

bash

sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gpg

Ho aggiunto il repository ufficiale di Kubernetes (v1.30):

bash
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg


echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

Installazione dei pacchetti:

bash

sudo apt-get update

sudo apt-get install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl

4. Inizializzazione del cluster

Hostname

Master:

bash

sudo hostnamectl set-hostname alessandro

Worker:

bash

sudo hostnamectl set-hostname marilena

Init del Control Plane

Solo sul master:

bash

sudo sysctl -w net.ipv4.ip_forward=1

sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=192.168.1.43

Dopo l’inizializzazione ho configurato kubectl:

bash

mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

Installazione di Calico

Sul master:

bash

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml

Join del Worker

Sul nodo marilena:

bash

sudo sysctl -w net.ipv4.ip_forward=1

sudo kubeadm join 192.168.1.43:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>

Verifica:

bash

kubectl get nodes

5. Test del cluster, sul master:

bash

kubectl create deployment nginx --image=nginx

kubectl expose deployment nginx --type=NodePort --port=80

kubectl get pods -o wide

kubectl get svc nginx

Test via NodePort:

bash
curl http://192.168.1.44:<PORTA_NODEPORT>

Scalabilità:

bash
kubectl scale deployment nginx --replicas=2

kubectl get pods -o wide

6. Installazione di Helm e stack di monitoraggio Helm

bash

curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

Certificato TLS

bash

kubectl create namespace monitoring

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout grafana-local.key \
  -out grafana-local.crt \
  -subj "/CN=192.168.1.43" \
  -addext "subjectAltName=IP:192.168.1.43,IP:192.168.1.44"

kubectl create secret tls grafana-tls-secret \
  --cert=grafana-local.crt \
  --key=grafana-local.key \
  -n monitoring

Prometheus + Grafana

bash
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword="la_tua_password"
Ingress NGINX

bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/baremetal/deploy.yaml

Ingress per Grafana:

yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana-ingress
  namespace: monitoring
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
spec:
  ingressClassName: nginx
  tls:
  - secretName: grafana-tls-secret
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-stack-grafana
            port:
              number: 80
Accesso Grafana:
https://192.168.1.43:<PORTA_NODEPORT_HTTPS>

7. Loki + Promtail
Installazione:

bash

helm repo add grafana https://grafana.github.io/helm-charts

helm repo update

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=false

Datasource per Grafana:

yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: loki-grafana-datasource
  namespace: monitoring
  labels:
    grafana_datasource: "1"
data:
  loki-datasource.yaml: |
    apiVersion: 1
    datasources:
    - name: Loki
      type: loki
      access: proxy
      url: http://loki.monitoring.svc.cluster.local:3100
      isDefault: false
      jsonData:
        maxLines: 1000
        httpHeaderName1: "X-Scope-OrgID"
      secureJsonData:
        httpHeaderValue1: "fake"

Esempi di query LogQL

Obiettivo	Query

Log di un namespace	{namespace="monitoring"}

Log di un nodo	{node_name="marilena"}

Errori case-insensitive	`{namespace="monitoring"}	= "(?i)error"`

Pod specifico	{pod=~"prometheus-stack-grafana-.*"}

Escludere INFO/Debug	{namespace="monitoring"} != "INFO" != "debug"

