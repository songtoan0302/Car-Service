# Car Service

A Spring Boot REST service for managing a car inventory, with layered architecture, Bean Validation, Liquibase migrations and a global error contract.

## Features

- CRUD for `Car` resources under `/api/v1/cars` (create, get by id, list, update, delete one, delete all).
- Paginated listing with 1-based `pageNum`/`pageSize` and optional multi-field sorting (`PagingReq` / `PagingRes`).
- Two-stage validation: Bean Validation on request DTOs (`@Validated`), plus programmatic validation of the entity and response DTO through a reusable `ModelValidator<T>` base class.
- Centralised error handling with `@RestControllerAdvice`: a custom exception hierarchy (`BaseException`, `BadRequestException`, `NotFoundException`, `InternalServerException`) mapped to a uniform JSON body (`error`, `message`, `timestamp`).
- Database schema versioned with Liquibase (`car` table changelog).
- Spring Cache annotations (`@Cacheable`, `@CachePut`, `@CacheEvict`) on the service layer, enabled with `@EnableCaching`.
- GitHub Actions workflow that builds the project with Maven on push to `main`.

## Tech stack

| Area | Technology | Version (from `pom.xml`) |
|---|---|---|
| Language | Java | 11 |
| Framework | Spring Boot (parent) | 2.7.1 |
| Web | spring-boot-starter-web | managed by Boot 2.7.1 |
| Persistence | spring-boot-starter-data-jpa (Hibernate) | managed by Boot 2.7.1 |
| Validation | spring-boot-starter-validation | managed by Boot 2.7.1 |
| Database | MySQL (`mysql-connector-java`) | managed by Boot 2.7.1 |
| Migrations | Liquibase (`liquibase-core`) | managed by Boot 2.7.1 |
| Boilerplate | Lombok | managed by Boot 2.7.1 |
| Utilities | Apache Commons Collections4 | 4.4 |
| Utilities | ModelMapper | 3.1.0 (declared, not used in the code) |
| Build | Maven (wrapper included) | `mvnw` |
| CI | GitHub Actions, JDK 11 | `.github/workflows/main.yml` |

## Project structure

```
src/main/java/org/aibles/carservice
├── MainApplication.java
├── configuration/      ApplicationConfiguration (caching, JPA repos, service bean)
├── controller/         CarController
│   └── advice/         ExceptionControllerAdvice
├── service/            CarService (interface)
│   └── impl/           CarServiceImpl
├── repository/         CarRepository (JpaRepository + JpaSpecificationExecutor)
├── entity/             Car
├── dto/
│   ├── request/        CreateCarRequest, UpdateCarRequest
│   └── response/       CarResponseDTO
├── exceptions/         BaseException + Bad/NotFound/InternalServer, ExceptionResponse
├── validation/         ModelValidator<T>
└── utils/paging/       PagingReq, PagingRes
src/main/resources
├── application.properties
└── migration/          master-changelog.xml, changelog/create-order-table.xml
```

Layering: `Controller -> Service (interface + impl) -> Repository -> MySQL`. DTOs isolate the API contract from the JPA entity; mapping is done by hand in `toEntity()` / `toDTO()`. The service is registered as a bean in `ApplicationConfiguration` rather than with `@Service`.

## API reference

Base path: `/api/v1/cars`

| Method | Path | Params / body | Description |
|---|---|---|---|
| POST | `/api/v1/cars` | JSON body: `name`, `brand`, `engineType`, `color` (non-blank), `price`, `amount` | Create a car. Returns `201` and the created car. |
| GET | `/api/v1/cars/{id}` | path `id` | Get one car. `404` if not found. |
| GET | `/api/v1/cars` | query `pageNum` (default 1, min 1), `pageSize` (default 10, min 1) | Paginated list. Response: `pageData`, `pageNo`, `pageSize`, `total`. |
| PUT | `/api/v1/cars` | JSON body: same fields as create plus `id` | Update a car (id is in the body, not the path). `404` if not found. |
| DELETE | `/api/v1/cars/{id}` | path `id` | Delete one car. |
| DELETE | `/api/v1/cars` | none | Delete all cars. |

Validation failures return `400` with a field-to-message map. Domain errors return the `ExceptionResponse` body with the exception's status.

## Getting started

Prerequisites: JDK 11, MySQL 8 (or compatible) running locally. Maven is not required; use the wrapper.

1. Create the database used in the default config:
   ```sql
   CREATE DATABASE microservice;
   ```
2. Edit `src/main/resources/application.properties` and set your own datasource username and password. The defaults point to `jdbc:mysql://localhost:3306/microservice`.
3. Run:
   ```bash
   ./mvnw spring-boot:run
   ```
4. The service listens on port **8089**.

Try it:

```bash
curl -X POST localhost:8089/api/v1/cars \
  -H 'Content-Type: application/json' \
  -d '{"name":"Civic","brand":"Honda","engineType":"Petrol","color":"White","price":800000000,"amount":3}'

curl 'localhost:8089/api/v1/cars?pageNum=1&pageSize=5'
```

Build only: `./mvnw clean install`. There are no tests in the repository yet.

## Design decisions and what I learned

- **Interface plus implementation for the service** keeps the controller dependent on an abstraction, and the bean is wired explicitly in a `@Configuration` class so the wiring is visible in one place.
- **Validation at several boundaries.** Request DTOs use declarative constraints; `ModelValidator<T>` wraps a shared `javax.validation.Validator` so entities and responses can also be checked in the service and turned into a `BadRequestException` carrying a field-to-message map.
- **One error contract.** All domain exceptions extend `BaseException` (code, status, params), so a single `@ExceptionHandler` produces consistent responses.
- **Reusable paging utilities.** `PagingReq` converts 1-based client paging into a 0-based `PageRequest`, and `PagingRes` converts back, so the API stays friendly while Spring Data stays idiomatic.
- **Schema as code.** A Liquibase changelog defines the `car` table, and UUIDs are generated in a `@PrePersist` hook so ids are assigned before insert.
- **Caching annotations** were added to learn the Spring cache abstraction; see the notes below on what still needs fixing.

## Known issues and possible improvements

Reviewing the code honestly, these are real gaps I would fix next:

- **Delete logic is inverted.** `CarServiceImpl.delete` throws `NotFoundException` when the id *exists*; it should throw when it does not.
- **Cache annotations are misconfigured.** `update` uses `@CachePut(key = "#id")` but the parameter is named `updateCarRequest`, and `deleteAll` uses `@CacheEvict` with no cache name or `allEntries`. Both are likely to fail at runtime. The fix is `key = "#updateCarRequest.id"` (or the result id) and `@CacheEvict(value = "car", allEntries = true)`. The default in-memory cache is also per-instance; Redis or Caffeine would be the next step.
- **Liquibase and Hibernate conflict.** `spring.jpa.hibernate.ddl-auto=create` makes Hibernate manage the schema, which undermines the Liquibase changelog. It should be `validate` or `none`.
- **Zero price/amount is rejected** on both create and update by `validateDataTypePrimitive`; wrapper types with `@NotNull`/`@Positive` would express the rule more cleanly.
- **Update overwrites the whole entity** built from the request; `PUT /{id}` with the id in the path would be more RESTful.
- **Unused configuration and dependencies:** `eureka.client.*` is set but no Eureka client dependency exists, and ModelMapper is declared but unused. `ComponentScan` points to a misspelled package (`reporitory`).
- **Secrets in config.** Database credentials live in `application.properties`; they should come from environment variables or a secrets manager.
- **No tests.** Add unit tests for the service and `@WebMvcTest` / Testcontainers (MySQL) integration tests, then run them in CI.
- **API docs and ops:** add OpenAPI (springdoc), Actuator health checks, a Dockerfile and docker-compose with MySQL, and a catch-all exception handler.
