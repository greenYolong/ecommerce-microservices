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


## Phase 3 - Création du cluster Kubernetes local

```bash
minikube start --driver=docker
```
Démarrage réussi (image de base `kicbase`, préchargement Kubernetes v1.37.0).

```
kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   32s   v1.37.0

kubectl get pods -A
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
kube-system   coredns-559f6c778d-46m5x           1/1     Running   0          24s
kube-system   etcd-minikube                      1/1     Running   0          30s
kube-system   kindnet-krxvf                      1/1     Running   0          24s
kube-system   kube-apiserver-minikube            1/1     Running   0          31s
kube-system   kube-controller-manager-minikube   1/1     Running   0          30s
kube-system   kube-proxy-vh6zf                   1/1     Running   0          24s
kube-system   kube-scheduler-minikube            1/1     Running   0          31s
kube-system   storage-provisioner                1/1     Running   0          29s
```

- **Rôle du control plane** : c'est lui qui porte `kube-apiserver` (point d'entrée de toutes les commandes `kubectl`), `etcd` (la base de données d'état du cluster), `kube-scheduler` (décide sur quel nœud placer chaque nouveau Pod) et `kube-controller-manager` (fait converger l'état réel vers l'état désiré — relance un Pod manquant, etc.). Ici, Minikube fait tourner le control plane **et** les charges de travail applicatives sur le même unique nœud `minikube`.
- **Pourquoi un cluster Minikube local convient pour ce TD** : pas besoin de plusieurs machines ni de la haute disponibilité pour apprendre à écrire des manifests et observer le comportement de Kubernetes (Deployments, Services, scaling, probes...) — un seul nœud suffit à reproduire fidèlement les concepts, pour un coût et une complexité d'installation minimes. La contrepartie (un seul point de défaillance, pas de vraie répartition de charge entre nœuds) est développée en phase 11.

## Phase 4 - Installation et utilisation du Kubernetes Dashboard

```bash
minikube addons enable dashboard
minikube addons enable metrics-server   # pour les métriques CPU/mémoire, utile en phase 11
minikube dashboard --url
```

- **Vues identifiées** dans le menu de gauche : *Workloads* (Deployments, Pods, Replica Sets, Stateful Sets...), *Service* (Services, Ingresses), *Config and Storage* (Config Maps, Secrets, Persistent Volume Claims, Storage Classes) — exactement les ressources qu'on va créer dans les phases suivantes.
- **Capture de l'état initial du cluster** (rien n'est encore déployé, namespace `default` vide) :

![État initial du Dashboard Kubernetes, namespace default vide](screens/web/dashboardInitial.jpg)

- **Ce que le Dashboard apporte au diagnostic** (question posée par l'énoncé) : une vue d'ensemble immédiate de l'état *Ready*/`Running`/`CrashLoopBackOff` de chaque Pod sans avoir à enchaîner des `kubectl get` par type de ressource ; l'inspection en un clic des logs et des événements d'un Pod (équivalent visuel de `kubectl describe pod` et `kubectl logs`) ; la liste des Services et de leurs endpoints pour vérifier qu'un Service cible bien les bons Pods (les *selectors* matchent les *labels*) ; et les Secrets/ConfigMaps/PVC regroupés, pratique pour vérifier qu'une ressource référencée existe bien avant de chercher plus loin pourquoi un Pod ne démarre pas.

## Phase 5 - Préparation des images Docker pour Minikube

```bash
minikube image load catalogue-service:1.0
minikube image load commande-service:1.0
minikube image load paiement-service:1.0
minikube image load gateway-service:1.0
minikube image load discovery-service:1.0
minikube image load config-service:1.0
```
```
minikube image ls
docker.io/library/commande-service    1.0   199MB
docker.io/library/config-service      1.0   162MB
docker.io/library/catalogue-service   1.0   199MB
docker.io/library/gateway-service     1.0   168MB
docker.io/library/paiement-service    1.0   199MB
docker.io/library/discovery-service   1.0   175MB
```

- **Tags utilisés dans les futurs manifests** : `catalogue-service:1.0`, `commande-service:1.0`, `paiement-service:1.0`, `gateway-service:1.0`, `discovery-service:1.0`, `config-service:1.0` — les mêmes que construits au TD1, sans registre distant.
- **Pourquoi Kubernetes ne peut pas toujours utiliser directement une image du Docker Engine de l'hôte** (question de l'énoncé) : Minikube avec le driver Docker fait tourner le nœud Kubernetes **dans un conteneur** (`minikube`, basé sur `kicbase`), qui a son propre démon de conteneurs interne et son propre espace de stockage d'images — complètement séparé du Docker Engine de la machine hôte. Une image construite avec `docker build` sur l'hôte n'existe donc, par défaut, que dans le stockage de l'hôte ; le nœud Kubernetes ne la « voit » pas. Il faut soit l'y copier explicitement (`minikube image load`, ce qu'on vient de faire), soit la publier sur un registre (Docker Hub, registre privé...) que le cluster pourra ensuite tirer avec un `pull` classique — c'est la bonne approche dès qu'il y a plusieurs nœuds, puisque charger une image sur un seul nœud ne la rend pas disponible sur les autres.
