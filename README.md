# Demo Java Jenkins Pipeline

Application Spring Boot pour démontrer un pipeline CI/CD avec Jenkins.

## Prérequis

- Java 17
- Maven 3.9+
- Docker
- Jenkins

## Lancer localement

\\\ash
mvn spring-boot:run
\\\

L'application sera disponible sur http://localhost:8080

## Build avec Maven

\\\ash
mvn clean package
\\\

## Build avec Docker

\\\ash
docker build -t demo-java .
docker run -p 8080:8080 demo-java
\\\

## Endpoints

- \/\ - Page d'accueil
- \/api/status\ - Status de l'application
- \/actuator/health\ - Health check
