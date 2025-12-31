# Sales Service - Microservice Spring Boot

Projet refactorisé et personnalisé de microservice Spring Boot pour la gestion des ventes avec pipeline CI/CD.

## Description

Ce projet est un microservice Spring Boot qui expose des API REST pour la gestion des ventes. Il est configuré avec un pipeline CI/CD complet utilisant Jenkins, GitHub, Docker et ngrok.

## Stack Technique

- Spring Boot 3.2.1
- Java 17
- Maven
- PostgreSQL
- Docker
- Jenkins
- ngrok

## Structure du Projet

```
sales-service/
├── src/
│   ├── main/java/          # Code source
│   ├── main/resources/     # Configuration
│   └── test/java/          # Tests
├── Dockerfile              # Configuration Docker
└── pom.xml                # Configuration Maven
```

## Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur
- Docker et Docker Compose
- Jenkins (local ou conteneurisé)
- Compte ngrok (pour l'exposition publique)
- Repository GitHub

## Installation

### 1. Build avec Maven

```bash
cd sales-service
./mvnw clean install
```

### 2. Lancer l'application

```bash
./mvnw spring-boot:run
```

L'application démarre sur `http://localhost:8282`

### 3. Build avec Docker

```bash
cd sales-service
docker build -t sales-service:latest .
docker run -p 8282:8282 sales-service:latest
```

## Configuration CI/CD

### Pipeline Jenkins

Le pipeline Jenkins automatise les étapes suivantes :
1. Checkout - Récupération du code depuis GitHub
2. Build - Compilation avec Maven
3. Test - Exécution des tests unitaires
4. Docker Build - Construction de l'image Docker
5. Docker Push - Publication sur Docker Hub (optionnel)
6. Deploy - Déploiement automatique

### Configuration GitHub Webhook

1. Installer ngrok pour exposer Jenkins publiquement :
   ```bash
   ngrok http 8080
   ```

2. Configurer le webhook GitHub :
   - URL : `https://YOUR_NGROK_URL/github-webhook/`
   - Content type : `application/json`
   - Events : `Push events`

3. Configurer Jenkins :
   - Installer le plugin "GitHub Integration"
   - Créer un nouveau job de type "Pipeline"
   - Activer "GitHub hook trigger for GITScm polling"

## Endpoints API

### Health Check

```bash
GET /
```

### Autres endpoints

```bash
GET /user          # Liste des utilisateurs
GET /presentation  # Détails du service
```

## Configuration Base de Données

Par défaut, l'application utilise H2 (en mémoire). Pour PostgreSQL en production, configurez dans `application.properties` :

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/salesdb
spring.datasource.username=postgres
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```

## Tests

Exécuter les tests :

```bash
cd sales-service
./mvnw test
```

## Docker Compose (Optionnel)

Créez un `docker-compose.yml` pour orchestrer les services :

```yaml
version: '3.8'
services:
  sales-service:
    build: ./sales-service
    ports:
      - "8282:8282"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
    depends_on:
      - postgres
      
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: salesdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```

## Auteur

**Fadoua Ougas**
