# VProfile CICD Application
Test feature-x branch
VProfile is a Java 17 Maven web application built with Spring MVC and deployed as a WAR on Apache Tomcat 10. It provides account registration and profile management, with MySQL, Memcached, RabbitMQ, and Elasticsearch integrations.

## Technology stack

- Java 17
- Maven
- Spring MVC / Spring Security / Spring Data JPA
- Hibernate
- JSP
- MySQL
- Memcached
- RabbitMQ
- Elasticsearch
- Docker
- Apache Tomcat 10
- GitHub Actions
- SonarQube

## Prerequisites

- JDK 17 or later
- Maven 3.9+
- Docker and Docker Compose (optional, for containerized dependencies)
- Access to MySQL, Memcached, RabbitMQ, and Elasticsearch

## Local build

Build and package the application:

```bash
mvn clean package
```

Run the test suite:

```bash
mvn test
```

The generated WAR is written to `target/vprofile-v2.war`.

## Configuration

The application configuration is in `src/main/resources/application.properties`.

Configure the following services before starting the application:

- `jdbc.*` - MySQL connection
- `memcached.*` - Memcached hosts and ports
- `rabbitmq.*` - RabbitMQ connection
- `elasticsearch.*` - Elasticsearch host and cluster settings

The default service host names assume the services are reachable through a container or network with names such as `vprodb`, `vprocache01`, and `vpromq01`.

## Run locally with Tomcat

1. Build the WAR:

   ```bash
   mvn clean package
   ```

2. Deploy `target/vprofile-v2.war` to a Tomcat 10 server and start Tomcat.

3. Open `http://localhost:8080/` when deployed as the Tomcat ROOT application.

## Run with Docker

Build and run the image using the multistage Dockerfile:

```bash
docker build -f Docker-files/app/multistage/Dockerfile -t vprofile .
docker run --rm -p 8080:8080 vprofile
```

The container serves the application on port `8080`.

## CI/CD

The workflow in `.github/workflows/ci.yml` performs two separate flows:

- Pull requests to `main`: Maven build and tests, Checkstyle, SonarQube scan, and quality gate check.
- Pushes to `main`: builds and pushes a Docker image to Amazon ECR, then opens or updates a pull request in the Helm repository with the new image tag.

Configure these GitHub repository or environment values before running the workflow:

| Name | Type | Purpose |
|---|---|---|
| `SONAR_TOKEN` | Secret | SonarQube authentication |
| `SONAR_HOST_URL` | Variable | SonarQube server URL |
| `AWS_ACCESS_KEY_ID` | Secret | AWS authentication |
| `AWS_SECRET_ACCESS_KEY` | Secret | AWS authentication |
| `AWS_REGION` | Variable | AWS region |
| `ECR_REPOSITORY` | Variable | Amazon ECR repository name |
| `HELM_REPO_NAME` | Variable | Helm repository name |
| `GITOPS_PAT` | Secret | Helm repository checkout and pull-request authentication |
| `HELM_REPO_USER` | Secret or variable | Git identity used by the Helm update commit |

## Project structure

```text
.github/workflows/  GitHub Actions CI/CD workflow
Docker-files/       Application, database, and web Docker configurations
src/main/java/      Java application source
src/main/resources/ Application and database configuration
src/main/webapp/    JSP views and web resources
src/test/java/      Unit tests
pom.xml             Maven build configuration
sonar-project.properties
                    SonarQube project settings
```
