# paiement-service

Gestion des paiements (`Paiement`), rattachés à une commande. Base de données PostgreSQL dédiée (`paiement_db`, rôle `paiement_user`).

## Caractéristiques

- Spring Boot + Spring Data JPA, client Eureka, client Config Server
- Port : `8083`
- Swagger UI : `/swagger-ui.html`
- Config servie par `config-service`, voir `paiement-service.properties`

## API

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/paiements` | Liste des paiements |
| GET | `/api/v1/paiements/{id}` | Détail d'un paiement |
| GET | `/api/v1/paiements/commande/{commandeId}` | Paiements d'une commande |
| POST | `/api/v1/paiements` | Création d'un paiement |
| DELETE | `/api/v1/paiements/{id}` | Suppression |

## Build & test

```bash
mvn -f pom.xml clean test      # PaiementServiceTest (JUnit5 + Mockito)
mvn -f pom.xml clean package
```

## Docker

```bash
docker build -t paiement-service .
docker run -p 8083:8083 \
  -e DB_URL=jdbc:postgresql://<host>:5432/paiement_db \
  -e DB_USER=paiement_user -e DB_PASSWORD=paiement_pwd \
  -e CONFIG_URL=http://config-service:8888 \
  -e EUREKA_URL=http://discovery-service:8761/eureka/ \
  paiement-service
```

## Variables d'environnement

| Variable | Rôle | Défaut |
|---|---|---|
| `CONFIG_URL` | URL du Config Server | `http://localhost:8888` |
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | Connexion PostgreSQL | voir `paiement-service.properties` |
| `EUREKA_URL` | URL du registre Eureka | `http://localhost:8761/eureka/` |

Accessible via la Gateway sur `/api/v1/paiements/**`. Voir le détail (Docker Compose, Kubernetes, bugs rencontrés) dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
