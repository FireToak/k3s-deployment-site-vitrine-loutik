# 📝 Déploiement Kubernetes (K3s) - Site Vitrine Loutik

Ce dépôt contient les manifestes "Infrastructure as Code" pour déployer le **site vitrine Loutik.fr** sur un cluster **K3s**.

L'architecture met en œuvre un déploiement automatisé avec gestion du routage via Traefik et mise à jour continue via Keel.

## 🏗️ Architecture Technique

Le déploiement orchestre les composants suivants :

* **Application :** Site vitrine Loutik (conteneur web)
* **Image :** `ghcr.io/firetoak/site-vitrine-loutik:latest`
* **Ingress Controller :** Traefik (Gestion du trafic entrant via `IngressRoute`)
* **Auto-déploiement :** Keel (Polling toutes les 5 minutes pour détecter les nouvelles versions)
* **Domaine :** www.loutik.fr

## 📂 Structure du dépôt

* [`namespace.yml`](namespace.yml) : Définition du namespace `site-internet`
* [`site-vitrine-loutik.yaml`](site-vitrine-loutik.yaml) : Deployment et Service de l'application
* [`ingress.yaml`](ingress.yaml) : Configuration du routage Traefik
* [`readme.md`](readme.md) : Documentation du projet

## 🚀 Prérequis

* Un cluster Kubernetes fonctionnel (testé sur K3s)
* Traefik installé comme Ingress Controller
* Keel installé pour l'auto-déploiement
* Un nom de domaine `www.loutik.fr` configuré pointant vers le cluster

## 🛠️ Installation

1.  **Cloner le dépôt :**
    ```bash
    git clone https://github.com/FireToak/k3s-deployment-site-vitrine-loutik.git
    cd k3s-deployment-site-vitrine-loutik
    ```

2.  **Créer le namespace :**
    ```bash
    kubectl apply -f namespace.yml
    ```

3.  **Déployer l'application :**
    ```bash
    kubectl apply -f site-vitrine-loutik.yaml
    ```

4.  **Configurer le routage :**
    ```bash
    kubectl apply -f ingress.yaml
    ```

5.  **Vérification :**
    ```bash
    kubectl get pods -n site-internet
    kubectl get svc -n site-internet
    kubectl get ingressroute -n site-internet
    ```

## ⚙️ Configuration

### Ressources allouées
- **Limits :** 512Mi RAM / 500m CPU
- **Requests :** 128Mi RAM / 250m CPU

### Politique Keel
- **Policy :** `force` (force la mise à jour)
- **Trigger :** `poll` (vérification périodique)
- **Schedule :** `@every 5m` (toutes les 5 minutes)

## 👤 Auteur

**Louis MEDO** - *Passionné par l'administration système ❤️*