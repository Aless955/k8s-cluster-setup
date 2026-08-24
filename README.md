# Kubernetes v1.30 Bare-Metal Cluster Setup

Guida passo-passo per la configurazione di un cluster Kubernetes multi-nodo (1 Control Plane, 1 Worker) con runtime `containerd`, CNI Calico, Helm, Ingress NGINX, Prometheus/Grafana e Loki per i log.

---

## 📌 Architettura del Cluster

* **Server Master (Control Plane):** `192.168.1.43` (Hostname: `alessandro`)
* **Server Worker (Nodo di calcolo):** `192.168.1.44` (Hostname: `marilena`)
* **Versione Kubernetes:** `v1.30`

---

## 🛠️ 1. Preparazione dei Nodi

Prima di installare qualsiasi componente, disattiviamo lo swap e configuriamo il kernel Linux per gestire correttamente il traffico di rete dei container.

> **Esegui questi comandi sia su `alessandro` che su `marilena`:**

```bash
# 1. Spegni lo swap immediatamente
sudo swapoff -a

# 2. Disattiva lo swap permanentemente (commenta le righe in fstab)
sudo sed -i '/ swap / s/^/#/' /etc/fstab
sudo sed -i '/swap.img/ s/^/#/' /etc/fstab

# 3. Attiva i moduli di kernel necessari a Kubernetes
sudo tee /etc/modules-load.d/k8s.conf <<EOF # ## ### (bridge --- --system /etc/sysctl.d/k8s.conf 2. 4. 5. <<EOF Applica Configura Configurazione Containerd EOF Installazione K8s Strumenti ``` br_netfilter di e i ip_forward) le modifiche modprobe net.bridge.bridge-nf-call-ip6tables="1" net.bridge.bridge-nf-call-iptables="1" net.ipv4.ip_forward="1" overlay parametri rete subito sudo sysctl tee 📦> **Esegui sia su `alessandro` che su `marilena`:**

```bash
# 1. Aggiorna i pacchetti e installa containerd
sudo apt-get update
sudo apt-get install -y containerd

# 2. Crea la cartella e genera la configurazione di default
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# 3. Imposta systemd come gestore dei cgroups (fondamentale per k8s)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# 4. Riavvia e attiva il servizio
sudo systemctl restart containerd
sudo systemctl enable containerd

Installazione Kubelet, Kubeadm e Kubectl
Esegui sia su alessandro che su marilena:

# 1. Installa i prerequisiti
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 2. Aggiungi la chiave GPG e il repository ufficiale di Kubernetes (v1.30)
sudo mkdir -p /etc/apt/keyrings
curl -fsSL [https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key](https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key) | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] [https://pkgs.k8s.io/core:/stable:/v1.30/deb/](https://pkgs.k8s.io/core:/stable:/v1.30/deb/) /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 3. Installa i pacchetti e bloccali per evitare aggiornamenti automatici
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

Inizializzazione e Configurazione del Cluster
Impostazione Hostname
Sul Master (192.168.1.43):

Bash
sudo hostnamectl set-hostname alessandro
Sul Worker (192.168.1.44):

Bash
sudo hostnamectl set-hostname marilena

Inizializzazione Master
Esegui esclusivamente su alessandro (192.168.1.43):

Bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=192.168.1.43
Al termine dell'inizializzazione, per iniziare a usare kubectl:

Bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g)$HOME/.kube/config

Installazione Rete Pod (Calico)
Esegui sul Master (alessandro):

Bash
kubectl apply -f [https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml](https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml)

Unione del Nodo Worker
Esegui sul Worker (marilena):

(Sostituisci <IL_TUO_TOKEN> e <IL_TUO_HASH> con i valori ottenuti da kubeadm init sul master)

Bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo kubeadm join 192.168.1.43:6443 --token <IL_TUO_TOKEN> \
  --discovery-token-ca-cert-hash sha256:<IL_TUO_HASH>
Verifica dello Stato del Cluster
Esegui sul Master (alessandro):

Bash
kubectl get nodes

 Test di Distribuzione, Routing e ScalabilitàEsegui tutti i comandi sul Master (alessandro):Bash# 1. Crea il deployment di Nginx
kubectl create deployment nginx --image=nginx

# 2. Esponi il deployment tramite NodePort
kubectl expose deployment nginx --type=NodePort --port=80

# 3. Controlla lo stato e su quale nodo sta girando il Pod
kubectl get pods -o wide

# 4. Scopri la porta NodePort assegnata (es. 32045)
kubectl get svc nginx

# 5. Testa la raggiungibilità tramite l'IP del worker e la porta trovata
curl [http://192.168.1.44](http://192.168.1.44):<LA_TUA_NODE_PORT>

# 6. Test di scalabilità (aumenta le repliche a 2)
kubectl scale deployment nginx --replicas=2
kubectl get pods -o wide
📊 5. Monitoraggio in HTTPS (Prometheus, Grafana & NGINX Ingress)Passo 1: Installare HelmBashcurl [https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3](https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3) | bash
helm repo add prometheus-community [https://prometheus-community.github.io/helm-charts](https://prometheus-community.github.io/helm-charts)
helm repo update
Passo 2: Generare Certificato TLS Auto-firmatoBash# 1. Crea il namespace dedicato al monitoraggio
kubectl create namespace monitoring

# 2. Genera la chiave privata e il certificato (valido 365 giorni) con SAN per gli IP locali
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout grafana-local.key \
  -out grafana-local.crt \
  -subj "/CN=192.168.1.43" \
  -addext "subjectAltName=IP:192.168.1.43,IP:192.168.1.44"

# 3. Salva il certificato dentro un Secret di Kubernetes
kubectl create secret tls grafana-tls-secret \
  --cert=grafana-local.crt \
  --key=grafana-local.key \
  -n monitoring

Passo 3: Installare lo Stack di Monitoraggio

Bash
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword="la_tua_password"

Verifica lo stato dei pod (attendi 1-2 minuti):

Bash
kubectl get pods -n monitoring

Passo 4: Installare NGINX Ingress Controller

Bash
kubectl apply -f [https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/baremetal/deploy.yaml](https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/baremetal/deploy.yaml)

Verifica i pod e scopri la porta NodePort assegnata (prendi nota della porta legata alla 443):

Bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx ingress-nginx-controller

Passo 5: Configurare l'Ingress TLS per Grafana
Bash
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
Accesso a GrafanaURL di accesso: https://192.168.1.43:30613 (o https://192.168.1.44:30613)
Username: adminPassword: la_tua_password🪵

6. Configurazione Loki & Promtail per i LogPasso 1: Installare Loki Stack via Helm

Bash
helm repo add grafana [https://grafana.github.io/helm-charts](https://grafana.github.io/helm-charts)
helm repo update

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=false
Verifica che il pod di Loki e i pod di Promtail siano in stato Running:Bashkubectl get pods -n monitoring | grep -E "loki|promtail"
Passo 2: Creare la Data Source in Grafana via KubernetesBashkubectl apply -f - <<'EOF'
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
      url: [http://loki.monitoring.svc.cluster.local:3100](http://loki.monitoring.svc.cluster.local:3100)
      isDefault: false
      jsonData:
        maxLines: 1000
        httpHeaderName1: "X-Scope-OrgID"
      secureJsonData:
        httpHeaderValue1: "fake"
EOF


Obiettivo,Query LogQL
Log di un intero namespace,"{namespace=""monitoring""}"
Log di un nodo specifico,"{node_name=""marilena""}"
Cercare errori (case-insensitive),"{namespace=""monitoring""} |= ""(?i)error"""
Filtrare per Pod specifico,"{pod=~""prometheus-stack-grafana-.*""}"
Escludere messaggi di INFO/Debug,"{namespace=""monitoring""} != ""INFO"" != ""debug"""
