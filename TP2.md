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

## Phase 7 - Configuration et communication interservices

- **DNS Kubernetes** : déjà fait en phase 6 (`EUREKA_URL`/`CONFIG_URL` pointent sur les noms des Services, pas `localhost`).
- **Enregistrement auprès d'Eureka vérifié** (depuis l'intérieur du cluster, `gateway-service` étant le seul service métier déjà déployé à ce stade) :
```bash
kubectl exec deploy/discovery-service -- curl -s http://localhost:8761/eureka/apps
# {"applications":{...,"application":[{"name":"GATEWAY-SERVICE","instance":[{"status":"UP",...
```
- **Config Server joignable par DNS, routes Gateway conservées** :
```bash
kubectl exec deploy/gateway-service -- curl -s http://config-service:8888/gateway-service/default
# ...routes[0].uri":"lb://catalogue-service", predicates "Path=/api/v1/produits,/api/v1/produits/**"...
```
Les routes `/api/v1/produits`, `/api/v1/commandes`, `/api/v1/paiements` du TD1 sont servies à l'identique — rien n'a été changé côté `config-service`.
- **Appels OpenFeign** : pas encore vérifiables ici, `catalogue-service`/`commande-service`/`paiement-service` ne sont pas encore déployés (il leur manque la base de données, phase 8). Vérification complète reportée à la phase 9.
- **Rôles respectifs** (question de l'énoncé) : le **Service Kubernetes** assure la résolution réseau de bas niveau — un nom DNS stable vers un ou plusieurs Pods, indépendamment de leurs redémarrages. **Eureka** se situe au-dessus, au niveau applicatif : chaque instance s'y enregistre elle-même et y indique son état de santé, ce qui permet à un client (Feign, Gateway) de ne retenir que les instances réellement opérationnelles, et pas seulement « le Pod existe ». **Spring Cloud Gateway** utilise cette information pour router et répartir la charge entre toutes les instances d'un service, par son nom logique, sans jamais connaître d'IP ni de port fixe — exactement le rôle qu'il jouait déjà via Docker Compose au TD1, Kubernetes ne change rien à cette couche applicative.

## Phase 8 - PostgreSQL, configuration et persistance

Une instance PostgreSQL distincte par service métier (`catalogue-db`, `commande-db`, `paiement-db`), conforme à la séparation des données du TD1 (parties 10 et 16) — même principe que la version Docker Compose, transposé en manifests Kubernetes. Pour chaque base, un dossier `k8s/<service>-db/` avec 4 fichiers :

- **`secret.yaml`** : `POSTGRES_USER`/`POSTGRES_PASSWORD` (mots de passe de développement déjà utilisés en clair au TD1 — un cluster Minikube local n'est jamais en contact avec de vrais identifiants de production).
- **`configmap.yaml`** : `POSTGRES_DB` et `DB_URL` (l'URL JDBC ne contient aucun identifiant, elle n'a rien de sensible).
- **`pvc.yaml`** : un `PersistentVolumeClaim` de 1 Gi (`ReadWriteOnce`), sur la `StorageClass` par défaut de Minikube (`standard`, provisioner `k8s.io/minikube-hostpath`).
- **`deployment.yaml`** : image `postgres:17`, `strategy: Recreate` (un seul Pod à la fois sur un volume `ReadWriteOnce`), variables d'environnement tirées du Secret et du ConfigMap (`valueFrom.secretKeyRef`/`configMapKeyRef`), probes `pg_isready`.
- **`service.yaml`** : `ClusterIP`, port `5432`.

Les trois `Deployment` des services métier (`k8s/catalogue-service/`, etc.) sont complétés avec `DB_URL` (depuis le ConfigMap) et `DB_USER`/`DB_PASSWORD` (depuis le Secret) — l'URL JDBC utilise le nom DNS du Service PostgreSQL (`catalogue-db`, etc.), jamais `localhost`.

```bash
kubectl apply -f k8s/catalogue-db/ -f k8s/commande-db/ -f k8s/paiement-db/
kubectl get pods,pvc
# catalogue-db   1/1   Running
# commande-db    1/1   Running
# paiement-db    1/1   Running
# catalogue-db-pvc   Bound   1Gi
# commande-db-pvc    Bound   1Gi
# paiement-db-pvc    Bound   1Gi
```

**Test de persistance (demandé explicitement)** : une table et une ligne de test créées dans `catalogue-db`, puis `kubectl delete pod <pod-catalogue-db>` — le Deployment recrée immédiatement un nouveau Pod (nouveau nom), qui remonte le même volume : la donnée est toujours là.
```bash
kubectl exec deploy/catalogue-db -- psql -U catalogue_user -d catalogue_db \
  -c "CREATE TABLE test_persistance(id serial primary key, msg text); INSERT INTO test_persistance(msg) VALUES ('donnee avant suppression du pod');"
kubectl delete pod catalogue-db-66c596d7f9-srn6c
# ... nouveau pod catalogue-db-66c596d7f9-7l2xk, 1/1 Running
kubectl exec deploy/catalogue-db -- psql -U catalogue_user -d catalogue_db -c "SELECT * FROM test_persistance;"
# 1 | donnee avant suppression du pod
```

**Questions de l'énoncé :**
- **À quoi servent PVC, Secret et ConfigMap** : un **PVC** (Persistent Volume Claim) demande un espace de stockage qui survit au cycle de vie d'un Pod — sans lui, les données écrites dans le système de fichiers d'un conteneur PostgreSQL disparaîtraient à chaque recréation du Pod (exactement comme un `docker run` sans volume, voir TD1 partie 16). Un **Secret** stocke une donnée sensible (mot de passe, token) encodée en base64 et accessible uniquement aux Pods autorisés à la référencer, plutôt qu'écrite en clair dans un `Deployment` versionné avec le reste du code. Un **ConfigMap** joue le même rôle mais pour des paramètres non sensibles (une URL, un nom de base, un port) : ça découple la configuration du code de l'image, sans avoir besoin de rebuilder l'image pour en changer.
- **Pourquoi pas `localhost` dans l'URL JDBC d'un Pod applicatif** : dans un Pod, `localhost` ne désigne que ce Pod lui-même (son propre network namespace, voir TD1 partie 14) — jamais un autre Pod, même sur le même nœud. `catalogue-service` et `catalogue-db` sont deux Pods distincts ; pour que le premier joigne le second, il faut passer par le Service Kubernetes de `catalogue-db`, qui porte un nom DNS stable et redirige vers le ou les Pods réellement derrière, où qu'ils soient physiquement sur le cluster.

## Phase 9 - Déploiement et validation de l'architecture

```bash
kubectl apply -f k8s/catalogue-db/ -f k8s/commande-db/ -f k8s/paiement-db/   # phase 8
kubectl apply -f k8s/discovery-service/ -f k8s/config-service/               # phase 6
kubectl apply -f k8s/catalogue-service/ -f k8s/commande-service/ -f k8s/paiement-service/
kubectl apply -f k8s/gateway-service/
```

**L'ordre d'application des YAML ne garantit pas leur état `Ready`** (exactement ce que prévient l'énoncé) — ça s'est confirmé avec un vrai bug rencontré en déployant les 3 services métier :

**Bug rencontré et corrigé** : une fois les 3 services métier démarrés, les 3 routes de la Gateway renvoyaient systématiquement `500`, avec dans les logs `503 Unable to find instance for catalogue-service`. En creusant (`kubectl exec ... getent hosts`), la vraie cause n'était pas un simple délai de cache : `java.net.UnknownHostException: catalogue-service-xxxxx-yyyyy: Temporary failure in name resolution`. Eureka enregistre chaque instance avec le **nom d'hôte du Pod** (ex. `catalogue-service-7f4c59dffd-gnp4t`), qui n'est pas résolu par le DNS du cluster — contrairement à Docker Compose (TD1), où le nom du conteneur est justement le nom DNS utilisable. Spring Cloud LoadBalancer essaie donc de joindre ce hostname inconnu de la Gateway, échec garanti.
- **Correctif** : `eureka.instance.prefer-ip-address=true`, passé via `SPRING_APPLICATION_JSON` dans les 4 Deployments clients Eureka (`catalogue-service`, `commande-service`, `paiement-service`, `gateway-service`) — chaque instance s'enregistre alors avec son IP de Pod, toujours routable à l'intérieur du cluster, sans dépendre d'une résolution DNS par nom.
```yaml
env:
  - name: SPRING_APPLICATION_JSON
    value: '{"eureka":{"instance":{"prefer-ip-address":true}}}'
```
Vérifié avant/après sur l'entrée Eureka de `catalogue-service` :
```
# avant : hostName: catalogue-service-7f4c59dffd-gnp4t   (introuvable en DNS)
# après : hostName: 10.244.0.17                           (IP de Pod, routable)
```

**État final, tout `Ready`** :
```bash
kubectl get deployments
# 9/9 Deployments à 1/1
kubectl get pods
# 9/9 Pods Running
kubectl get svc
# 9 Services ClusterIP + le Service kubernetes interne
kubectl get pvc
# 3 PVC Bound
```
Aucun événement d'échec resté actif (`kubectl get events --sort-by=.metadata.creationTimestamp` ne montre que les `CrashLoopBackOff` déjà résolus des deux bugs ci-dessus et en phase 6).

![Les 9 Pods Running dans le Dashboard](screens/web/podsReady.jpg)
![Les 9 Services ClusterIP dans le Dashboard](screens/web/servicesList.jpg)
![Les 3 PVC Bound dans le Dashboard](screens/web/pvcBound.jpg)

**Test des 3 routes API via la Gateway** (`kubectl port-forward svc/gateway-service 19000:9000`, en attendant l'Ingress de la phase 10) :
```bash
curl -X POST http://localhost:19000/api/v1/produits -d '{"nom":"Clavier K8s",...}'
# {"id":1,"nom":"Clavier K8s","prix":39.9,...}
curl -X POST http://localhost:19000/api/v1/commandes -d '{"lignes":[{"produitId":1,"quantite":2}]}'
# {"id":1,"montantTotal":79.8,...}    -> Feign commande -> catalogue, OK (39.90 x 2)
curl -X POST http://localhost:19000/api/v1/paiements -d '{"commandeId":1,"modePaiement":"CARTE_BANCAIRE"}'
# {"id":1,"commandeId":1,"montant":79.8,"statut":"ACCEPTE",...}   -> Feign paiement -> commande, OK
```
Les appels OpenFeign du TD1 fonctionnent donc à l'identique sur Kubernetes, une fois ce problème de résolution réglé.

## Phase 10 - Exposition avec NodePort et Ingress

**Test temporaire en NodePort** :
```bash
kubectl patch svc gateway-service -p '{"spec":{"type":"NodePort"}}'
kubectl get svc gateway-service
# gateway-service   NodePort   ...   9000:30642/TCP
minikube ip
# 192.168.49.2
curl http://192.168.49.2:30642/api/v1/produits
# 200 OK
```
Remis en `ClusterIP` ensuite (le `port-forward` utilisé en phase 9 est l'autre option temporaire proposée par l'énoncé, déjà testée).

**Ingress** :
```bash
minikube addons enable ingress
kubectl apply -f k8s/gateway-service/ingress.yaml
kubectl get ingress
# gateway-ingress   nginx   gateway.local   192.168.49.2   80
```
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: gateway-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: gateway.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gateway-service
                port:
                  number: 9000
```
- **Résolution du nom local** : plutôt que d'éditer `/etc/hosts` (`192.168.49.2 gateway.local`), les tests ont été faits avec l'en-tête `Host` directement (`curl -H "Host: gateway.local" http://192.168.49.2/...`), strictement équivalent côté Nginx Ingress Controller, sans modifier la configuration système.
- **Test des 3 routes via l'Ingress** :
```bash
curl -H "Host: gateway.local" http://192.168.49.2/api/v1/produits    # 200, le produit créé en phase 9
curl -H "Host: gateway.local" http://192.168.49.2/api/v1/commandes   # 200
curl -H "Host: gateway.local" http://192.168.49.2/api/v1/paiements   # 200
```

**Questions de l'énoncé :**
- **Intérêt d'un Ingress face à plusieurs NodePort** : un `NodePort` ouvre un port dédié par Service sur **chaque** nœud du cluster (ports au-delà de 30000, peu lisibles, à retenir un par un) — praticable pour un seul service de test, ingérable dès qu'il y en a plusieurs. Un **Ingress** centralise le routage HTTP(S) **entrant** derrière une seule adresse et un seul port (80/443), en répartissant selon le nom d'hôte ou le chemin — un seul point d'entrée à exposer/sécuriser (TLS, certificats) au lieu d'un port par service, et le routage reste déclaratif (changer une règle ne touche à aucun Service).
- **Ingress vs API Gateway** : l'Ingress agit à la **frontière du cluster** : routage HTTP générique basé sur l'hôte/le chemin vers un Service Kubernetes, sans rien connaître du métier ni des instances applicatives individuelles. **Spring Cloud Gateway** (ici, le Pod `gateway-service` lui-même) est une passerelle **applicative**, qui route en connaissant les instances via Eureka (`lb://`), gère l'équilibrage de charge entre réplicas, et pourrait filtrer/transformer les requêtes au niveau métier. Dans cette architecture les deux coexistent et se complètent : l'Ingress fait rentrer le trafic externe dans le cluster jusqu'au Service `gateway-service` ; une fois à l'intérieur, c'est Spring Cloud Gateway qui route vers le bon microservice métier.

## Phase 11 - Observabilité, résilience et montée en charge

- **Logs** de la Gateway et des 3 services métier, consultés (`kubectl logs deploy/<service>`) — déjà utilisés tout au long de ce rapport pour diagnostiquer les deux bugs des phases 6 et 9.

- **`kubectl describe` sur un Pod qui ne démarre pas** : Pod de test créé volontairement avec un tag d'image inexistant.
```bash
kubectl run pod-casse --image=catalogue-service:9.9 --image-pull-policy=Never
kubectl describe pod pod-casse
```
```
Events:
  Type     Reason             Message
  Warning  ErrImageNeverPull  Container image "catalogue-service:9.9" is not present with pull policy of Never
  Warning  Failed             Error: ErrImageNeverPull
```
La section `Events` identifie immédiatement la cause (image absente), sans avoir à consulter de logs applicatifs — le Pod n'a jamais eu de conteneur en exécution. Supprimé juste après (`kubectl delete pod pod-casse`).

- **Suppression d'un Pod applicatif et recréation** :
```bash
kubectl delete pod catalogue-service-86887d97f5-5xq6j
# ... nouveau pod catalogue-service-86887d97f5-kl8px créé automatiquement, 1/1 Running en ~25s
```
Le Deployment a immédiatement recréé un Pod (nouveau nom, nouvelle IP) pour revenir au nombre de réplicas désiré — exactement son rôle (phase 6).

- **Montée en charge** : `catalogue-service` passé à 2 réplicas.
```bash
kubectl scale deployment/catalogue-service --replicas=2
kubectl get pods -o wide -l app=catalogue-service
# catalogue-service-86887d97f5-kl8px   1/1   Running   10.244.0.25
# catalogue-service-86887d97f5-xdp7s   1/1   Running   10.244.0.26
```
Les deux Pods s'enregistrent séparément dans Eureka (2 instances `UP`) : la Gateway peut désormais répartir les requêtes entre les deux, sans configuration supplémentaire côté routage — le Service `catalogue-service` (ClusterIP) et Eureka savent déjà gérer plusieurs instances d'un même nom logique.

- **Conséquence de l'arrêt temporaire d'un service métier sur les autres** : `paiement-service` ramené à 0 réplica (`kubectl scale deployment/paiement-service --replicas=0`).
```bash
curl http://.../api/v1/produits   # 200 OK, aucun impact (catalogue ne dépend pas de paiement)
curl http://.../api/v1/paiements  # échec (après quelques tentatives de répartition de charge internes), 500
```
Les autres composants (`discovery-service`, `config-service`, `catalogue-service`, `commande-service`, la Gateway elle-même) continuent de fonctionner sans accroc : seule la route qui dépend directement du service arrêté est affectée. `paiement-service` remis à 1 réplica ensuite, fonctionnel immédiatement après son redémarrage.

**Question de l'énoncé : limites de haute disponibilité d'un cluster Minikube à un seul nœud** — tout (control plane *et* charges applicatives) tourne sur l'unique nœud `minikube` : si ce nœud tombe (panne machine, VM arrêtée...), c'est l'intégralité du cluster qui s'arrête, `kube-scheduler` inclus — aucune bascule possible, contrairement à un cluster multi-nœuds où le control plane peut être répliqué et les Pods replanifiés ailleurs automatiquement. Un seul nœud veut aussi dire : pas de répartition géographique ni de tolérance à la perte d'une machine, une ressource (CPU/mémoire) partagée entre absolument tout (y compris `etcd` et l'API server), et une remontée en charge limitée par la capacité d'une seule machine, quel que soit le nombre de réplicas déclaré pour un Deployment. C'est largement suffisant pour apprendre et valider une architecture, mais ça ne démontre jamais la haute disponibilité réelle que promet Kubernetes en production (qui suppose plusieurs nœuds).

## Phase 12 - Nettoyage et arrêt de l'environnement

**Ressources supprimées, PVC conservés** (séance suivante prévue) :
```bash
for f in $(find k8s -type f -name '*.yaml' ! -name 'pvc.yaml'); do
  kubectl delete -f "$f" --ignore-not-found
done
kubectl get all
# NAME                 TYPE        CLUSTER-IP   PORT(S)
# service/kubernetes   ClusterIP   10.96.0.1    443/TCP    (ressource système, pas la nôtre)
kubectl get pvc
# catalogue-db-pvc   Bound   1Gi
# commande-db-pvc    Bound   1Gi
# paiement-db-pvc    Bound   1Gi
```

**Arrêt du cluster** :
```bash
minikube stop
# Arrêt du nœud "minikube"... 1 nœud arrêté.
```

**Question de l'énoncé : différence entre supprimer un Deployment, supprimer un PVC et arrêter le cluster** :
- **Supprimer un Deployment** retire ses Pods (et le ReplicaSet associé), donc la partie *calcul* du service — mais si ce service écrivait sur un `PersistentVolumeClaim`, celui-ci n'est pas touché : les données restent disponibles, prêtes à être remontées par un nouveau Deployment qui référencerait le même PVC. C'est ce qui vient d'être fait ici pour les 6 microservices et les 3 bases.
- **Supprimer un PVC** est une opération bien plus radicale : avec la politique de récupération de la `StorageClass` par défaut de Minikube (`RECLAIMPOLICY: Delete`, voir phase 8), supprimer le PVC entraîne la suppression du `PersistentVolume` sous-jacent **et** des données qu'il contenait — irréversible. Volontairement **pas** fait ici, pour permettre de reprendre le TD plus tard sans avoir à réinjecter les données.
- **Arrêter le cluster (`minikube stop`)** ne supprime rien du tout : ni les Deployments restants, ni les Services, ni les PVC — tout est simplement mis en pause (le nœud lui-même, control plane compris). `minikube start` reprend exactement là où le cluster s'était arrêté, avec le même état et les mêmes volumes. C'est l'équivalent, à l'échelle du cluster entier, du `docker compose stop` du TD1 (partie 18) — à ne pas confondre avec `minikube delete`, qui supprimerait le cluster et ses volumes Docker sous-jacents pour de bon.

## Synthèse et livrables

- **Dossier `k8s/`** : manifests `Deployment`/`Service` des 6 microservices, `Deployment`/`Service`/`PersistentVolumeClaim`/`ConfigMap`/`Secret` des 3 bases PostgreSQL, et l'`Ingress` de la Gateway — [k8s/](k8s/).
- **Schéma de l'architecture Kubernetes** et **comparaison argumentée** Docker Compose (TD1) / Kubernetes (TD2) : phase 1.
- **Captures d'écran** : Dashboard à l'état initial (phase 4), Pods `Ready`, Services et PVC `Bound` (phases 9-10) — [screens/](screens/).
- **Compte rendu des commandes, difficultés et solutions** : documenté phase par phase, au fil de l'eau, avec à chaque fois la commande exacte, le symptôme observé et le correctif appliqué plutôt qu'un résumé a posteriori.

**Les trois bugs rencontrés**, tous spécifiques au passage de Docker Compose à Kubernetes (aucun n'existait au TD1) :
1. `SPRING_PROFILES_ACTIVE=kubernetes` écrasant le profil `native` requis par `config-service` (phase 6).
2. Eureka enregistrant les instances par **nom d'hôte de Pod**, non résolu par le DNS du cluster, plutôt que par IP ou nom de Service — corrigé avec `eureka.instance.prefer-ip-address=true` (phase 9).
3. Résolution locale du nom d'hôte de l'Ingress (`gateway.local`) contournée avec l'en-tête `Host` plutôt qu'une modification de `/etc/hosts` (phase 10).

**Démonstration demandée** (démarrage, arrêt, redéploiement indépendant d'au moins un microservice) : couverte en pratique sur l'ensemble du TD — démarrage complet phase 9, arrêt temporaire d'un service et recréation d'un Pod phase 11, montée en charge indépendante de `catalogue-service` (2 réplicas) sans toucher aux 8 autres composants, nettoyage sélectif conservant les données phase 12.
