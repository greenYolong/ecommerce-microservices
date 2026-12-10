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

## Phase 6 - Création des manifests Kubernetes des six microservices

Un dossier par service dans `k8s/` (`k8s/<service>/deployment.yaml` + `service.yaml`), adapté à chaque application (nom, image, port, variables) plutôt qu'un manifest unique recopié :

| Application | Image | Port | Fichiers |
|---|---|---:|---|
| `discovery-service` | `discovery-service:1.0` | 8761 | [k8s/discovery-service/](k8s/discovery-service/) |
| `config-service` | `config-service:1.0` | 8888 | [k8s/config-service/](k8s/config-service/) |
| `catalogue-service` | `catalogue-service:1.0` | 8081 | [k8s/catalogue-service/](k8s/catalogue-service/) |
| `commande-service` | `commande-service:1.0` | 8082 | [k8s/commande-service/](k8s/commande-service/) |
| `paiement-service` | `paiement-service:1.0` | 8083 | [k8s/paiement-service/](k8s/paiement-service/) |
| `gateway-service` | `gateway-service:1.0` | 9000 | [k8s/gateway-service/](k8s/gateway-service/) |

Chaque `Deployment` définit `metadata.name`, un label `app: <service>`, `spec.selector.matchLabels` identique au label du template (sinon le Deployment ne reconnaît pas ses propres Pods — voir plus bas), `replicas: 1` pour l'instant, l'image et son `containerPort`. `imagePullPolicy: Never` partout : les images ne sont chargées que localement dans Minikube (phase 5), il ne faut pas que Kubernetes tente de les tirer d'un registre distant. Chaque Service est de type `ClusterIP` (communication interne uniquement) ; seul `gateway-service` sera exposé à l'extérieur, mais pas encore à ce stade (phase 10).

**Variables d'environnement** : `EUREKA_URL` et `CONFIG_URL` utilisent les noms DNS Kubernetes des Services (`http://discovery-service:8761/eureka/`, `http://config-service:8888`) plutôt que `localhost` — un Service Kubernetes crée justement une entrée DNS interne portant son nom, résolue automatiquement dans tout le namespace.

**Probes** : `readinessProbe`/`livenessProbe` sur `/actuator/health/readiness` et `/actuator/health/liveness` — ces deux endpoints Actuator spécifiques aux probes Kubernetes s'activent automatiquement dès que Spring Boot détecte qu'il tourne dans un Pod (variable d'environnement `KUBERNETES_SERVICE_HOST`, injectée par Kubernetes lui-même), sans configuration supplémentaire côté application.

**Bug rencontré et corrigé** : `SPRING_PROFILES_ACTIVE=kubernetes` a été ajouté par réflexe sur les 6 services (demandé par l'énoncé), mais a fait planter `config-service` en boucle (`CrashLoopBackOff`) — "*You need to configure a uri for the git repository*". Cause : `config-service` a besoin du profil `native` pour lire sa configuration locale (TD1, partie 9) ; une variable d'environnement `SPRING_PROFILES_ACTIVE` **remplace** le profil actif plutôt que de s'y ajouter, et sans profil `native`, Spring Cloud Config Server retombe sur son comportement par défaut (dépôt Git), jamais configuré ici. Correction : retirer `SPRING_PROFILES_ACTIVE` du Deployment de `config-service` (le profil reste fixé dans son `application.properties`, comme avant) ; les 5 autres services n'ont pas ce conflit, `kubernetes` y reste comme simple variable informative sans effet fonctionnel.

**Testé** : `discovery-service`, `config-service` et `gateway-service` déployés et `1/1 Running` ; les manifests de `catalogue-service`, `commande-service` et `paiement-service` sont validés par `kubectl apply --dry-run=client` (syntaxe correcte), mais leur déploiement réel est repoussé à la phase 9 : il leur manque encore la configuration de base de données, ajoutée en phase 8.
```
kubectl get pods,svc
NAME                                     READY   STATUS    RESTARTS   AGE
pod/config-service-77b8d4bd65-x84kl      1/1     Running   0          81s
pod/discovery-service-7c5dddf4b9-w4gcw   1/1     Running   0          2m53s
pod/gateway-service-76c6976967-lw96d     1/1     Running   0          24s

NAME                        TYPE        CLUSTER-IP       PORT(S)
service/config-service      ClusterIP   10.103.56.46     8888/TCP
service/discovery-service   ClusterIP   10.106.247.149   8761/TCP
service/gateway-service     ClusterIP   10.110.50.129    9000/TCP
```

**Questions de l'énoncé :**
- **Deployment vs Pod vs Service vs Ingress** : un **Pod** est la plus petite unité déployable (un ou plusieurs conteneurs partageant réseau et stockage) — en pratique jetable, recréé avec une nouvelle identité (IP incluse) à chaque remplacement. Un **Deployment** ne contient aucun conteneur lui-même : c'est un contrôleur qui décrit l'état désiré (quelle image, combien de répliques) et fait en sorte que le nombre de Pods réel corresponde toujours à ce nombre, en les recréant automatiquement en cas de panne. Un **Service** donne une adresse réseau stable (ClusterIP) et un nom DNS à un ensemble de Pods équivalents, puisque les Pods eux-mêmes changent d'IP à chaque recréation — c'est lui qui permet à `commande-service` de joindre `catalogue-service` sans jamais connaître l'IP réelle d'un Pod. Un **Ingress** est encore au-dessus : une règle de routage HTTP(S) qui expose un ou plusieurs Services à l'extérieur du cluster selon le nom d'hôte ou le chemin de la requête (fait en phase 10).
- **Pourquoi les labels doivent correspondre aux selectors** : un Service et un Deployment ne « connaissent » pas directement leurs Pods par leur nom : ils les retrouvent dynamiquement via un `selector` qui filtre sur les `labels` posés sur les Pods. Si un label est modifié ou mal recopié par rapport au selector, le Service ne trouve plus aucun endpoint (trafic perdu, silencieusement) et le Deployment ne reconnaît plus ses propres Pods comme siens — il irait jusqu'à en recréer de nouveaux indéfiniment, croyant qu'aucun n'existe encore.
