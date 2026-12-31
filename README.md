# TP CI/CD â€” Jenkins, SonarQube, Docker & GitHub

**Auteur :** Othmane Alami-Merrouni  
**DÃ©pÃ´t source d'origine :** [`lachgar/jenkins2`](https://github.com/lachgar/jenkins2)  
**Branche principale :** `main`

---

## 1. PrÃ©sentation du TP

Ce projet met en place une **chaÃ®ne CI/CD complÃ¨te, automatisÃ©e et conteneurisÃ©e** autour d'une architecture microservices Java Spring Boot composÃ©e de quatre services (`server_eureka`, `gateway`, `client` et `car`), d'une base de donnÃ©es MySQL, de Consul et de phpMyAdmin.

Ã€ chaque `push` sur le dÃ©pÃ´t GitHub, un webhook transmis via **Ngrok** dÃ©clenche automatiquement le pipeline **Jenkins**, qui compile et teste les quatre microservices avec Maven (sans `-DskipTests`), exÃ©cute les analyses de qualitÃ© de code **SonarQube** sur `car` et `client`, puis dÃ©ploie l'ensemble de la stack via **Docker Compose** avant de vÃ©rifier la disponibilitÃ© rÃ©elle de chaque service.

---

## 2. Objectifs pÃ©dagogiques

- Auditer et exploiter un environnement DevOps sous Windows 11 (Java, Maven, Git, Jenkins, Docker Desktop, Ngrok).
- Fiabiliser la conteneurisation multi-stage Docker d'une architecture microservices Spring Boot / Spring Cloud.
- Automatiser les builds et les tests unitaires/d'intÃ©gration **sans ignorer les tests** (`mvn clean verify`).
- IntÃ©grer **SonarQube** avec PostgreSQL en mode persistant et sÃ©curiser les tokens via **Jenkins Credentials**.
- Concevoir un `Jenkinsfile` dÃ©claratif optimisÃ© utilisant des stages **parallÃ¨les** et des contrÃ´les de disponibilitÃ© HTTP.
- Connecter **GitHub â†’ Ngrok â†’ Jenkins** via webhook pour dÃ©clencher automatiquement la chaÃ®ne CI/CD Ã  chaque push.

---

## 3. Technologies utilisÃ©es

| CatÃ©gorie | Technologie | Version / DÃ©tail |
| --- | --- | --- |
| Langage & Runtime | Java (Eclipse Temurin) | Java 17 (cible Maven / Docker), JDK 21 (hÃ´te / Jenkins) |
| Framework | Spring Boot / Spring Cloud | `3.2.0` / `2023.0.0` |
| Build & Tests | Apache Maven + JUnit 5 + H2 | `3.9.11` (hÃ´te), `3.9.16` (outil Jenkins `maven`) |
| IntÃ©gration Continue | Jenkins | `2.580.3` (service Windows, port `8090`) |
| QualitÃ© de code | SonarQube Community LTS + PostgreSQL | `9.9.8.100196` (port `9999`) + `postgres:15-alpine` |
| Conteneurisation | Docker Desktop & Docker Compose | `28.5.1` / Compose `v2.40.3` |
| Base de donnÃ©es | MySQL & phpMyAdmin | `mysql:8.0` (`3306`) & `phpmyadmin` (`8081`) |
| Service Discovery | Eureka Server & Consul | `8761` & `consul:1.15.4` (`8500`) |
| Exposition Webhook | Ngrok | Tunnel HTTPS vers `localhost:8090` |
| Gestion de versions | Git & GitHub | `2.49.0` + GitHub Webhook (`/github-webhook/`) |

---

## 4. Architecture CI/CD

```mermaid
flowchart LR
    DEV["DÃ©veloppeur (git push)"] --> GH["GitHub Repository"]
    GH -->|"Webhook HTTP POST (/github-webhook/)"| NG["Ngrok (Tunnel HTTPS)"]
    NG --> JK["Jenkins (port 8090)"]

    subgraph PIPELINE["Pipeline DÃ©claratif Jenkins"]
        direction TB
        CO["1. Checkout SCM"] --> BT["2. Build & Test Maven (parallÃ¨le)"]
        BT --> SQ["3. Analyse SonarQube (car & client)"]
        SQ --> DC["4. DÃ©ploiement Docker Compose"]
        DC --> HC["5. VÃ©rifications HTTP"]
    end

    JK --> CO
    SQ -->|"sonar-maven-plugin"| SQS["SonarQube LTS (port 9999) + PostgreSQL"]
    DC -->|"docker compose up -d --build"| STACK["Stack Microservices (Eureka, Gateway, Client, Car, MySQL, Consul, phpMyAdmin)"]
```

---

## 5. Structure du projet

```text
tp-cicd-microservices/
â”œâ”€â”€ car/                          # Microservice Voiture (Spring Boot, port Docker 8089)
â”‚   â”œâ”€â”€ Dockerfile                # Build multi-stage Maven + Eclipse Temurin 17 JRE Alpine
â”‚   â”œâ”€â”€ .dockerignore
â”‚   â”œâ”€â”€ pom.xml                   # DÃ©pendance H2 en scope test
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ main/                 # EntitÃ©, contrÃ´leur, service, repository, application.yml
â”‚       â””â”€â”€ test/                 # CarApplicationTests + application.yml (H2, sans Eureka/Consul)
â”œâ”€â”€ client/                       # Microservice Client (Spring Boot, port Docker 8088)
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â”œâ”€â”€ .dockerignore
â”‚   â”œâ”€â”€ pom.xml
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ main/
â”‚       â””â”€â”€ test/                 # ClientApplicationTests + application.yml (H2, sans Eureka/Consul)
â”œâ”€â”€ gateway/                      # Spring Cloud API Gateway (port 8888)
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â”œâ”€â”€ .dockerignore
â”‚   â”œâ”€â”€ pom.xml
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ main/
â”‚       â””â”€â”€ test/                 # GatewayApplicationTests + application.yml
â”œâ”€â”€ server_eureka/                # Serveur de dÃ©couverte Eureka (port 8761)
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â”œâ”€â”€ .dockerignore
â”‚   â”œâ”€â”€ pom.xml
â”‚   â””â”€â”€ src/
â”œâ”€â”€ deploy/
â”‚   â”œâ”€â”€ docker-compose.yml        # Stack applicative complÃ¨te (7 conteneurs)
â”‚   â””â”€â”€ .env.example              # ModÃ¨le de variables d'environnement (sans secrets)
â”œâ”€â”€ screenshots/                  # Captures d'Ã©cran authentiques du TP
â”œâ”€â”€ sonarqube-compose.yml         # Stack SonarQube 9.9.8 LTS + PostgreSQL 15 (port 9999)
â”œâ”€â”€ Jenkinsfile                   # Pipeline CI/CD dÃ©claratif (Windows / bat)
â”œâ”€â”€ .env.example                  # ModÃ¨le de configuration SonarQube
â”œâ”€â”€ .gitignore                    # Exclusion .env, secrets, target/, logs, IDE
â””â”€â”€ README.md
```

---

## 6. Configuration Jenkins

Jenkins fonctionne en tant que service Windows sur le port **`8090`** (`http://localhost:8090/`).

- **Outils globaux (*Manage Jenkins â†’ Tools*)** :
  - **JDK** : Eclipse Temurin `21.0.13` (`JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot`).
  - **Maven** : installÃ© et nommÃ© exactement **`maven`** (`C:\Maven\apache-maven-3.9.16`).
- **Plugins requis** : `Git`, `GitHub`, `Pipeline` (`workflow-aggregator`), `SonarQube Scanner for Jenkins` (`sonar`), `Credentials` / `Credentials Binding`.
- **Credential SonarQube** :
  - Type : *Secret file*
  - ID : `sonarqube-token-file`
  - Valeur : fichier contenant le token global gÃ©nÃ©rÃ© dans SonarQube (**jamais versionnÃ© dans GitHub**).
- **Serveur SonarQube (*Manage Jenkins â†’ System â†’ SonarQube servers*)** :
  - Name : `sonarqube`
  - Server URL : `http://localhost:9999`
  - Injection de variables d'environnement activÃ©e (`SONAR_HOST_URL` injectÃ© via `withSonarQubeEnv('sonarqube')`).
- **Job Pipeline** :
  - Nom : **`cicd-microservices`**
  - Type : *Pipeline*
  - DÃ©finition : *Pipeline script from SCM* (`Git`, branche `*/main`, script path `Jenkinsfile`).
  - Build Trigger : cocher **`GitHub hook trigger for GITScm polling`**.

---

## 7. Configuration SonarQube

La stack SonarQube est isolÃ©e dans [`sonarqube-compose.yml`](sonarqube-compose.yml) afin de ne pas entrer en conflit avec d'autres projets ni avec le port hÃ´te `5432` dÃ©jÃ  occupÃ© sur Windows.

- **SonarQube** : `sonarqube:lts-community` (`9.9.8.100196`), exposÃ© sur **`http://localhost:9999`** (mapping `9999:9000`).
- **PostgreSQL** : `postgres:15-alpine`, accessible uniquement sur le rÃ©seau interne Docker `sonarqube-network` (**aucun port hÃ´te `5432` exposÃ©**).
- **Volumes persistants** : `sonarqube_db_data`, `sonarqube_data`, `sonarqube_extensions`, `sonarqube_logs`.
- **Projets configurÃ©s** : `car` et `client`.
- **Authentification** : mot de passe `admin` par dÃ©faut remplacÃ© dÃ¨s l'initialisation ; token d'analyse dÃ©diÃ© (`jenkins-cicd-token`) stockÃ© dans Jenkins Credentials (aucun secret dans le dÃ©pÃ´t Git).

---

## 8. Configuration Docker

Le fichier [`deploy/docker-compose.yml`](deploy/docker-compose.yml) orchestre l'ensemble de la plateforme sur le rÃ©seau bridge `microservices-network` :

| Service | Conteneur | Image / Build | Port hÃ´te â†’ conteneur | RÃ´le |
| --- | --- | --- | --- | --- |
| `mysql` | `mysql-container1` | `mysql:8.0` | `3306:3306` | Base MySQL (avec `healthcheck`) |
| `consul` | `consul-container` | `consul:1.15.4` | `8500:8500` | DÃ©couverte & configuration |
| `eureka-server` | `eureka-server` | `../server_eureka` | `8761:8761` | Registre Netflix Eureka |
| `gateway-service` | `gateway-service` | `../gateway` | `8888:8888` | API Gateway Spring Cloud |
| `client-service` | `client-service` | `../client` | `8088:8088` | API Clients (`/api/client`) |
| `voiture-service` | `voiture-service` | `../car` | `8089:8089` | API Voitures (`/api/car`) |
| `phpmyadmin` | `phpmyadmin-container` | `phpmyadmin/phpmyadmin` | `8081:80` | Administration MySQL |

Les quatre `Dockerfile` empaquettent directement les artefacts JAR prÃ©alablement compilÃ©s et testÃ©s par Jenkins (avec `eclipse-temurin:17-jre-alpine` et `.dockerignore` ne conservant que `target/*.jar`), Ã©vitant toute recompilation ou erreur rÃ©seau Maven Central dans Docker.

---

## 9. Configuration Ngrok et webhook GitHub

Pour exposer Jenkins (`localhost:8090`) Ã  GitHub :

1. DÃ©marrer le tunnel HTTPS :
   ```powershell
   ngrok http 8090
   ```
   *(L'authtoken Ngrok est configurÃ© localement dans `%LOCALAPPDATA%\ngrok\ngrok.yml` et n'est jamais publiÃ©.)*
2. RÃ©cupÃ©rer l'URL publique affichÃ©e par Ngrok (ou via `http://127.0.0.1:4040/api/tunnels`).
3. Dans le dÃ©pÃ´t GitHub : **Settings â†’ Webhooks â†’ Add webhook** :
   - **Payload URL** : `https://<sous-domaine>.ngrok-free.dev/github-webhook/`
   - **Content type** : `application/json`
   - **Which events?** : *Just the push event*
   - **Active** : cochÃ©
4. VÃ©rifier que chaque livraison renvoie un code HTTP `200` et dÃ©clenche automatiquement un nouveau build du job `cicd-microservices`.

---

## 10. Explication du `Jenkinsfile` et des stages

Le fichier [`Jenkinsfile`](Jenkinsfile) implÃ©mente un pipeline dÃ©claratif adaptÃ© Ã  Windows (`bat`), optimisÃ© pour une machine 8 Go de RAM grÃ¢ce Ã  une exÃ©cution parallÃ¨le par paires (`MAVEN_OPTS='-Xmx512m'`) :

1. **`Checkout`** : rÃ©cupÃ¨re le code source depuis GitHub via `checkout scm`.
2. **`Build & Test Core Services`** *(parallÃ¨le)* : exÃ©cute `mvn -B clean verify` **sans `-DskipTests`** sur `car` et `client`.
3. **`SonarQube Analysis`** *(parallÃ¨le)* : analyse `car` et `client` via `withSonarQubeEnv('sonarqube')` et `withCredentials([file(credentialsId: 'sonarqube-token-file', ...)])` avec `org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar`. Le prÃ©fixe `@powershell` empÃªche l'affichage de la commande et le token reste confinÃ© au gestionnaire de credentials Jenkins.
4. **`Build & Test Cloud Services`** *(parallÃ¨le)* : exÃ©cute `mvn -B clean verify` **sans `-DskipTests`** sur `gateway` et `server_eureka`.
5. **`Deploy Docker Compose`** : copie `deploy/.env.example` vers `deploy/.env` si absent, puis lance `docker compose up -d --build`.
6. **`Verify Services Availability`** : vÃ©rifie activement (avec retries jusqu'Ã  90 s) les endpoints HTTP d'Eureka, Consul, Client, Car, Gateway et phpMyAdmin.
7. **`Final Summary`** : affiche `docker compose ps` et l'ensemble des URLs d'accÃ¨s.
8. **Bloc `post`** : archive les rapports JUnit (`**/target/surefire-reports/*.xml`) et affiche le statut final.

---

## 11. Commandes essentielles

```powershell
# DÃ©marrer / arrÃªter SonarQube (port 9999)
docker compose -f sonarqube-compose.yml up -d
docker compose -f sonarqube-compose.yml ps

# PrÃ©parer les variables d'environnement locales (une seule fois)
Copy-Item deploy\.env.example deploy\.env

# Compiler et tester un microservice sans ignorer les tests
cd car
mvn -B clean verify

# DÃ©marrer / vÃ©rifier la stack microservices
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml ps

# Exposer Jenkins via Ngrok
ngrok http 8090
```

---

## 12. RÃ©sultats rÃ©els des tests et analyses

### 12.1 Builds & tests Maven (`mvn -B clean verify`, sans `-DskipTests`)

| Microservice | Tests exÃ©cutÃ©s | Ã‰checs | Erreurs | IgnorÃ©s | DurÃ©e | RÃ©sultat |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| `car` | 1 | 0 | 0 | 0 | 01:57 min | `BUILD SUCCESS` |
| `client` | 1 | 0 | 0 | 0 | 59,6 s | `BUILD SUCCESS` |
| `gateway` | 1 | 0 | 0 | 0 | 01:48 min | `BUILD SUCCESS` |
| `server_eureka` | 1 | 0 | 0 | 0 | 01:41 min | `BUILD SUCCESS` |

### 12.2 Analyses SonarQube (`9.9.8.100196` sur `http://localhost:9999`)

| Projet | Quality Gate | Lignes (`ncloc`) | Bugs | VulnÃ©rabilitÃ©s | Security Hotspots | Code Smells | Duplication | Notes (Rel. / SÃ©c. / Maint.) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `car` | **OK (Passed)** | 241 | 0 | 0 | 0 | 3 | 0,0 % | **A / A / A** |
| `client` | **OK (Passed)** | 185 | 0 | 0 | 0 | 1 | 0,0 % | **A / A / A** |

### 12.3 VÃ©rification des endpoints Docker Compose

Tous les conteneurs de la stack microservices (7 conteneurs) et de la stack SonarQube (2 conteneurs) sont opÃ©rationnels et rÃ©pondent `HTTP 200` :

| Service | URL vÃ©rifiÃ©e | Code HTTP | RÃ©ponse / Preuve |
| --- | --- | :---: | --- |
| Eureka Server | `http://localhost:8761` | `200` | `GATEWAY`, `SERVICE-CLIENT` et `SERVICE-CAR` enregistrÃ©s (**UP**) |
| Consul | `http://localhost:8500/v1/status/leader` | `200` | `"127.0.0.1:8300"` |
| Client Service | `http://localhost:8088/api/client` | `200` | JSON avec 3 clients (`Amine SAFI`, `Amal ALAOUI`, `Samir RAMI`) |
| Car Service | `http://localhost:8089/api/car` | `200` | `[]` (appel rÃ©ussi vers `SERVICE-CLIENT` via `gateway-service:8888`) |
| API Gateway | `http://localhost:8888/SERVICE-CLIENT/api/client` | `200` | Routage dynamique vers `SERVICE-CLIENT` validÃ© |
| phpMyAdmin | `http://localhost:8081` | `200` | Interface web accessible |
| SonarQube LTS | `http://localhost:9999` | `200` | `UP` (`9.9.8.100196`), projets `car` et `client` publiÃ©s |

---

## 13. Captures d'Ã©cran

### Pipeline Jenkins rÃ©ussi
![Pipeline Jenkins rÃ©ussi](screenshots/01-jenkins-pipeline.png)

### Stages du pipeline Jenkins
![Stages du pipeline Jenkins](screenshots/02-jenkins-stages.png)

### Analyse SonarQube â€” Microservice `car`
![Analyse SonarQube du microservice car](screenshots/03-sonarqube-car.png)

### Analyse SonarQube â€” Microservice `client`
![Analyse SonarQube du microservice client](screenshots/04-sonarqube-client.png)

### Conteneurs Docker dÃ©marrÃ©s
![Conteneurs Docker dÃ©marrÃ©s](screenshots/05-docker-containers.png)

### Livraison du webhook GitHub
![Livraison du webhook GitHub](screenshots/06-github-webhook.png)

### Build Jenkins dÃ©clenchÃ© automatiquement aprÃ¨s push
![Build Jenkins dÃ©clenchÃ© automatiquement](screenshots/07-github-auto-build.png)

---

## 14. DifficultÃ©s rencontrÃ©es et solutions apportÃ©es

1. **Images Docker obsolÃ¨tes & `COPY` cassÃ© dans `client/Dockerfile`**  
   L'image `openjdk:17-jdk-alpine` n'est plus disponible sur Docker Hub et l'Ã©tape finale de `client/Dockerfile` omettait `--from=builder /app/`.  
   *Solution :* migration cohÃ©rente des quatre `Dockerfile` vers `maven:3.9.9-eclipse-temurin-17` et `eclipse-temurin:17-jre-alpine`, et ajout de `.dockerignore`.
2. **Ã‰chec des tests `@SpringBootTest` sans MySQL local**  
   `car` et `client` tentaient de se connecter Ã  `jdbc:mysql://localhost:3306/...` lors de `mvn test`. De plus, `client/pom.xml` contenait un doublon `spring-boot-devtools`.  
   *Solution :* ajout de `h2` en scope `test` pour `car`, suppression du doublon dans `client/pom.xml`, et ajout de profils `src/test/resources/application.yml` (H2 en mÃ©moire, Eureka/Consul dÃ©sactivÃ©s) permettant d'exÃ©cuter `mvn clean verify` sans `-DskipTests`.
3. **DÃ©salignement des ports et URL inter-conteneurs dans `car`**  
   `client` Ã©coutait sur `8081` au lieu de `8088`, `car` sur `8082` au lieu de `8089`, et `CarService.java` appelait `http://localhost:8888/SERVICE-CLIENT` en dur.  
   *Solution :* externalisation via `@Value("${client.service.url:...}")` et passage explicite de `SERVER_PORT` et `CLIENT_SERVICE_URL` dans `deploy/docker-compose.yml`.
4. **Port hÃ´te `5432` dÃ©jÃ  occupÃ© sur Windows**  
   Une instance locale PostgreSQL occupait dÃ©jÃ  le port `5432`.  
   *Solution :* exposition interne uniquement du conteneur `sonarqube-postgres-tp` sur le rÃ©seau Docker `sonarqube-network` (aucun port `5432` mappÃ© vers l'hÃ´te).
5. **Authentification SonarQube `9.9.8 LTS` avec `sonar-maven-plugin:4.0.0.4121`**  
   SonarQube 9.9 LTS attend le paramÃ¨tre `sonar.login` pour le token d'analyse (`sonar.token` ayant Ã©tÃ© introduit dans SonarQube 10.x).  
   *Solution :* utilisation explicite de `-Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.login=%SONAR_AUTH_TOKEN%` dans le bloc `withSonarQubeEnv('sonarqube')` du `Jenkinsfile`.
6. **Enregistrement Eureka vers `localhost:8761` dans Docker**  
   Dans les `application.yml` d'origine, `eureka:` Ã©tait imbriquÃ© sous `spring.cloud.eureka:` et la variable `EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE` perdait la casse camelCase de la clÃ© `defaultZone` dans Spring Cloud.  
   *Solution :* injection explicite de `SPRING_APPLICATION_JSON` avec `eureka.client.serviceUrl.defaultZone` pointant vers `http://eureka-server:8761/eureka/` dans `deploy/docker-compose.yml`, permettant Ã  `GATEWAY`, `SERVICE-CLIENT` et `SERVICE-CAR` de s'enregistrer correctement (`UP`).

---

## 15. Conclusion

- **Déclenchement automatique validé :** chaque `git push` sur `main` envoie un événement `push` (HTTP `200`) via Ngrok vers Jenkins et démarre automatiquement le job `cicd-microservices` (`GitHubPushCause`).

Ce TP valide la mise en Å“uvre de bout en bout d'un pipeline CI/CD moderne et sÃ©curisÃ© reliant **GitHub**, **Ngrok**, **Jenkins**, **Maven**, **SonarQube** et **Docker Compose**. Chaque push dÃ©clenche automatiquement la compilation, les tests rÃ©els, l'inspection qualitÃ© et le dÃ©ploiement multi-services, tout en gardant les secrets strictement hors du contrÃ´le de version.

Vérification TP 32 du 31 décembre 2026 : pipeline Windows, Quality Gates car/client et déploiement Docker Compose validés lors du build manuel Jenkins nº 8.
