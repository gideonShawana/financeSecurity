# Financial Management System

A Java-based backend API developed as a Centennial College academic group assignment to explore financial data management, backend architecture, database integration and cloud deployment concepts.

## Project overview

The application organizes financial information around four domain entities: advisors, clients, portfolios and securities (financial instruments). The source code follows a layered architecture with controllers, services, repositories and domain models.

## Technology stack

- Java 21
- Spring Boot 3.2
- Spring Web and WebFlux
- Reactive MongoDB integration
- Maven and Maven Wrapper
- Docker
- AWS (academic deployment context)
- Spring Boot Test and Reactor Test dependencies

## Project structure

| Layer | Purpose |
| --- | --- |
| Controller | API request handling |
| Service | Application and business logic |
| Repository | Database access |
| Model | Financial domain entities |
| Resources | Application configuration |
| Tests | Application test sources |

## Learning objectives

- Design backend APIs using Spring Boot.
- Model financial entities and integrate a NoSQL database.
- Separate application responsibilities using layered architecture.
- Explore reactive programming, containerization and cloud deployment.

## Local development

Review the application configuration and configure a local or authorized MongoDB instance before running. Use environment-specific configuration and do not commit credentials.

With Java 21 installed, run the Maven Wrapper from the repository root:

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

A Dockerfile is also included for containerization. The application has not been independently validated for production use.

## Academic assignment disclaimer

This repository contains coursework developed for educational purposes as part of a Centennial College group assignment. It is a learning project, not a production-ready financial platform, investment service or commercial product. AWS-related materials originated from the academic deployment exercise and should not be treated as current infrastructure configuration or reusable credentials. Any real credentials must be revoked or rotated and kept outside version control.

The repository is presented as an academic portfolio example of backend development, database integration and cloud deployment concepts. No claim of production security, regulatory compliance or financial suitability is made.
