# Project — Ticketing Project

## Overview
This is a Java Spring Boot backend project (Maven) with TypeScript / Angular frontend assets in the same repository. The backend implements domain logic around projects, users and tasks and uses Spring Security and a persistence layer via JPA repositories. This README explains how to compile, configure, run, and test the application locally on macOS so a tester does not need to contact the author.

## Prerequisites
1. Java 11+ (preferably Java 17) installed and `java`/`javac` available on your PATH.  
2. Maven installed (`mvn` available).  
3. For frontend work: Node.js (12+) and npm or yarn if you plan to build/run the Angular app.  
4. Recommended IDE: IntelliJ IDEA 2024.1.3 (project tested in this environment).
5. Node Js (Angular).

## Project layout
- `src/main/java` — Spring Boot application code (controllers, services, repositories, models).  
- `src/main/resources` — application configuration, e.g. `application.properties`.  
- `src/test` — unit and integration tests.  
- Frontend (if present) usually under a directory like `cs50-frontend/`.

## Build the project
From the repository root on macOS Terminal:

    mvn clean package

This runs compilation and tests and produces an executable jar in `target/`.

## Run locally
Option A — Run with Maven (development):

    mvn spring-boot:run
    run the sql file which is in resource
    login credentials: username - filani@gmail.com, password - Abc1
Option B — Run from IntelliJ
1. Import the project as a Maven project.  
2. Let IntelliJ index and download dependencies.  
3. Locate the main application class (the one annotated with `@SpringBootApplication`) and run or debug it using Run/Debug configuration.

## Configuration
Edit `src/main/resources/application.properties` (or `application.yml`) to configure the runtime environment. Common settings:

- Server port:

    server.port=8080

- Datasource for H2 (quick local test):

    spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
    spring.datasource.driverClassName=org.h2.Driver
    spring.datasource.username=sa
    spring.datasource.password=
    spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
    spring.h2.console.enabled=true

- Datasource for PostgreSQL (example):

    spring.datasource.url=jdbc:postgresql://localhost:5432/yourdb
    spring.datasource.username=yourusername
    spring.datasource.password=yourpassword
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

- Spring profile:

    spring.profiles.active=dev

Environment variables also work and override `application.properties`. For CI or container runs prefer environment variables.

## Security notes
Some service code accesses the current authenticated user using `SecurityContextHolder` and repository `findByUserName(...)`. When testing endpoints that require authentication:
- Provide a valid authentication (login endpoint if implemented), or
- Use a test profile that disables security, or
- Configure an in-memory user during development.

If you see `NoSuchElementException` from Optional `.get()` calls, verify the database has the required seed data (users, managers) or adjust your test data creation.

## Database initialization and seed data
The project may expect certain users or projects to exist. For quick local development:
- Use H2 memory DB and create seed data via `data.sql` in `src/main/resources`, or
- Use your preferred migration tool (Flyway / Liquibase) if the project already includes it.

## Tests
Run unit and integration tests from the terminal:

    mvn test

In IntelliJ: right-click the test directory or an individual test class and Run.

If tests fail due to missing DB or security setup, run them with an embedded profile configured for tests (check `src/test/resources` for test configuration).

## Common pitfalls & troubleshooting
1. "Port already in use" — change `server.port` or stop the conflicting process.  
2. "Cannot connect to datasource" — verify `spring.datasource.*` properties and that the DB server is running.  
3. `NoSuchElementException` while calling `.get()` on Optional — ensure DB contains the expected rows (users, managers). The service code sometimes calls `repository.findById(...).get()` without checking. Seed required entities or update tests accordingly.  
4. Security: unauthorized / 401 errors — ensure you provide proper authentication or use a dev profile with relaxed security for local testing.

## Frontend (Angular) build (if applicable)
If the frontend is present and uses npm:
    

    cd cs50-frontend
    npm install
    npm install -g @angular/cli@latest
    npm run build

You can serve the frontend locally with `ng serve` or `npm start` depending on the project scripts. When building for production, the frontend assets usually go into a `dist` folder and can be served by Spring Boot static resources or a separate server.

## How to test basic functionality (example workflow)
1. Start the backend (`mvn spring-boot:run`).  
2. Ensure a manager user exists (seed DB or create directly in Database together with some Roles).  
3. Use an HTTP client (curl, Postman) to call APIs. If the app requires authentication, authenticate first.  
4. Create a project through the API or repository seed and then verify listing, update, complete, and delete operations behave as expected.

## Logging & debugging
- Logs are printed to STDOUT by default. Adjust logging in `application.properties` using `logging.level=DEBUG` for more detail.  
- Use IntelliJ remote debugger or run in debug mode to inspect runtime behavior.

## Packaging & deployment
- For containerization: build the jar with `mvn clean package`, then create a Docker image that runs `java -jar`.  
- Provide environment variables for DB connectivity and secrets in your container runtime.

## Notes specific to current codebase
- Services use Spring `@Service` and `@Lazy` in some constructor injections to avoid circular dependencies.  
- Some repository calls in the service layer use `Optional.get()` directly; ensure that callers/tests provide data, or adjust to use safe Optional handling if you modify the code.

## Final tips
- Prefer running with an in-memory Postgres profile for fast local testing.  
- Confirm which Spring profile the app uses locally (dev/test) and provide matching `application.properties` as needed.  
- If a test fails, read the test stacktrace for missing seed data or security context issues.

## Video of the project
- https://drive.google.com/file/d/1-BmdG9RttU-nPuuG3TKCVZ-Ofa7Nv0oQ/view?usp=sharing

This README provides the steps needed to compile, configure, run and test the application locally. If you follow the build and config sections above you should be able to run the app and exercise its functionality without additional assistance.