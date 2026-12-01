# ☸️ Kubernetes Cluster on Azure (IaC & Automation)

Ce projet a pour objectif le déploiement et l'administration automatisée d'un cluster **Kubernetes multi-nœuds auto-hébergé** (vanilla Kubernetes) sur l'infrastructure Cloud **Microsoft Azure**.

L'approche adoptée repose sur les principes **DevOps & Infrastructure as Code (IaC)**, avec une séparation stricte entre :
1. **Le provisioning de l'infrastructure Cloud** avec **Terraform**.
2. **L'automatisation et la configuration logicielle** avec **Ansible**.

Le cluster est ensuite intégré à Azure (Services `LoadBalancer` via l'**Azure Cloud Controller Manager**) et expose des applications web avec deux **Ingress Controllers** (**Traefik** et **F5 NGINX**) déployés par **Helm**.

---

## 📌 Sommaire
- [Vue d'ensemble de l'Architecture](#-vue-densemble-de-larchitecture)
- [Topologie Réseau & Sécurité](#-topologie-réseau--sécurité)
- [Structure du Projet](#-structure-du-projet)
- [Phase 1 : Provisioning & Configuration du Cluster](#-phase-1--provisioning--configuration-du-cluster)
  - [1. Provisioning IaaS avec Terraform](#1-provisioning-iaas-avec-terraform)
  - [2. Configuration & Bootstrap K8s avec Ansible](#2-configuration--bootstrap-k8s-avec-ansible)
- [Phase 2 : Intégration Azure et LoadBalancer (CCM)](#-phase-2--intégration-azure-et-loadbalancer-ccm)
- [Phase 3 : Ingress Controllers (Traefik & F5 NGINX)](#-phase-3--ingress-controllers-traefik--f5-nginx)
- [Labs Kubernetes (dossier deploiment)](#-labs-kubernetes-dossier-deploiment)
- [Déploiement pas-à-pas (Quickstart)](#-déploiement-pas-à-pas-quickstart)
- [Vérification du Cluster](#-vérification-du-cluster)
- [Feuille de Route (Phases Suivantes)](#-feuille-de-route-phases-suivantes)

---

## 🏗️ Vue d'ensemble de l'Architecture

L'infrastructure actuelle se compose de **3 machines virtuelles** sous Ubuntu 24.04 LTS hébergées sur Azure dans la région `polandcentral` :

| Rôle | Nom VM | IP Privée | IP Publique | Taille Azure | Rôle K8s |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `control-plane` | `10.0.1.4` | **Oui** (IP Statique) | `Standard_B2als_v2` | Master / API Server / Bastion SSH |
| **Worker Node 1** | `worker-1` | `10.0.1.5` | Non (Subnet privé) | `Standard_B2als_v2` | Nœud de travail (Workloads) |
| **Worker Node 2** | `worker-2` | `10.0.1.6` | Non (Subnet privé) | `Standard_B2als_v2` | Nœud de travail (Workloads) |

Composants du cluster : Kubernetes `v1.37` (kubeadm), runtime `containerd`, CNI **Flannel** (`10.244.0.0/16`), **Azure CCM** (Phase 2), **Traefik** et **F5 NGINX** (Phase 3).

---

## 🌐 Topologie Réseau & Sécurité

```text
               [ Machine d'administration locale ]
                               |
                        SSH (Port 22)
                               v
+----------------------- Azure VNet (10.0.0.0/16) -------------------------+
|                                                                          |
|  [ NSG: nsg-shared ] -> Règle entrante : Port 22 (SSH) uniquement        |
|                                                                          |
|  +------------------ Subnet Privé (10.0.1.0/24) ----------------------+  |
|  |                                                                    |  |
|  |  +-------------------------+                                       |  |
|  |  |      control-plane      | <=== Public IP (pip-k8s-master)       |  |
|  |  |        10.0.1.4         |      (Sert de Bastion / ProxyJump)    |  |
|  |  +-------------------------+                                       |  |
|  |          |               |                                         |  |
|  |     ProxyJump (SSH)  ProxyJump (SSH)                               |  |
|  |          v               v                                         |  |
|  |  +---------------+  +---------------+                              |  |
|  |  |   worker-1    |  |   worker-2    |                              |  |
|  |  |   10.0.1.5    |  |   10.0.1.6    |                              |  |
|  |  +---------------+  +---------------+                              |  |
|  |                                                                    |  |
|  |  Pods Network (Flannel CNI) : 10.244.0.0/16                        |  |
|  +--------------------------------------------------------------------+  |
+--------------------------------------------------------------------------+
```

> Les adresses publiques des Services `LoadBalancer` (Phases 2 et 3) sont créées dynamiquement par Azure, en plus de l'IP du `control-plane`.

### Principes de sécurité appliqués :
- **Surface d'attaque minimale** : Seul le `control-plane` possède une adresse IP publique pour l'administration. Les deux nœuds workers n'ont aucune IP publique et résident exclusivement dans le sous-réseau privé.
- **Filtrage NSG (Network Security Group)** : Le NSG `nsg-shared` n'autorise que le trafic **SSH (port 22)** entrant depuis l'extérieur ; les règles des Services `LoadBalancer` sont gérées par l'Azure CCM.
- **Accès Bastion / ProxyJump** : L'administration et le provisioning Ansible des workers s'effectuent via un rebond SSH automatique (`ProxyJump`) à travers le `control-plane`.
- **Moindre privilège** : le CCM s'authentifie avec une **identité managée** dont le rôle personnalisé est limité au Resource Group du lab.
- **Secrets** : les variables sensibles Ansible sont chiffrées avec **Ansible Vault** ; `*.key` et `*.crt` sont ignorés par Git.

---

## 📂 Structure du Projet

```text
.
├── IaC-provisionement/           # Provisioning de l'infrastructure Azure (Terraform)
│   ├── provider.tf               # Provider AzureRM
│   ├── variables.tf              # Déclaration des variables (VNet, CIDR, VMs, specs)
│   ├── main.tf                   # Resource Group global
│   ├── network.tf                # VNet, Subnet, Public IP, NSG association
│   ├── security.tf               # Règles NSG (port 22 SSH)
│   ├── compute.tf                # Interfaces réseau (NIC) et VMs Linux (+ identité managée)
│   ├── identity.tf               # Identité managée, rôle personnalisé, attribution (CCM)
│   └── outputs.tf                # Sorties (IPs, identifiants de l'identité managée)
│
├── IaC-configuration/            # Automatisation logicielle & K8s (Ansible)
│   ├── ansible.cfg               # Configuration Ansible
│   ├── inventory.example.ini     # Modèle d'inventaire (à copier en inventory.ini)
│   ├── group_vars/
│   │   ├── all/                  # Variables globales (version K8s, CIDR Pods, user, vault)
│   │   └── workers.yml           # Configuration SSH ProxyJump pour les workers
│   ├── playbooks/
│   │   ├── main.yaml             # Préparation commune OS + Runtime containerd + K8s
│   │   ├── control_plane.yml     # Initialisation du Control Plane (kubeadm init)
│   │   ├── network.yml           # Déploiement du CNI Flannel
│   │   ├── worker.yml            # Jonction des workers (kubeadm join) & labellisation
│   │   ├── config-azure-ccm.yml  # Azure Cloud Controller Manager (Phase 2)
│   │   ├── verify-ccm-image.yml  # Pré-téléchargement de l'image du CCM
│   │   ├── helm.yml              # Installation du client Helm (Phase 3)
│   │   ├── treafik.yml           # Déploiement de Traefik
│   │   └── nginx-ingress.yml     # Déploiement de F5 NGINX Ingress Controller
│   └── roles/
│       ├── osinit/               # Modules noyau (overlay, br_netfilter), sysctl
│       ├── containerd/           # Runtime CRI containerd + cgroup driver systemd
│       ├── kubernetes_common/    # Dépôts officiels pkgs.k8s.io, kubelet, kubeadm
│       ├── control_plane/        # Installation kubectl et bootstrap cluster
│       ├── flannel/              # Application du manifeste CNI Pod Network Flannel
│       ├── azure_ccm/            # kubelet/controller-manager external, azure.json, RBAC, CCM
│       ├── helm-chart/           # Client Helm
│       ├── treafik-ingress/      # Chart Helm Traefik
│       └── nginx-controller/     # Chart Helm F5 NGINX
│
├── deploiment/                   # Manifestes des labs Kubernetes (TP1 à TP5)
└── README.md
```

---

## 🚀 Phase 1 : Provisioning & Configuration du Cluster

### 1. Provisioning IaaS avec Terraform

Le répertoire `IaC-provisionement` automatise le déploiement de toutes les briques Cloud :
- **Resource Group** : `rg-k8s-lab`
- **Réseau Virtuel (VNet)** : Espace d'adressage `10.0.0.0/16`
- **Subnet** : `10.0.1.0/24` rattaché au VNet
- **IP Publique Statique** : Rattachée à la carte réseau (`nic-0`) du `control-plane`
- **Network Security Group** : Règle entrante autorisant uniquement le port 22 TCP (SSH)
- **3 Machines Virtuelles Linux** créées dynamiquement avec injection des clés SSH publiques administratives.
- **Identité managée et rôle** pour le CCM (voir [Phase 2](#-phase-2--intégration-azure-et-loadbalancer-ccm)).

---

### 2. Configuration & Bootstrap K8s avec Ansible

Le répertoire `IaC-configuration` pilote la configuration simultanée et ordonnancée des nœuds :

#### A. Rebond SSH transparent (ProxyJump)
Pour atteindre les nœuds workers sans les exposer publiquement, Ansible utilise `ProxyJump` à travers le `control-plane` (`group_vars/workers.yml`) :

```yaml
ansible_ssh_common_args: >-
  -o StrictHostKeyChecking=no
  -o UserKnownHostsFile=/dev/null
  -o ProxyJump={{ ansible_user }}@{{ hostvars['control-plane']['ansible_host'] }}
```

#### B. Les Rôles Ansible Développés
- **`osinit`** :
  - Activation persistante des modules noyau requis : `overlay` et `br_netfilter`.
  - Configuration `sysctl` (`net.ipv4.ip_forward = 1`, bridge netfilter).
- **`containerd`** :
  - Installation du runtime CRI containerd.
  - Configuration du pilote cgroup vers **systemd** (`SystemdCgroup = true`).
- **`kubernetes_common`** :
  - Ajout du keyring et du dépôt APT officiel Kubernetes (`pkgs.k8s.io`).
  - Installation de `kubeadm` et `kubelet`.
  - Blocage des mises à jour automatiques via `apt-mark hold`.
- **`control_plane`** :
  - Installation de `kubectl`.
  - Initialisation du cluster via `kubeadm init` avec le CIDR Pods et l'adresse IP privée d'écoute.
- **`flannel`** :
  - Déploiement du plugin réseau de pods (CNI) via le manifeste officiel Flannel (`10.244.0.0/16`).
  - Attente du déploiement complet du `DaemonSet`.

#### C. Automatisation de l'adhésion des Workers
Le playbook `playbooks/worker.yml` :
1. Génère dynamiquement une commande de join temporaire sur le master (`kubeadm token create --print-join-command`).
2. Exécute la commande sur chaque nœud worker via Ansible.
3. Applique automatiquement le label Kubernetes `node-role.kubernetes.io/worker=` aux workers.

---

## 🔌 Phase 2 : Intégration Azure et LoadBalancer (CCM)

Sur un cluster `kubeadm` natif, un Service de type `LoadBalancer` reste en `<pending>` : Kubernetes ne sait pas créer seul une IP publique et un équilibreur Azure. L'**Azure Cloud Controller Manager** (`cloud-provider-azure`, image `v1.37.0`) observe ces Services et demande à Azure de créer l'IP publique, le Standard Load Balancer et les règles réseau.

### 1. Terraform : identité et droits (`identity.tf`)

| Ressource | Rôle |
| :--- | :--- |
| `azurerm_user_assigned_identity.azure_ccm` | **Qui es-tu ?** Identité managée rattachée aux 3 VM (bloc `identity` de `compute.tf`) |
| `azurerm_role_definition.azure_ccm` | **Que peux-tu faire ?** Rôle personnalisé `ccm-permisions` : Load Balancers et pools de backend, IP publiques, NIC, VNet et sous-réseaux, VM (lecture), NSG |
| `azurerm_role_assignment.azure_ccm` | **Où ?** Attribue le rôle à l'identité sur le Resource Group |

Les `outputs` exposent `azure_ccm_identity_client_id`, `..._principal_id` et `..._resource_id`. Vérification depuis une VM (service de métadonnées Azure) :

```bash
curl -s -H Metadata:true \
  "http://169.254.169.254/metadata/identity/info?api-version=2018-02-01"
```

### 2. Ansible : rôle `azure_ccm` (`playbooks/config-azure-ccm.yml`)

1. **Préparation des nœuds** : `kubelet` démarre avec `--cloud-provider=external` (tous les nœuds) et `kube-controller-manager` aussi (control plane) : les tâches cloud sont déléguées au CCM.
2. **Déploiement sur Kubernetes** (control plane) : `azure.json` (abonnement, tenant, Resource Group, VNet/subnet, identité, SKU `Standard`, NSG `nsg-shared`) devient le Secret `azure-cloud-config`, puis RBAC et Deployment `cloud-controller-manager` (`kube-system`).

Points de configuration : `--controllers=*,-cloud-node` et `azure_ccm_configure_cloud_routes: false` (le réseau des Pods est géré par Flannel, pas par des routes Azure). Le playbook `verify-ccm-image.yml` pré-télécharge l'image du CCM.

> ⚠️ `azure.json` contient des identifiants Azure (tenant, abonnement, client id) : à traiter comme sensible (Ansible Vault).

---

## 🧭 Phase 3 : Ingress Controllers (Traefik & F5 NGINX)

Un **Ingress Controller** (couche 7) route les requêtes HTTP/HTTPS vers le bon Service selon le **nom d'hôte** et le **chemin**. Il est lui-même exposé par un Service `LoadBalancer` (couche 4, créé par le CCM) ; les Services applicatifs restent en `ClusterIP`.

```text
Client Internet
   -> IP publique Azure + Standard Load Balancer (L4)
   -> Service K8s type LoadBalancer
   -> Pod Traefik ou F5 NGINX (reverse proxy L7)
   -> Service applicatif ClusterIP
   -> Pod applicatif
```

Les deux contrôleurs cohabitent : chacun a sa propre **IngressClass**, sélectionnée par `spec.ingressClassName` dans l'Ingress.

| | Traefik | F5 NGINX |
| :--- | :--- | :--- |
| Playbook / rôle | `treafik.yml` / `treafik-ingress` | `nginx-ingress.yml` / `nginx-controller` |
| Chart Helm | `traefik/traefik` (`traefik.github.io/charts`) | `nginx/nginx-ingress` (`helm.nginx.com/stable`) |
| Namespace | `traefik` | `nginx-ingress` |
| IngressClass | `traefik` (créée à la main) | `nginx` (créée par le chart) |
| `spec.controller` | `traefik.io/ingress-controller` | `nginx.org/ingress-controller` |
| Service du contrôleur | `LoadBalancer` | `LoadBalancer` |

Le client Helm est installé par le rôle `helm-chart` (`playbooks/helm.yml`). Les playbooks Ingress s'exécutent depuis le poste d'administration avec la collection `kubernetes.core` et un `kubeconfig` valide.

Valeurs Helm essentielles :

```yaml
# Traefik (rôle treafik-ingress)
providers:
  kubernetesIngress:
    enabled: true
    ingressClass: traefik
ingressClass:
  enabled: false        # la classe est déclarée à la main
service:
  spec:
    type: LoadBalancer
```

```yaml
# F5 NGINX (rôle nginx-controller)
controller:
  ingressClass:
    name: nginx
  service:
    type: LoadBalancer
```

**Test** (sans DNS public, en envoyant l'en-tête `Host`) :

```bash
curl -i http://<EXTERNAL_IP>/api/v1 -H "Host: <hostname-de-l-ingress>"
```

Un `404` sans en-tête `Host` est normal : la règle Ingress attend un nom d'hôte. **HTTPS** : l'Ingress référence un Secret `kubernetes.io/tls` du même namespace (section `tls`) ; certificat et clé ne sont pas versionnés.

**Pièges à retenir**
- **F5 NGINX** (annotations `nginx.org/`) ≠ **ingress-nginx** communautaire (`nginx.ingress.kubernetes.io/`) : les annotations ne sont pas interchangeables.
- Une IngressClass seule ne déploie aucun contrôleur ; ne pas déclarer deux classes de même nom avec des contrôleurs différents.
- Le dashboard Traefik est activé avec `api.insecure: true` : acceptable en lab uniquement.

---

## 🧪 Labs Kubernetes (dossier deploiment)

Les manifestes des exercices sont rangés par TP, sans détail ici :

| Dossier | Thème |
| :--- | :--- |
| `deploiment/TP1` | Dépannage de Pods et ConfigMap monté en volume (nginx) |
| `deploiment/TP2` | Labels, sélecteurs, annotations et namespaces |
| `deploiment/TP3` | ReplicaSet, Deployment (RollingUpdate, Recreate, rollback) et mini-lab PlayerHub |
| `deploiment/TP4` | Services `ClusterIP`, `NodePort` et `LoadBalancer` (via le CCM) |
| `deploiment/TP5` | Ingress : routage par hôte et chemin, Traefik et F5 NGINX, TLS |
| `deploiment/test-e2e.yml` | Pod de test nginx pour valider le cluster |

---