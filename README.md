# ecommerce-microservices — Mini projet Microservices

Migration d'un monolithe Spring Boot (`univ`) vers une architecture de 6 microservices indépendants, avec découverte de service, configuration centralisée, API Gateway, bases de données isolées, orchestration Docker Compose puis déploiement Kubernetes.

- **Dépôt GitHub** : https://github.com/greenYolong/ecommerce-microservices
- **Docker Hub** : _lien à ajouter_

## Comptes-rendus (CR)

| Document | Contenu |
|---|---|
| [TP1.md](TP1.md) | Découpage en microservices, Eureka, Config Server, Gateway, OpenFeign, bases PostgreSQL dédiées, Docker Compose (build, tests, healthchecks) |
| [TP2.md](TP2.md) | Déploiement Kubernetes (Minikube) : Deployments, Services, Ingress, ConfigMap/Secret, PVC, probes readiness/liveness, scaling |

## Les 6 microservices

| Service | Rôle | Port | Doc |
|---|---|---|---|
| discovery-service | Registre Eureka | 8761 | [README](discovery-service/README.md) |
| config-service | Config Server centralisé | 8888 | [README](config-service/README.md) |
| catalogue-service | Catalogue produits | 8081 | [README](catalogue-service/README.md) |
| commande-service | Commandes | 8082 | [README](commande-service/README.md) |
| paiement-service | Paiements | 8083 | [README](paiement-service/README.md) |
| gateway-service | API Gateway | 9000 | [README](gateway-service/README.md) |

## Démarrage rapide

```bash
# Build + run de toute la stack (Docker Compose)
docker compose up --build

# Déploiement Kubernetes (voir TP2.md pour le détail)
kubectl apply -R -f k8s/
```

## Structure du repo

```
.
├── discovery-service/   # Eureka server
├── config-service/      # Config Server (profil native)
├── catalogue-service/   # Catalogue produits
├── commande-service/    # Commandes
├── paiement-service/    # Paiements
├── gateway-service/      # API Gateway
├── docker-compose.yml   # Orchestration locale (TD1)
├── k8s/                 # Manifests Kubernetes (TD2)
├── TP1.md / TP2.md      # Comptes-rendus détaillés
└── screens/             # Captures d'écran référencées dans les CR
```
