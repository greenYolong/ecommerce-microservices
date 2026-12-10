# discovery-service

Serveur Eureka : registre de service pour toute la stack. Chaque microservice s'y enregistre au démarrage et l'interroge pour trouver les autres (résolution de noms logiques `lb://<service>` côté Gateway/Feign).

## Caractéristiques

- Spring Cloud Netflix Eureka Server
- Ne s'enregistre pas lui-même (`eureka.client.register-with-eureka=false`, `fetch-registry=false`)
- Port : `8761`
- Dashboard web : `http://localhost:8761`

## Build & run

```bash
mvn -f pom.xml clean package
java -jar target/discovery-service-*.jar
```

```bash
docker build -t discovery-service .
docker run -p 8761:8761 discovery-service
```

## Variables d'environnement

| Variable | Rôle | Défaut |
|---|---|---|
| `EUREKA_URL` | Non utilisée ici (c'est le serveur) | — |

## Vérification

```bash
curl http://localhost:8761/actuator/health
```

Voir le détail du déploiement Docker Compose / Kubernetes dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
