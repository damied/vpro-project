# VProfile — Java CI/CD Pipeline & Deployment

> **Note on this project:** The application itself (Spring MVC codebase) is
> the widely-used "vprofile" Java DevOps training stack, used to practice
> real-world CI/CD tooling. **What's mine here is the pipeline and deployment
> work** — I built and ran the Jenkins pipeline, configured the SonarQube
> quality gate and Nexus publishing, wrote the Ansible playbooks, and
> deployed the app to Tomcat on both a local WSL2 environment and AWS EC2.

A Java/Spring MVC application deployed through a full Jenkins CI/CD pipeline,
with Ansible-automated provisioning and deployment to Tomcat on both local
and AWS environments.

## What this project demonstrates

- **CI/CD pipeline (Jenkins, declarative):**
  - Build — `mvn clean install`
  - Unit tests — `mvn test`
  - Integration tests — `mvn verify`
  - Static analysis — Checkstyle
  - Code quality gate — SonarQube
  - Artifact publishing — Nexus Repository Manager
- **Configuration management (Ansible):** playbooks automate Tomcat setup
  and application deployment, including backup of the previous artifact
  before rollout and rollback handling if a deploy fails.
- **Deployment targets:** validated both locally (WSL2) and on AWS EC2.

## Tech stack

Java · Spring MVC · Spring Security · Spring Data JPA · Maven · Jenkins ·
SonarQube · Nexus · Ansible · Tomcat · MySQL · AWS EC2

## Prerequisites

- JDK 17
- Maven 3
- MySQL 8

## Database

MySQL dump file is provided at `src/main/resources/db_backup.sql`.

```bash
mysql -u <user_name> -p accounts < db_backup.sql
```

## Pipeline stages (Jenkinsfile)

1. **BUILD** — compiles and packages the WAR, archives the artifact
2. **UNIT TEST** — runs unit tests
3. **INTEGRATION TEST** — runs integration tests
4. **CODE ANALYSIS (Checkstyle)** — static analysis report
5. **CODE ANALYSIS (SonarQube)** — quality gate check
6. **Publish to Nexus** — uploads the versioned WAR + POM to the release repo

## Deployment (Ansible)

`ansible/site.yml` orchestrates two playbooks:

- `tomcat_setup.yml` — provisions Tomcat
- `vpro-app-setup.yml` — pulls the latest artifact from Nexus, backs up the
  currently deployed `ROOT` webapp, deploys the new WAR, and restarts Tomcat
  (with rollback to the previous version if deployment fails)

## Notes

This project is built on the widely used "vprofile" Java DevOps reference
stack. It was used here specifically to practice and demonstrate the
CI/CD and deployment workflow end-to-end (Jenkins → SonarQube → Nexus →
Ansible → Tomcat) on both a local WSL2 environment and AWS EC2.
