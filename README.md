# Project Tracker — Full-Stack CRUD Application

![Conceptual project tracker architecture](docs/cover.png)

A full-stack Java learning project for managing projects, work items, statuses and team members. It demonstrates how a relational data model can be connected to a web interface through REST APIs and service-layer logic.

## Features

- Project and work-item management
- Team-member, type and status entities
- REST endpoints, DTOs and service/repository layers
- MySQL persistence with Spring Data JPA and Hibernate
- Flyway migrations and seed data
- Vue.js, Axios, Thymeleaf and Bootstrap web interfaces

## Architecture

```mermaid
flowchart LR
    A[Vue / Thymeleaf UI] --> B[Spring MVC / REST Controllers]
    B --> C[Service Layer]
    C --> D[Spring Data JPA]
    D --> E[(MySQL)]
    F[Flyway migrations] --> E
```

## Run locally

Requirements: JDK 8 (as specified by the project), MySQL, Maven or the included Maven wrapper.

1. Clone the repository.
2. Open the actual application folder: `cd project-tracker-main`.
3. Create a local MySQL database named `bugtracker`. Set your own local database credentials in environment variables or an ignored configuration file; never commit passwords.
4. Start the application with `mvn spring-boot:run` (or the Maven wrapper).
5. Open `http://localhost:8085`.

The current project uses Spring Boot 2.2.7. Setup notes are based on the checked-in configuration; the app has not been executed as part of this README update.

## Code map

| Folder | Responsibility |
| --- | --- |
| `RestControllers` | HTTP/API endpoints |
| `Services` | Business logic |
| `Repositories` | Database operations |
| `Entities`, `DTO` | Domain and transfer models |
| `src/main/resources/db/migration` | Database migrations |
| `src/main/resources/templates` | Web views |

## Project provenance

This repository contains an existing Spring CRUD example under the original `com.mihneacristian.project_tracker` namespace. It is presented as a study/learning repository; the [original project README](project-tracker-main/README.md) and attribution are preserved.
