# TP CI/CD — Jenkins, SonarQube, Docker & GitHub

**Auteur :** Othmane Alami-Merrouni  
**Dépôt source d'origine :** [`lachgar/jenkins2`](https://github.com/lachgar/jenkins2)  
**Branche principale :** `main`

---

## 1. Présentation du TP

Ce projet met en place une **chaîne CI/CD complète, automatisée et conteneurisée** autour d'une architecture microservices Java Spring Boot composée de quatre services (`server_eureka`, `gateway`, `client` et `car`), d'une base de données MySQL, de Consul et de phpMyAdmin.

À chaque `push` sur le dépôt GitHub, un webhook transmis via **Ngrok** déclenche automatiquement le pipeline **Jenkins**, qui compile et teste les quatre microservices avec Maven (sans `-DskipTests`), exécute les analyses de qualité de code **SonarQube** sur `car` et `client`, puis déploie l'ensemble de la stack via **Docker Compose** avant de vérifier la disponibilité réelle de chaque service.

---

## 2. Objectifs pédagogiques

- Auditer et exploiter un environnement DevOps sous Windows 11 (Java, Maven, Git, Jenkins, Docker Desktop, Ngrok).
- Fiabiliser la conteneurisation multi-stage Docker d'une architecture microservices Spring Boot / Spring Cloud.
- Automatiser les builds et les tests unitaires/d'intégration **sans ignorer les tests** (`mvn clean verify`).
- Intégrer **SonarQube** avec PostgreSQL en mode persistant et sécuriser les tokens via **Jenkins Credentials**.
- Concevoir un `Jenkinsfile` déclaratif optimisé utilisant des stages **parallèles** et des contrôles de disponibilité HTTP.
- Connecter **GitHub → Ngrok → Jenkins** via webhook pour déclencher automatiquement la chaîne CI/CD à chaque push.

---

## 3. Technologies utilisées

| Catégorie | Technologie | Version / Détail |
| --- | --- | --- |
| Langage & Runtime | Java (Eclipse Temurin) | Java 17 (cible Maven / Docker), JDK 21 (hôte / Jenkins) |
| Framework | Spring Boot / Spring Cloud | `3.2.0` / `2023.0.0` |
| Build & Tests | Apache Maven + JUnit 5 + H2 | `3.9.11` (hôte), `3.9.16` (outil Jenkins `maven`) |
| Intégration Continue | Jenkins | `2.580.3` (service Windows, port `8090`) |
| Qualité de code | SonarQube Community LTS + PostgreSQL | `9.9.8.100196` (port `9999`) + `postgres:15-alpine` |
| Conteneurisation | Docker Desktop & Docker Compose | `28.5.1` / Compose `v2.40.3` |
| Base de données | MySQL & phpMyAdmin | `mysql:8.0` (`3306`) & `phpmyadmin` (`8081`) |
| Service Discovery | Eureka Server & Consul | `8761` & `consul:1.15.4` (`8500`) |
| Exposition Webhook | Ngrok | Tunnel HTTPS vers `localhost:8090` |
| Gestion de versions | Git & GitHub | `2.49.0` + GitHub Webhook (`/github-webhook/`) |

---

## 4. Architecture CI/CD

```mermaid
flowchart LR
    DEV["Développeur (git push)"] --> GH["GitHub Repository"]
    GH -->|"Webhook HTTP POST (/github-webhook/)"| NG["Ngrok (Tunnel HTTPS)"]
    NG --> JK["Jenkins (port 8090)"]

    subgraph PIPELINE["Pipeline Déclaratif Jenkins"]
        direction TB
        CO["1. Checkout SCM"] --> BT["2. Build & Test Maven (parallèle)"]
        BT --> SQ["3. Analyse SonarQube (car & client)"]
        SQ --> DC["4. Déploiement Docker Compose"]
        DC --> HC["5. Vérifications HTTP"]
    end

    JK --> CO
    SQ -->|"sonar-maven-plugin"| SQS["SonarQube LTS (port 9999) + PostgreSQL"]
    DC -->|"docker compose up -d --build"| STACK["Stack Microservices (Eureka, Gateway, Client, Car, MySQL, Consul, phpMyAdmin)"]
```

---

## 5. Structure du projet

```text
tp-cicd-microservices/
├── car/                          # Microservice Voiture (Spring Boot, port Docker 8089)
│   ├── Dockerfile                # Build multi-stage Maven + Eclipse Temurin 17 JRE Alpine
│   ├── .dockerignore
│   ├── pom.xml                   # Dépendance H2 en scope test
│   └── src/
│       ├── main/                 # Entité, contrôleur, service, repository, application.yml
│       └── test/                 # CarApplicationTests + application.yml (H2, sans Eureka/Consul)
├── client/                       # Microservice Client (Spring Boot, port Docker 8088)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/
│       ├── main/
│       └── test/                 # ClientApplicationTests + application.yml (H2, sans Eureka/Consul)
├── gateway/                      # Spring Cloud API Gateway (port 8888)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/
│       ├── main/
│       └── test/                 # GatewayApplicationTests + application.yml
├── server_eureka/                # Serveur de découverte Eureka (port 8761)
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/
├── deploy/
│   ├── docker-compose.yml        # Stack applicative complète (7 conteneurs)
│   └── .env.example              # Modèle de variables d'environnement (sans secrets)
├── screenshots/                  # Captures d'écran authentiques du TP
├── sonarqube-compose.yml         # Stack SonarQube 9.9.8 LTS + PostgreSQL 15 (port 9999)
├── Jenkinsfile                   # Pipeline CI/CD déclaratif (Windows / bat)
├── .env.example                  # Modèle de configuration SonarQube
├── .gitignore                    # Exclusion .env, secrets, target/, logs, IDE
└── README.md
```

---

## 6. Configuration Jenkins

Jenkins fonctionne en tant que service Windows sur le port **`8090`** (`http://localhost:8090/`).

- **Outils globaux (*Manage Jenkins → Tools*)** :
  - **JDK** : Eclipse Temurin `21.0.13` (`JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot`).
  - **Maven** : installé et nommé exactement **`maven`** (`C:\Maven\apache-maven-3.9.16`).
- **Plugins requis** : `Git`, `GitHub`, `Pipeline` (`workflow-aggregator`), `SonarQube Scanner for Jenkins` (`sonar`), `Credentials` / `Credentials Binding`.
- **Credential SonarQube** :
  - Type : *Secret file*
  - ID : `sonarqube-token-file`
  - Valeur : fichier contenant le token global généré dans SonarQube (**jamais versionné dans GitHub**).
- **Serveur SonarQube (*Manage Jenkins → System → SonarQube servers*)** :
  - Name : `sonarqube`
  - Server URL : `http://localhost:9999`
  - Injection de variables d'environnement activée (`SONAR_HOST_URL` injecté via `withSonarQubeEnv('sonarqube')`).
- **Job Pipeline** :
  - Nom : **`cicd-microservices`**
  - Type : *Pipeline*
  - Définition : *Pipeline script from SCM* (`Git`, branche `*/main`, script path `Jenkinsfile`).
  - Build Trigger : cocher **`GitHub hook trigger for GITScm polling`**.

---

## 7. Configuration SonarQube

La stack SonarQube est isolée dans [`sonarqube-compose.yml`](sonarqube-compose.yml) afin de ne pas entrer en conflit avec d'autres projets ni avec le port hôte `5432` déjà occupé sur Windows.

- **SonarQube** : `sonarqube:lts-community` (`9.9.8.100196`), exposé sur **`http://localhost:9999`** (mapping `9999:9000`).
- **PostgreSQL** : `postgres:15-alpine`, accessible uniquement sur le réseau interne Docker `sonarqube-network` (**aucun port hôte `5432` exposé**).
- **Volumes persistants** : `sonarqube_db_data`, `sonarqube_data`, `sonarqube_extensions`, `sonarqube_logs`.
- **Projets configurés** : `car` et `client`.
- **Authentification** : mot de passe `admin` par défaut remplacé dès l'initialisation ; token d'analyse dédié (`jenkins-cicd-token`) stocké dans Jenkins Credentials (aucun secret dans le dépôt Git).

---

## 8. Configuration Docker

Le fichier [`deploy/docker-compose.yml`](deploy/docker-compose.yml) orchestre l'ensemble de la plateforme sur le réseau bridge `microservices-network` :

| Service | Conteneur | Image / Build | Port hôte → conteneur | Rôle |
| --- | --- | --- | --- | --- |
| `mysql` | `mysql-container1` | `mysql:8.0` | `3306:3306` | Base MySQL (avec `healthcheck`) |
| `consul` | `consul-container` | `consul:1.15.4` | `8500:8500` | Découverte & configuration |
| `eureka-server` | `eureka-server` | `../server_eureka` | `8761:8761` | Registre Netflix Eureka |
| `gateway-service` | `gateway-service` | `../gateway` | `8888:8888` | API Gateway Spring Cloud |
| `client-service` | `client-service` | `../client` | `8088:8088` | API Clients (`/api/client`) |
| `voiture-service` | `voiture-service` | `../car` | `8089:8089` | API Voitures (`/api/car`) |
| `phpmyadmin` | `phpmyadmin-container` | `phpmyadmin/phpmyadmin` | `8081:80` | Administration MySQL |

Les quatre `Dockerfile` empaquettent directement les artefacts JAR préalablement compilés et testés par Jenkins (avec `eclipse-temurin:17-jre-alpine` et `.dockerignore` ne conservant que `target/*.jar`), évitant toute recompilation ou erreur réseau Maven Central dans Docker.

---

## 9. Configuration Ngrok et webhook GitHub

Pour exposer Jenkins (`localhost:8090`) à GitHub :

1. Démarrer le tunnel HTTPS :
   ```powershell
   ngrok http 8090
   ```
   *(L'authtoken Ngrok est configuré localement dans `%LOCALAPPDATA%\ngrok\ngrok.yml` et n'est jamais publié.)*
2. Récupérer l'URL publique affichée par Ngrok (ou via `http://127.0.0.1:4040/api/tunnels`).
3. Dans le dépôt GitHub : **Settings → Webhooks → Add webhook** :
   - **Payload URL** : `https://<sous-domaine>.ngrok-free.dev/github-webhook/`
   - **Content type** : `application/json`
   - **Which events?** : *Just the push event*
   - **Active** : coché
4. Vérifier que chaque livraison renvoie un code HTTP `200` et déclenche automatiquement un nouveau build du job `cicd-microservices`.

---

## 10. Explication du `Jenkinsfile` et des stages

Le fichier [`Jenkinsfile`](Jenkinsfile) implémente un pipeline déclaratif adapté à Windows (`bat`), optimisé pour une machine 8 Go de RAM grâce à une exécution parallèle par paires (`MAVEN_OPTS='-Xmx512m'`) :

1. **`Checkout`** : récupère le code source depuis GitHub via `checkout scm`.
2. **`Build & Test Core Services`** *(parallèle)* : exécute `mvn -B clean verify` **sans `-DskipTests`** sur `car` et `client`.
3. **`SonarQube Analysis`** *(parallèle)* : analyse `car` et `client` via `withSonarQubeEnv('sonarqube')` et `withCredentials([file(credentialsId: 'sonarqube-token-file', ...)])` avec `org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar`. Le préfixe `@powershell` empêche l'affichage de la commande et le token reste confiné au gestionnaire de credentials Jenkins.
4. **`Build & Test Cloud Services`** *(parallèle)* : exécute `mvn -B clean verify` **sans `-DskipTests`** sur `gateway` et `server_eureka`.
5. **`Deploy Docker Compose`** : copie `deploy/.env.example` vers `deploy/.env` si absent, puis lance `docker compose up -d --build`.
6. **`Verify Services Availability`** : vérifie activement (avec retries jusqu'à 90 s) les endpoints HTTP d'Eureka, Consul, Client, Car, Gateway et phpMyAdmin.
7. **`Final Summary`** : affiche `docker compose ps` et l'ensemble des URLs d'accès.
8. **Bloc `post`** : archive les rapports JUnit (`**/target/surefire-reports/*.xml`) et affiche le statut final.

---

## 11. Commandes essentielles

```powershell
# Démarrer / arrêter SonarQube (port 9999)
docker compose -f sonarqube-compose.yml up -d
docker compose -f sonarqube-compose.yml ps

# Préparer les variables d'environnement locales (une seule fois)
Copy-Item deploy\.env.example deploy\.env

# Compiler et tester un microservice sans ignorer les tests
cd car
mvn -B clean verify

# Démarrer / vérifier la stack microservices
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml ps

# Exposer Jenkins via Ngrok
ngrok http 8090
```

---

## 12. Résultats réels des tests et analyses

### 12.1 Builds & tests Maven (`mvn -B clean verify`, sans `-DskipTests`)

| Microservice | Tests exécutés | Échecs | Erreurs | Ignorés | Durée | Résultat |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `car` | 1 | 0 | 0 | 0 | 01:57 min | `BUILD SUCCESS` |
| `client` | 1 | 0 | 0 | 0 | 59,6 s | `BUILD SUCCESS` |
| `gateway` | 1 | 0 | 0 | 0 | 01:48 min | `BUILD SUCCESS` |
| `server_eureka` | 1 | 0 | 0 | 0 | 01:41 min | `BUILD SUCCESS` |

### 12.2 Analyses SonarQube (`9.9.8.100196` sur `http://localhost:9999`)

| Projet | Quality Gate | Lignes (`ncloc`) | Bugs | Vulnérabilités | Security Hotspots | Code Smells | Duplication | Notes (Rel. / Séc. / Maint.) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `car` | **OK (Passed)** | 241 | 0 | 0 | 0 | 3 | 0,0 % | **A / A / A** |
| `client` | **OK (Passed)** | 185 | 0 | 0 | 0 | 1 | 0,0 % | **A / A / A** |

### 12.3 Vérification des endpoints Docker Compose

Tous les conteneurs de la stack microservices (7 conteneurs) et de la stack SonarQube (2 conteneurs) sont opérationnels et répondent `HTTP 200` :

| Service | URL vérifiée | Code HTTP | Réponse / Preuve |
| --- | --- | :---: | --- |
| Eureka Server | `http://localhost:8761` | `200` | `GATEWAY`, `SERVICE-CLIENT` et `SERVICE-CAR` enregistrés (**UP**) |
| Consul | `http://localhost:8500/v1/status/leader` | `200` | `"127.0.0.1:8300"` |
| Client Service | `http://localhost:8088/api/client` | `200` | JSON avec 3 clients (`Amine SAFI`, `Amal ALAOUI`, `Samir RAMI`) |
| Car Service | `http://localhost:8089/api/car` | `200` | `[]` (appel réussi vers `SERVICE-CLIENT` via `gateway-service:8888`) |
| API Gateway | `http://localhost:8888/SERVICE-CLIENT/api/client` | `200` | Routage dynamique vers `SERVICE-CLIENT` validé |
| phpMyAdmin | `http://localhost:8081` | `200` | Interface web accessible |
| SonarQube LTS | `http://localhost:9999` | `200` | `UP` (`9.9.8.100196`), projets `car` et `client` publiés |

---

## 13. Captures d'écran

### Pipeline Jenkins réussi
![Pipeline Jenkins réussi](screenshots/01-jenkins-pipeline.png)

### Stages du pipeline Jenkins
![Stages du pipeline Jenkins](screenshots/02-jenkins-stages.png)

### Analyse SonarQube — Microservice `car`
![Analyse SonarQube du microservice car](screenshots/03-sonarqube-car.png)

### Analyse SonarQube — Microservice `client`
![Analyse SonarQube du microservice client](screenshots/04-sonarqube-client.png)

### Conteneurs Docker démarrés
![Conteneurs Docker démarrés](screenshots/05-docker-containers.png)

### Livraison du webhook GitHub
![Livraison du webhook GitHub](screenshots/06-github-webhook.png)

### Build Jenkins déclenché automatiquement après push
![Build Jenkins déclenché automatiquement](screenshots/07-github-auto-build.png)

---

## 14. Difficultés rencontrées et solutions apportées

1. **Images Docker obsolètes & `COPY` cassé dans `client/Dockerfile`**  
   L'image `openjdk:17-jdk-alpine` n'est plus disponible sur Docker Hub et l'étape finale de `client/Dockerfile` omettait `--from=builder /app/`.  
   *Solution :* migration cohérente des quatre `Dockerfile` vers `maven:3.9.9-eclipse-temurin-17` et `eclipse-temurin:17-jre-alpine`, et ajout de `.dockerignore`.
2. **Échec des tests `@SpringBootTest` sans MySQL local**  
   `car` et `client` tentaient de se connecter à `jdbc:mysql://localhost:3306/...` lors de `mvn test`. De plus, `client/pom.xml` contenait un doublon `spring-boot-devtools`.  
   *Solution :* ajout de `h2` en scope `test` pour `car`, suppression du doublon dans `client/pom.xml`, et ajout de profils `src/test/resources/application.yml` (H2 en mémoire, Eureka/Consul désactivés) permettant d'exécuter `mvn clean verify` sans `-DskipTests`.
3. **Désalignement des ports et URL inter-conteneurs dans `car`**  
   `client` écoutait sur `8081` au lieu de `8088`, `car` sur `8082` au lieu de `8089`, et `CarService.java` appelait `http://localhost:8888/SERVICE-CLIENT` en dur.  
   *Solution :* externalisation via `@Value("${client.service.url:...}")` et passage explicite de `SERVER_PORT` et `CLIENT_SERVICE_URL` dans `deploy/docker-compose.yml`.
4. **Port hôte `5432` déjà occupé sur Windows**  
   Une instance locale PostgreSQL occupait déjà le port `5432`.  
   *Solution :* exposition interne uniquement du conteneur `sonarqube-postgres-tp` sur le réseau Docker `sonarqube-network` (aucun port `5432` mappé vers l'hôte).
5. **Authentification SonarQube `9.9.8 LTS` avec `sonar-maven-plugin:4.0.0.4121`**  
   SonarQube 9.9 LTS attend le paramètre `sonar.login` pour le token d'analyse (`sonar.token` ayant été introduit dans SonarQube 10.x).  
   *Solution :* utilisation explicite de `-Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.login=%SONAR_AUTH_TOKEN%` dans le bloc `withSonarQubeEnv('sonarqube')` du `Jenkinsfile`.
6. **Enregistrement Eureka vers `localhost:8761` dans Docker**  
   Dans les `application.yml` d'origine, `eureka:` était imbriqué sous `spring.cloud.eureka:` et la variable `EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE` perdait la casse camelCase de la clé `defaultZone` dans Spring Cloud.  
   *Solution :* injection explicite de `SPRING_APPLICATION_JSON` avec `eureka.client.serviceUrl.defaultZone` pointant vers `http://eureka-server:8761/eureka/` dans `deploy/docker-compose.yml`, permettant à `GATEWAY`, `SERVICE-CLIENT` et `SERVICE-CAR` de s'enregistrer correctement (`UP`).

---

## 15. Conclusion

Ce TP valide la mise en œuvre de bout en bout d'un pipeline CI/CD moderne et sécurisé reliant **GitHub**, **Ngrok**, **Jenkins**, **Maven**, **SonarQube** et **Docker Compose**. Chaque push déclenche automatiquement la compilation, les tests réels, l'inspection qualité et le déploiement multi-services, tout en gardant les secrets strictement hors du contrôle de version.
