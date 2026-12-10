# config-service

Config Server centralisé (profil `native`) : sert la configuration (port, datasource, routes Gateway, Eureka URL...) de `catalogue-service`, `commande-service`, `paiement-service` et `gateway-service` depuis `src/main/resources/configurations/`. Les 4 clients la récupèrent au boot via `spring.config.import=optional:configserver:...`.

## Caractéristiques

- Spring Cloud Config Server, profil `native` (fichiers classpath, pas de dépôt Git externe)
- Port : `8888`
- Fichiers servis : `configurations/catalogue-service.properties`, `commande-service.properties`, `paiement-service.properties`, `gateway-service.properties`

## ⚠️ Point d'attention (bug rencontré en K8s)

Ne **jamais** fixer `SPRING_PROFILES_ACTIVE` en variable d'environnement sur ce service : une variable d'env pour une clé donnée écrase la valeur du `application.properties` (contrairement au pattern `${VAR:default}`), ce qui désactive le profil `native` requis et fait crash-looper le pod. Voir TP2.md, Phase 6.

## Build & run

```bash
mvn -f pom.xml clean package
java -jar target/config-service-*.jar
```

```bash
docker build -t config-service .
docker run -p 8888:8888 config-service
```

## Vérification

```bash
curl http://localhost:8888/catalogue-service/default
curl http://localhost:8888/actuator/health
```

Voir le détail du déploiement Docker Compose / Kubernetes dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
