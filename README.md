# Microservices de calcul — Architecture et démarche DevOps

Projet du module DevOps : une application de calcul répartie en microservices Spring Boot et Spring Cloud, avec découverte de services, passerelle, conteneurisation, automatisation et supervision.

## 1. Présentation

L'objectif est de séparer les opérations de calcul et les statistiques, puis de faciliter leur déploiement et leur suivi. Le projet utilise Maven, Docker Compose, GitHub Actions, Docker Hub, MySQL, Prometheus et Grafana.

## 2. Organisation des services

| Composant | Fonction | Port local |
|---|---|---|
| Eureka-Service | Découverte et enregistrement des services | 8761 |
| Caculatrice-Service | Opérations de calcul et stockage des résultats | 8084 |
| CalculStatistique-Service | Calcul statistique et appel de la calculatrice via OpenFeign | 8083 |
| Gateway-Service | Point d'entrée pour les requêtes | 8181 |
| MySQL | Base de données `calculdb1` | 3307 |
| Prometheus | Collecte des métriques | 9091 |
| Grafana | Visualisation des métriques | 3000 |

La Gateway utilise Eureka pour découvrir les services. Le service statistique communique avec la calculatrice, qui utilise MySQL.

## 3. Prérequis

- Java 17 et Maven
- Git
- Docker Desktop avec Docker Compose
- Un environnement de développement comme VS Code ou IntelliJ IDEA

## 4. Démarrage avec Docker Compose

Depuis la racine du projet :

```bash
docker compose build
docker compose up -d
docker compose ps
```

Pour consulter les journaux et arrêter les conteneurs :

```bash
docker compose logs
docker compose down
```

Les services partagent le réseau `micro-net`. Dans Docker, les connexions utilisent les noms des services plutôt que `localhost`. La calculatrice attend que MySQL soit disponible grâce au healthcheck. Les paramètres de connexion sont définis dans `docker-compose.yml` ; les identifiants présents sont destinés à l'environnement de démonstration local.

### Vérification

- Eureka : http://localhost:8761
- Calculatrice : http://localhost:8084/api/calcul/somme?a=10&b=20
- Statistiques : http://localhost:8083/api/stats/moyenne?a=10&b=20
- Gateway : http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20
- Prometheus : http://localhost:9091/targets
- Grafana : http://localhost:3000

## 5. Exécution locale

Pour lancer un service sans Docker, se placer dans son dossier et construire le projet :

```bash
mvn clean package
```

Le fichier JAR se trouve dans `target/`. Le lancer avec `java -jar` suivi du chemin du JAR généré. Démarrer Eureka avant les autres services et prévoir une instance MySQL accessible pour la calculatrice.

## 6. Intégration et livraison continues

Les workflows sont disponibles dans `.github/workflows/`.

### Intégration continue — `ci.yml`

Sur les push et pull requests vers `main`, le workflow construit les images avec Docker Compose, démarre les conteneurs, attend 60 secondes, affiche leur état et leurs journaux, puis les arrête. Cette vérification permet d'observer le démarrage de l'ensemble.

### Publication — `docker-publish.yml`

Une matrice construit les images des quatre microservices. Sur un push autorisé, les images sont publiées sur Docker Hub ; pour une pull request, elles sont construites sans publication.

Configurer dans les paramètres GitHub, sous **Settings > Secrets and variables > Actions** :

- Variable `DOCKERHUB_USERNAME` : identifiant Docker Hub.
- Secret `DOCKERHUB_TOKEN` : jeton d'accès Docker Hub.

Les tags sont générés selon la branche ou la version. Une version peut être déclenchée avec :

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 7. Supervision

Actuator et Micrometer exposent les informations de santé et les métriques des services. Prometheus collecte les métriques via `/actuator/prometheus` selon la configuration de `prometheus.yml`. Grafana utilise Prometheus comme source de données.

Exemples de requêtes PromQL :

- `up` : disponibilité des cibles.
- `jvm_memory_used_bytes` : mémoire JVM utilisée.
- `jvm_threads_live_threads` : nombre de threads JVM actifs.

## 8. Points de vigilance

- Vérifier que les ports utilisés sont libres avant le démarrage.
- Vérifier l'enregistrement des services dans Eureka et les cibles dans Prometheus.
- En cas d'erreur de démarrage, consulter les logs avec `docker compose logs`.
- Ne pas publier de véritables mots de passe ou jetons dans le dépôt.

## 9. Bilan

Cette architecture associe des microservices indépendants à une passerelle commune. Docker Compose simplifie leur lancement, GitHub Actions automatise la construction et la publication des images, et Prometheus avec Grafana permet de suivre leur fonctionnement.
