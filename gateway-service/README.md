# gateway-service

Point d'entrée unique de la stack (Spring Cloud Gateway, variante WebMVC). Route les requêtes vers `catalogue-service`, `commande-service` et `paiement-service` via découverte Eureka (`lb://<service>`), sans exposer directement les services métier.

## Caractéristiques

- Spring Cloud Gateway Server WebMVC, client Eureka, client Config Server
- Port : `9000`
- Routes servies par `config-service` (`gateway-service.properties`)

## Routes exposées

| Path | Service cible |
|---|---|
| `/api/v1/produits`, `/api/v1/produits/**` | `catalogue-service` |
| `/api/v1/commandes`, `/api/v1/commandes/**` | `commande-service` |
| `/api/v1/paiements`, `/api/v1/paiements/**` | `paiement-service` |

## Build & run

```bash
mvn -f pom.xml clean package
java -jar target/gateway-service-*.jar
```

```bash
docker build -t gateway-service .
docker run -p 9000:9000 \
  -e CONFIG_URL=http://config-service:8888 \
  -e EUREKA_URL=http://discovery-service:8761/eureka/ \
  gateway-service
```

## ⚠️ Point d'attention (bug rencontré en K8s)

En Kubernetes, Eureka enregistre par défaut les instances par **hostname de Pod**, qui n'est pas résolvable en DNS (contrairement à Docker Compose où le nom de conteneur = nom DNS). Sans `eureka.instance.prefer-ip-address=true` (injecté ici via `SPRING_APPLICATION_JSON`), la Gateway répond `503 Unable to find instance`. Voir TP2.md, Phase 9.

## Vérification

```bash
curl http://localhost:9000/api/v1/produits
```

Voir le détail du déploiement Docker Compose / Kubernetes (Ingress, etc.) dans [TP1.md](../TP1.md) et [TP2.md](../TP2.md) à la racine du repo.
