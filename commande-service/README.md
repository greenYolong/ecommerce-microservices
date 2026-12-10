# commande-service

Gestion des commandes (`Commande` + `LigneCommande`). Base de données PostgreSQL dédiée (`commande_db`, rôle `commande_user`), appelle `catalogue-service` via OpenFeign (résolution Eureka) pour vérifier les produits commandés.

## Caractéristiques

- Spring Boot + Spring Data JPA + OpenFeign, client Eureka, client Config Server
- Port : `8082`
- Swagger UI : `/swagger-ui.html`
- Config servie par `config-service`, voir `commande-service.properties`

## API

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/commandes` | Liste des commandes |
| GET | `/api/v1/commandes/{id}` | Détail d'une commande |
| POST | `/api/v1/commandes` | Création (validation en cascade des lignes via `@Valid`) |
| DELETE | `/api/v1/commandes/{id}` | Suppression |

## Build & test

```bash
mvn -f pom.xml clean test      # CommandeServiceTest (JUnit5 + Mockito)
mvn -f pom.xml clean package
```

## Docker

```bash
docker build -t commande-service .
docker run -p 8082:8082 \
  -e DB_URL=jdbc:postgresql://<host>:5432/commande_db \
  -e DB_USER=commande_user -e DB_PASSWORD=commande_pwd \
  -e CONFIG_URL=http://config-service:8888 \
  -e EUREKA_URL=http://discovery-service:8761/eureka/ \
  commande-service
```

## Variables d'environnement

| Variable | Rôle | Défaut |
|---|---|---|
| `CONFIG_URL` | URL du Config Server | `http://localhost:8888` |
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | Connexion PostgreSQL | voir `commande-service.properties` |
| `EUREKA_URL` | URL du registre Eureka | `http://localhost:8761/eureka/` |

Accessible via la Gateway sur `/api/v1/commandes/**`. Voir le détail (Docker Compose, Kubernetes, bugs rencontrés) dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
