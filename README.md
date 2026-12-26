# DevQuery

A reactive question-and-answer backend exploring event-driven architecture, full-text search and Command Query Responsibility Segregation (CQRS).

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.11.1-005571?style=flat-square&logo=elasticsearch)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## Overview

DevQuery is a learning-oriented backend project that separates transactional storage from search-oriented reads. It explores reactive APIs, asynchronous event processing and maintainable backend design.

## Architecture

![CQRS architecture diagram](./CQRS_diagram.png)

The documented design uses MongoDB for transactional data, Kafka for asynchronous events, and Elasticsearch for search. Spring WebFlux provides the reactive HTTP layer.

## Features described in the project

- Reactive REST APIs for questions and answers.
- Full-text search with Elasticsearch, including fuzzy matching and weighted title scoring.
- Asynchronous content moderation through WebClient and the Purgomalum API.
- Cursor-based and offset-based pagination.
- Timestamp-based polling for new questions.
- Event-driven view-count tracking and search synchronization.

## Design concepts

| Concept | Purpose |
| --- | --- |
| CQRS | Separate transactional writes from search-oriented reads |
| Strategy pattern | Route event processing to specialized handlers |
| Mapper / adapter | Convert persistence models into search documents and response DTOs |
| Reactive programming | Compose asynchronous operations with Project Reactor |

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.5.5, Spring WebFlux |
| Persistence | Reactive MongoDB |
| Messaging | Apache Kafka |
| Search | Elasticsearch 8.11.1 |
| Build | Gradle wrapper |
| Testing dependencies | JUnit 5, Spring Boot Test, Reactor Test |
| Local infrastructure | Docker Compose |

## Getting started

### Prerequisites

- JDK 17
- Git
- Docker with Docker Compose
- MongoDB running locally on port 27017
- Kafka broker running locally (check the application's Kafka configuration)

### 1. Clone the repository

```bash
git clone https://github.com/Azeem9625/DevQuery.git
cd DevQuery
```

### 2. Start infrastructure

Start MongoDB and Kafka using the installation instructions for your operating system. Then start Elasticsearch:

```bash
docker compose up -d
```

The supplied Compose file starts Elasticsearch only; MongoDB and Kafka must be started separately. Elasticsearch security is disabled in this local development configuration. Do not expose it publicly.

### 3. Start the application

Windows PowerShell:

```powershell
.\gradlew.bat bootRun
```

Linux / macOS:

```bash
./gradlew bootRun
```

### Local configuration

| Service | Address |
| --- | --- |
| Application | http://localhost:8080 |
| MongoDB | localhost:27017 |
| Database | quora_db |
| Elasticsearch | http://localhost:9200 |

Configuration is located in `src/main/resources/application.yml`.

## API notes

The existing project documentation identifies `GET /api/questions/poll` as a timestamp-based polling endpoint. Consult the controller source for exact request parameters, response schemas and other routes.

## Testing

Run the configured Gradle test task:

```powershell
.\gradlew.bat test
```

On Linux / macOS, use `./gradlew test`. Test results and performance benchmarks are not reported here.

## Project status and attribution

This repository is a learning adaptation of an existing Quora-style backend project. Original source attribution and license permissions should be confirmed before redistribution. The architecture and feature descriptions reflect the existing project documentation; deployment, load capacity and end-to-end execution have not been independently verified.
