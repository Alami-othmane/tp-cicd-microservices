# TP CI/CD : microservices avec Jenkins, SonarQube et Docker

Ce projet met en place une chaîne CI/CD pour une application Java Spring Boot composée de quatre microservices. Il part du dépôt [lachgar/jenkins2](https://github.com/lachgar/jenkins2) et présente la configuration et les vérifications réalisées pendant le TP.

**Auteur :** Othmane Alami-Merrouni

**Branche :** `main`

## Architecture et fonctionnement

Un push GitHub déclenche Jenkins via un webhook et Ngrok. Le pipeline récupère le code, compile et teste les services avec Maven, analyse `car` et `client` dans SonarQube, puis déploie la stack avec Docker Compose et vérifie sa disponibilité.

Les dossiers `server_eureka`, `gateway`, `client` et `car` correspondent aux services. La stack comprend aussi MySQL, Consul et phpMyAdmin. Le fichier [Jenkinsfile](Jenkinsfile) décrit le pipeline ; [deploy/docker-compose.yml](deploy/docker-compose.yml) orchestre les conteneurs.

## Mise en place
### Prérequis

Le TP a été réalisé sous Windows avec Jenkins sur `localhost:8090`, JDK Temurin 21, Maven 3.9.16, Docker Desktop, SonarQube 9.9 LTS et Ngrok. Dans Jenkins, Maven est nommé `maven` ; les plugins Git, GitHub, Pipeline, SonarQube Scanner et Credentials sont nécessaires.
### Configuration Jenkins

Dans Jenkins, configurer le serveur SonarQube sous le nom `sonarqube` avec l'URL `http://localhost:9999` et un credential Secret file nommé `sonarqube-token-file`. Créer le job Pipeline `cicd-microservices` depuis le dépôt Git, branche `*/main`, chemin `Jenkinsfile`, avec le déclencheur GitHub activé.
### Démarrage et déclenchement

Depuis la racine du dépôt, démarrer SonarQube avec `docker compose -f sonarqube-compose.yml up -d`. Copier `deploy/.env.example` vers `deploy/.env`, puis adapter les valeurs locales sans versionner les secrets.

Après compilation des JAR par le pipeline, lancer ou vérifier la stack avec `docker compose -f deploy/docker-compose.yml up -d --build` et `docker compose -f deploy/docker-compose.yml ps`. Pour un test local, exécuter `mvn -B clean verify` dans le dossier du service concerné.

Pour le déclenchement automatique, `ngrok http 8090` fournit une URL HTTPS temporaire. Le webhook GitHub utilise cette URL suivie de `/github-webhook/`, en `application/json`, pour les push. Une livraison HTTP 200 a été vérifiée. Si le tunnel change, il faut mettre à jour l'URL du webhook.

## Résultats et captures

Le build Jenkins #9 s'est terminé avec succès après un push GitHub. La vue des étapes permet de suivre le parcours du pipeline.

![Build Jenkins réussi](screenshots/01-jenkins-build.png)

![Étapes du pipeline Jenkins](screenshots/02-jenkins-stages.png)

Les tableaux SonarQube présentent les analyses des services `car` et `client`.

![Analyse SonarQube du service car](screenshots/03-sonarqube-car.png)

![Analyse SonarQube du service client](screenshots/04-sonarqube-client.png)

La capture Docker montre les conteneurs de la stack ; celle de GitHub montre la livraison du webhook.

![Conteneurs Docker](screenshots/05-docker-containers.png)

![Livraison du webhook GitHub](screenshots/06-github-webhook.png)

## En cas de problème

Si un push ne lance pas le job, vérifier le tunnel Ngrok, l'URL du webhook et ses livraisons récentes dans GitHub, puis le déclencheur du job Jenkins.

En cas d'échec, consulter la console Jenkins à l'étape concernée. Pour SonarQube, vérifier que le serveur et le credential sont accessibles ; pour Docker, vérifier les conteneurs et leurs journaux.
