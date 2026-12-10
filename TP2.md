# TD N°2 — Déploiement Kubernetes avec Minikube

Suite du TD n°1 : les six microservices (`discovery-service`, `config-service`, `catalogue-service`, `commande-service`, `paiement-service`, `gateway-service`) issus de la migration sont repris tels quels et déployés sur un cluster Kubernetes local (Minikube), sans réécrire le code métier.

## Phase 1 - Analyse de l'architecture issue du TD n°1

- **Les six applications sont bien présentes**, chacune avec son propre `pom.xml`, sa configuration (via `config-service`, voir TD1 partie 9) et son image Docker indépendante (TD1 partie 13) : `discovery-service:1.0`, `config-service:1.0`, `catalogue-service:1.0`, `commande-service:1.0`, `paiement-service:1.0`, `gateway-service:1.0`.
- **Schéma de l'architecture cible dans Kubernetes** :

```mermaid
flowchart TB
    client([Client])
    ing["Ingress<br/>gateway.local"]

    subgraph ns["Namespace par défaut"]
        direction TB

        subgraph infra["Infrastructure"]
            direction LR
            cm["ConfigMap<br/>(params non sensibles)"]
            sec["Secrets<br/>(mots de passe DB)"]
        end

        pd["Pod discovery-service<br/>Deployment, Service ClusterIP :8761"]
        pc["Pod config-service<br/>Deployment, Service ClusterIP :8888"]
        pg["Pod gateway-service<br/>Deployment, Service ClusterIP :9000"]

        subgraph metier["Services métier"]
            direction LR
            pcat["Pod catalogue-service<br/>Service ClusterIP :8081"]
            pcmd["Pod commande-service<br/>Service ClusterIP :8082"]
            ppai["Pod paiement-service<br/>Service ClusterIP :8083"]
        end

        subgraph data["Bases de données"]
            direction LR
            dbcat[("Pod catalogue-db<br/>+ PVC")]
            dbcmd[("Pod commande-db<br/>+ PVC")]
            dbpai[("Pod paiement-db<br/>+ PVC")]
        end
    end

    client --> ing --> pg
    pg -- "lb via Service" --> pcat
    pg -- "lb via Service" --> pcmd
    pg -- "lb via Service" --> ppai
    pcmd -- "Feign" --> pcat
    ppai -- "Feign" --> pcmd
    pg & pcat & pcmd & ppai -. "enregistrement" .-> pd
    pg & pcat & pcmd & ppai -. "config au démarrage" .-> pc
    pcat --> dbcat
    pcmd --> dbcmd
    ppai --> dbpai
    cm -.-> pcat & pcmd & ppai & pg
    sec -.-> dbcat & dbcmd & dbpai & pcat & pcmd & ppai
```

- **Différences entre Docker Compose (TD1) et Kubernetes (TD2)** :

| | Docker Compose | Kubernetes |
|---|---|---|
| Unité de base | Conteneur, géré directement | Pod (un ou plusieurs conteneurs), géré par un Deployment |
| Redémarrage après panne | `restart:` au niveau du conteneur, sur le même hôte | Le Deployment recrée un nouveau Pod, potentiellement sur un autre nœud |
| Montée en charge | Manuelle, pas de notion de réplique native (il faut dupliquer le service dans le fichier) | `replicas:` + `kubectl scale`, le Service répartit automatiquement entre les Pods |
| Découverte réseau | DNS interne du projet Compose (nom du service) | DNS interne du cluster (`<service>.<namespace>.svc.cluster.local`, ou juste `<service>` dans le même namespace) |
| Configuration/secrets | Variables d'environnement en clair dans le `.yml` | `ConfigMap` (non sensible) et `Secret` (sensible, encodé) séparés du manifest de déploiement |
| Démarrage conditionnel | `depends_on` + `healthcheck` (fait au TD1 partie 17) | `readinessProbe`/`livenessProbe` + le Service ne route que vers les Pods *Ready* |
| Portée | Un seul hôte Docker | Un cluster, potentiellement plusieurs nœuds (ici un seul avec Minikube) |
| Exposition externe | Ports publiés directement (`ports:`) | `Service` (ClusterIP interne) + `Ingress`/`NodePort` pour l'extérieur, une couche de plus |

Globalement, Compose orchestre des conteneurs sur une seule machine ; Kubernetes orchestre des Pods sur un cluster, avec une notion de état désiré (le *control plane* corrige en continu les écarts), de scaling et de découverte réseau standardisés — plus de concepts, plus de fichiers, mais une plateforme pensée pour la production et plusieurs machines, pas juste pour le poste de développement.

## Phase 2 - Préparation de l'environnement Kubernetes

- **Outils installés et vérifiés** :
```bash
docker --version
# Docker version 29.9.2, build a82e528
minikube version
# minikube version: v1.39.0
kubectl version --client
# Client Version: v1.37.4
```
`kubectl` et `minikube` ont été téléchargés en binaires officiels (`dl.k8s.io` et les releases GitHub de `kubernetes/minikube`), somme de contrôle SHA-256 vérifiée avant installation — même démarche que pour le JDK et Maven au TD1.
- **Docker fonctionne**, et les 6 images du TD1 sont reconstruites et disponibles :
```
catalogue-service:1.0
commande-service:1.0
config-service:1.0
discovery-service:1.0
gateway-service:1.0
paiement-service:1.0
```
- **Mode d'exécution choisi : driver Docker sur l'hôte**, avec le moteur Docker natif (contexte `default`), pas Docker Desktop. Deux raisons : (1) c'est le mode recommandé par l'énoncé, le plus simple et le mieux supporté par Minikube ; (2) l'alternative (« Minikube dans un conteneur Docker ») imposerait de lancer Minikube **en mode privilégié** à l'intérieur d'un conteneur, ce qui n'apporte rien ici et ajoute un risque pour rien, alors que Docker tourne déjà nativement sur cette machine.
- **Risques de l'option `--privileged`** (question posée par l'énoncé) : un conteneur privilégié a accès à (quasi) tous les périphériques de l'hôte et peut désactiver les mécanismes d'isolation du noyau (cgroups, capabilities, seccomp/AppArmor) — une évasion du conteneur devient alors une compromission directe de la machine hôte, pas juste du conteneur. C'est strictement nécessaire pour faire tourner un *mini-cluster Kubernetes* (qui lui-même lance des conteneurs) à l'intérieur d'un conteneur, mais ça revient à supprimer une grande partie de l'intérêt de la conteneurisation (l'isolation) pour la durée du TD. Éviter cette option quand, comme ici, le driver Docker direct suffit.

