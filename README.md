Setup Cluster Kubernetes v1.30 Bare-Metal configurazione
Mi sono segnato tutta la procedura che ho seguito per tirar su un cluster da zero di  K8s v1.30 su hardware dedicato. È una configurazione a due nodi (1 Control Plane + 1 Worker) pensata per avere un ambiente completo e pronto all'uso: runtime containerd, rete con Calico, pacchetti via Helm, Ingress NGINX, e tutta la parte di osservabilità con Prometheus, Grafana e Loki.

Nodi della rete
Master (alessandro): 192.168.1.43

Worker (marilena): 192.168.1.44

1. Preparazione Linux (da fare su ENTRAMBI i nodi)
Come prima cosa bisogna sistemare il sistema operativo. Kubernetes non va d'accordo con lo swap attivato e servono dei moduli specifici nel kernel per il bridging della rete.

Lancia questi comandi sia su alessandro che su marilena:

# Spegniamo lo swap subito e lo disabilitiamo al boot
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
sudo sed -i '/swap.img/ s/^/#/' /etc/fstab

# Carichiamo i moduli kernel che servono a K8s
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Settiamo i parametri sysctl per il traffico di rete tra i container
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Applichiamo subito senza riavviare
sudo sysctl --system

2. Runtime Container: containerd (su ENTRAMBI i nodi)
Come runtime uso containerd. Qui c'è un passaggio chiave: bisogna dire a containerd di usare systemd per i cgroups, altrimenti kubelet inizia a dare errori.

# Installazione pacchetto
sudo apt-get update
sudo apt-get install -y containerd

# Generiamo la configurazione di default
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Modifichiamo al volo il SystemdCgroup in true
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# Riavvio per applicare
sudo systemctl restart containerd
sudo systemctl enable containerd

3. Pacchetti K8s: kubelet, kubeadm, kubectl (su ENTRAMBI i nodi)
Ora aggiungo il repository ufficiale della v1.30 (uso il nuovo endpoint pkgs.k8s.io visto che i vecchi repo Google sono deprecati).

sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Aggiunta chiave e repo
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Installazione e Blocco versione (così apt upgrade non sfascia il cluster)
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

4. Inizializzazione del Cluster
Impostazione Hostname
Master: sudo hostnamectl set-hostname alessandro

Worker: sudo hostnamectl set-hostname marilena

Init del Control Plane (SOLO su alessandro)
Uso il CIDR 192.168.0.0/16 perché è il range predefinito richiesto dal manifesto di Calico.

sudo sysctl -w net.ipv4.ip_forward=1
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=192.168.1.43

Finita la procedura, mi salvo la config di kubectl per l'utente locale:

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

Rete Pod (Calico). Senza CNI i nodi restano bloccati su NotReady. Applico subito Calico dal master:

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/m

Unione del Worker (SOLO su marilena)
Sulla macchina worker eseguo il comando di join prendendo token ed hash stampati a fine kubeadm init:

sudo sysctl -w net.ipv4.ip_forward=1
sudo kubeadm join 192.168.1.43:6443 --token <IL_TUO_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<IL_TUO_HASH>

  Tornando sul master verifico con kubectl get nodes che entrambi i nodi siano nello stato Ready.

5. Test rapido del deployment
Per testare che la rete e la NodePort funzionino correttamente, creo una risorsa Nginx al volo:

kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --type=NodePort --port=80

# Controllo lo stato del pod e l'IP del nodo dove gira
kubectl get pods -o wide

# Verifico la porta casuale assegnata (es. 31234)
kubectl get svc nginx

# Test rapido puntando all'IP del worker
curl http://192.168.1.44:<LA_TUA_NODE_PORT>

# Provo a scalare a 2 pod
kubectl scale deployment nginx --replicas=2

6. Monitoraggio HTTPS (Helm + Prometheus + Grafana + Ingress)
Installo Helm (sul master)

curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

Certificato Self-Signed per TLS
Creo un secret con certificato locale che include gli IP dei due nodi nei SAN:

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

  Installo lo Stack Prometheus

  helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword="la_tua_password"

  Ingress NGINX (versione Bare-Metal)
Uso il manifesto specifico per ambienti bare-metal:

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/baremetal/deploy.yaml

Configuro la risorsa Ingress per Grafana :

kubectl apply -f - <<'EOF'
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
EOF

Ora Grafana è visibile su [https://192.168.1.43](https://192.168.1.43):<PORTA_HTTPS_INGRESS> usando le credenziali admin / la_tua_password.

7. Gestione Log: Loki & Promtail
Deploy via Helm
Bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=false


Configuro il Datasource Loki in automatico per Grafana
Per evitare di configurare Loki a mano dentro la UI di Grafana, applico questa ConfigMap:

kubectl apply -f - <<'EOF'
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
EOF

Cheat-Sheet rapido per le query LogQL (sezione Explore su Grafana)
Log di tutto il namespace: {namespace="monitoring"}

Log filtrati per nodo: {node_name="marilena"}

Cerca errori ignorando maiuscole/minuscole: {namespace="monitoring"} |= "(?i)error"

Log del pod Grafana: {pod=~"prometheus-stack-grafana-.*"}

Rimuovi rumore (INFO e debug): {namespace="monitoring"} != "INFO" != "debug"
