# DESIGN.md

## Purpose
This document explains the technical design and implementation choices of the project. It gives a tour of the internal architecture, main modules, data model, security decisions, testing strategy, build/deployment approach, and trade-offs considered. The goal is to make the codebase and rationale understandable to reviewers and maintainers without additional questions.

## High-level architecture
The project is a Java Spring Boot backend with an optional Angular TypeScript frontend in the same repository. The backend follows a layered architecture:

- Controller layer: HTTP endpoints, request validation, mapping to service DTOs.
- Service layer: business logic, transaction boundaries, cross-entity orchestration.
- Repository layer: Spring Data JPA interfaces for persistence.
- Domain/model layer: JPA entities and value objects.
- Configuration layer: Spring configuration, profiles, security, datasource setup.

This separation isolates concerns, makes testing easier (unit tests for services, integration tests for controllers/repositories), and keeps controllers slim.

## Module structure and packages
The Java code is organized by feature, not by technical role only. Typical packages:

- `com.example.app.controller` — REST controllers and request/response DTOs.
- `com.example.app.service` — service classes that implement business rules.
- `com.example.app.repository` — `JpaRepository` interfaces.
- `com.example.app.model` — JPA entities and enums.
- `com.example.app.config` — Spring configuration, security, beans for profiles.
- `com.example.app.dto` — optional DTOs and mappers.

Feature-oriented packaging reduces coupling between unrelated features and makes navigation easier as the codebase grows.

## Persistence model
- JPA (Hibernate) is used as the ORM to map domain entities to relational tables.
- Primary keys are Long with `@GeneratedValue` unless a natural key provides clear benefits.
- Relations (OneToMany, ManyToOne) are configured with explicit fetch types: use LAZY by default to avoid N+1 fetch problems; use `@EntityGraph` or fetch joins in repository queries for controlled eager loading.
- Repositories return `Optional<T>` for single-row lookups. Some service code may call `.get()` on Optionals; where possible, services validate and report meaningful errors instead of letting `NoSuchElementException` leak.

### Database migrations
- The project can use Flyway or Liquibase (choose one if included). For quick local development, H2 in-memory DB with `data.sql` is available. CI/test profile runs migrations to ensure schema parity.

## Security
- Spring Security provides authentication/authorization.
- Default approach: stateless JWT or session-based auth depending on configuration. For test and local dev, a `dev` profile may seed an in-memory user or disable security for automated tests.
- Controller methods use method-level security (`@PreAuthorize`) where business rules are role-dependent.
- Sensitive configuration (DB passwords, JWT signing keys) are injected via environment variables; `application.properties` contains example placeholders only.

## Transaction management and error handling
- Services annotate transactional boundaries with `@Transactional` at service-method scope to keep transactions clear and testable.
- Checked validation and domain errors are expressed as specific exceptions (e.g., `EntityNotFoundException`, `ValidationException`) and mapped to appropriate HTTP status codes by a global `@ControllerAdvice`.
- Avoid large transactional units that mix read-only queries with long-running operations.

## Concurrency and consistency
- For operations that can conflict (e.g., concurrent updates to the same resource), optimistic locking with `@Version` is recommended.
- For high-contention paths where optimistic locking proves noisy, switch to pessimistic locking only after profiling.

## Caching
- Simple caching can be enabled with Spring Cache for read-heavy resources. Cache eviction and TTLs are configured per service. Keep caches small and coherent; prefer TTL over manual invalidation where practical.

## API design
- RESTful endpoints use plural nouns and resource-based paths.
- Pagination and filtering use standard query parameters (`page`, `size`, `sort`, plus feature-specific filters).
- Responses use consistent envelope/DTO shapes to decouple internal domain changes from API contracts.
- OpenAPI / Swagger annotation support is included so the API is self-documenting.

## Frontend integration (Angular)
- The frontend (if present) builds with npm/yarn and produces assets to `dist/`.
- For simple deployments, built assets are copied into `src/main/resources/static` or served by a separate static server.
- CORS is configured on the backend with a whitelist of allowed origins for development and production profiles.

## Testing strategy
- Unit tests: fast, isolated, mock repositories for service-level logic (JUnit 5 + Mockito).
- Integration tests: Spring Boot test slice or full context with an embedded H2 database to test controllers and repositories together.
- Test profile: `src/test/resources/application.properties` configures an embedded DB, test users, and disables external integrations.
- CI: `mvn -DskipTests=false test` in pipeline. Include code-quality checks (SpotBugs, Checkstyle) where configured.

## Build and deployment
- Maven builds the backend (`mvn clean package`), producing an executable jar.
- Containerization: Dockerfile builds the jar and uses a slim JRE image. Runtime configuration is via environment variables.
- Deploy to scale by running multiple instances behind a load balancer; externalize session state (stateless JWT preferred) and use a managed database.

## Logging and metrics
- Use SLF4J + Logback. Default logging configuration prints to STDOUT for container compatibility.
- Instrument key service operations for traces and metrics (Micrometer) and export to Prometheus/Grafana if monitoring is required.

## Trade-offs and alternatives considered
- Monorepo vs separate frontend repo: keeping frontend and backend together simplifies local development and pairing, but increases repository size and coupling. If the frontend becomes independently deployable, split into a dedicated repo.
- JPA/Hibernate chosen for productivity and portability. For extremely high throughput, a lower-level approach (e.g., r2dbc or direct JDBC with connection pooling and hand-tuned SQL) might be needed.
- DTOs vs direct entity exposure: DTOs increase code but provide API stability and security (avoid lazy-loading and accidental data leakage).

## Known limitations and future work
- Some services currently use `Optional.get()` unsafely — refactor to explicit validation and custom exceptions.
- Add more fine-grained integration tests around security flows and upgrade test fixtures to use Flyway migrations for parity with production.
- Add distributed tracing and structured logging fields for easier debugging in production.

## How to read the codebase quickly
1. Start at the main Spring Boot application class in `src/main/java` to see enabled profiles and initializers.
2. Open `config` package to understand security, datasource, and beans.
3. Inspect a single feature end-to-end: controller → service → repository → entity.
4. Run the application locally with the `dev` profile (H2) to exercise endpoints and seed data.

## Conclusion
Design choices prioritize maintainability, testability, and clear separation of concerns. The architecture is standard Spring Boot layered style, enabling new developers to find and extend features quickly. The document records assumptions and trade-offs to guide reviewers and future contributors.