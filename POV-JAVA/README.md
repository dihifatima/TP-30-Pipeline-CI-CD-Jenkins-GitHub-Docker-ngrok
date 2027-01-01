# TP 30 : Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

## Objectif
Déployer automatiquement une application Spring Boot à chaque `git push`.

```
git push → GitHub → webhook → ngrok → Jenkins → Maven → image Docker → conteneur (port 8585)
```

## Technologies
- Java 17, Spring Boot 3.2.1, Maven 3.9.6
- H2 (tests), pilote PostgreSQL
- Jenkins (conteneur Docker), Docker, GitHub, ngrok

## Structure
```
POV-JAVA/
├── Dockerfile
├── pom.xml
└── src/
```

## 1. Lancer Jenkins avec accès à Docker
`Dockerfile` de Jenkins, à placer dans un dossier séparé :

```dockerfile
FROM jenkins/jenkins:lts-jdk21
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
```

```powershell
docker build -t jenkins-docker .
docker run -d --name jenkins -u root -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock --restart unless-stopped jenkins-docker
```

> `-u root` avec `docker.sock` donne le contrôle de l'hôte : réservé à un TP en local.

## 2. Configurer Jenkins
- Plugins : Pipeline, Git, GitHub, GitHub Integration, Pipeline: Stage View
- **Manage Jenkins → Tools** : Maven nommé `maven`, version 3.9.6, installation automatique

## 3. Tester en local (sans installer Maven)
```powershell
cd POV-JAVA
docker run --rm -v "${PWD}:/app" -v maven_repo:/root/.m2 -w /app maven:3.9.6-eclipse-temurin-17 mvn clean install
```

H2 a été ajouté en portée `test`, car aucune URL de base de données n'est configurée.

## 4. Pipeline
Job de type **Pipeline**, avec le déclencheur **GitHub hook trigger for GITScm polling**.

```groovy
pipeline {
    agent any
    tools { maven 'maven' }
    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/dihifatima/TP-30-Pipeline-CI-CD-Jenkins-GitHub-Docker-ngrok.git'
            }
        }
        stage('Build') {
            steps { dir('POV-JAVA') { sh 'mvn clean install' } }
        }
        stage('Create Docker Image') {
            steps { dir('POV-JAVA') { sh 'docker build -t dihifatima/pos .' } }
        }
        stage('Run') {
            steps {
                sh 'docker rm -f test-pos || true'
                sh 'docker run --name test-pos -d -p 8585:8282 dihifatima/pos'
            }
        }
    }
}
```

## 5. Déclenchement automatique
1. Lancer ngrok :
```powershell
docker run -it --rm -e NGROK_AUTHTOKEN=VOTRE_TOKEN ngrok/ngrok:latest http host.docker.internal:8080
```
2. GitHub → **Settings → Webhooks → Add webhook** :
   - Payload URL : `https://<url-ngrok>/github-webhook/`
   - Content type : `application/json`
   - Événement : push
3. Lancer un premier build manuel, puis faire un `git push`.

L'application répond sur http://localhost:8585.

## Résultats
Le webhook répond **200 OK** et le build #2 a traité le nouveau commit.

| Étape | Build #1 | Build #2 |
|---|---|---|
| Git Clone | 5 s | 2 s |
| Build | 2 min 9 s | 17 s |
| Create Docker Image | 46 s | 33 s |
| Run | 1 s | 4 s |

![Livraison du webhook](captures/webhook-200.png)
![Requêtes reçues par ngrok](captures/ngrok.png)
![Stage View Jenkins](captures/stage-view.png)

## Auteur
Dihi Fatima, EMSI Marrakech
