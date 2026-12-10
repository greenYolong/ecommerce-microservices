# catalogue-service

Gestion du catalogue produit (CRUD `Produit`). Base de données PostgreSQL dédiée (`catalogue_db`, rôle `catalogue_user`), isolée des autres services.

## Caractéristiques

- Spring Boot + Spring Data JPA, client Eureka, client Config Server
- Port : `8081`
- Swagger UI : `/swagger-ui.html`
- Config (port, datasource, Eureka URL) servie par `config-service`, voir `catalogue-service.properties`

## API

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/produits` | Liste des produits |
| GET | `/api/v1/produits/{id}` | Détail d'un produit (404 si absent) |
| POST | `/api/v1/produits` | Création d'un produit |
| PUT | `/api/v1/produits/{id}` | Mise à jour |
| DELETE | `/api/v1/produits/{id}` | Suppression |

## Build & test

```bash
mvn -f pom.xml clean test      # ProduitServiceTest (JUnit5 + Mockito)
mvn -f pom.xml clean package
```

## Docker

```bash
docker build -t catalogue-service .
docker run -p 8081:8081 \
  -e DB_URL=jdbc:postgresql://<host>:5432/catalogue_db \
  -e DB_USER=catalogue_user -e DB_PASSWORD=catalogue_pwd \
  -e CONFIG_URL=http://config-service:8888 \
  -e EUREKA_URL=http://discovery-service:8761/eureka/ \
  catalogue-service
```

## Variables d'environnement

| Variable | Rôle | Défaut |
|---|---|---|
| `CONFIG_URL` | URL du Config Server | `http://localhost:8888` |
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | Connexion PostgreSQL | voir `catalogue-service.properties` |
| `EUREKA_URL` | URL du registre Eureka | `http://localhost:8761/eureka/` |

Accessible via la Gateway sur `/api/v1/produits/**`. Voir le détail (Docker Compose, Kubernetes, bugs rencontrés) dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
