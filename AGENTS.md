# AGENTS.md — soap-api-core-base-image

## Project Overview

**soap-api-core-base-image** is a Java 21 / Spring Boot 4.1.x framework library that provides a SOAP-to-REST gateway
for converting SOAP endpoint requests to REST backend calls. It offers comprehensive audit logging, Keycloak-based
authentication, and header propagation for distributed tracing and source system identification.

This is a single-module JAR library (not multi-module). It is stateless with no database persistence. The library is
intended to be packaged as a JAR and used by generated SOAP API microservices that need to proxy requests to REST
backends with full audit and authentication support.

---

## Build Commands

```bash
# Compile and run unit tests (fast):
mvn clean install

# Build without any tests:
mvn clean install -DskipTests

# Run the application locally (if standalone jar):
mvn spring-boot:run

# Code quality: checkstyle
mvn checkstyle:check

# Code coverage report:
mvn clean test jacoco:report
# Report: target/site/jacoco/index.html
```

---

## Test Commands

### Unit Tests (`*Test.java` under `src/test/java`)

Processed by **maven-surefire-plugin**.

```bash
# Run all unit tests:
mvn test

# Run a single test class:
mvn test -Dtest=LivenessStateCheckAspectTest

# Run a single test method:
mvn test -Dtest="LivenessStateCheckAspectTest#shouldSetProbeAliveState"

# Run tests matching a pattern:
mvn test -Dtest="*Audit*"
```

### Integration Tests

No integration tests in this project. All tests are unit tests with mocked dependencies.

### Code Coverage

JaCoCo plugin configured with **80% minimum LINE coverage** requirement.

Coverage exclusions:
- `SoapApiApplication.java`
- Configuration classes (`Config`, `KeycloakConfig`, `FeignConfig`)
- Header constants (`Header.java`, `SoapHeaders.java`)
- DTOs and model classes

---

## Code Style Guidelines

### Language & Tooling

- **Java 21** — use modern features (records for value objects, sealed classes where appropriate,
  text blocks for multi-line strings).
- **Spring Boot 4.1.x** — prefer constructor injection with `@RequiredArgsConstructor` (if using
  Lombok) or explicit constructors.
- **Google Java Style** — enforced via `maven-checkstyle-plugin` (config: `google_checks.xml`).
- **Apache CXF** — SOAP/JAX-WS framework for SOAP endpoint handling.
- **OpenFeign** — Declarative HTTP client for REST backend calls.

### Naming Conventions

| Element | Style | Example |
|---|---|---|
| Classes/Interfaces | `PascalCase` | `SoapAuditFacade` |
| Methods/fields | `camelCase` | `retrieveToken` |
| Constants | `UPPER_SNAKE_CASE` | `DEFAULT_TIMEOUT` |
| Packages | `lowercase.dotted` | `com.epam.digital.data.platform.soapapi.core` |
| Unit test class | suffix `Test` | `HeadersProviderTest` |

### Package Structure

Base package: `com.epam.digital.data.platform.soapapi.core`

```
├── aspect/                          # AOP aspects
├── audit/                           # Audit components
│   ├── SoapAuditFacade.java
│   ├── EndpointRequestAuditAspect.java
│   ├── AuditFaultListener.java
│   ├── AuditSourceInfoProcessor.java
│   └── MdcAuditSourceInfoProcessor.java
├── config/                          # Spring configuration
│   ├── Config.java
│   ├── KeycloakConfig.java
│   ├── KeycloakProperties.java
│   ├── FeignConfig.java
│   └── JacksonFormattedQueryMapEncoder.java
├── converter/                       # Data conversion utilities
├── endpoint/
│   └── IEndpointHandler.java        # SOAP endpoint interface
├── exception/                       # Custom exceptions
│   └── TokenRetrievalException.java
├── service/                         # Business logic
│   ├── HeadersProvider.java
│   ├── TraceProvider.java
│   └── MdcTraceProvider.java
└── util/                            # Constants and utilities
    ├── Header.java
    ├── SoapHeaders.java
    └── LivenessStateCheckAspect.java
```

### Imports

1. Project-local classes (`com.epam.digital.*`)
2. External library classes (Spring, Apache CXF, Feign, etc.)
3. JDK classes (`java.*`, `jakarta.*`)
4. Static imports last (test files: `Assertions.*`, `Mockito.*`)

Avoid wildcard imports.

### Dependency Injection

Use **constructor injection** for all dependencies. Spring will auto-wire them.

```java
@Service
@RequiredArgsConstructor
public class IitKeyService {
  private final IitCryptoFacade iitCryptoFacade;
  private final DocumentStoragePort documentStoragePort;
}
```

Or use explicit constructor:

```java
@Service
public class IitKeyService {
  private final IitCryptoFacade iitCryptoFacade;
  
  public IitKeyService(IitCryptoFacade iitCryptoFacade) {
    this.iitCryptoFacade = iitCryptoFacade;
  }
}
```

Never use `@Autowired` field injection.

### Type Annotations & Generics

- Use standard JDK generics (`List<T>`, `Optional<T>`, `Map<K,V>`, `Set<T>`). No Guava collections.
- Java records can be used for immutable value objects.
- Prefer `var` for local variables when type is clear from context.

### Logging

Use SLF4J via Lombok's `@Slf4j`. Follow this level convention:

| Level | When |
|---|---|
| `log.info(...)` | Method entry/exit at business level |
| `log.debug(...)` | Internal execution steps, state changes |
| `log.warn(...)` | Non-fatal issues (e.g., document not found) |
| `log.error(...)` | Unexpected exceptions or failures |

Log entry/exit of public service methods at `info` level with relevant IDs (e.g., app ID, step ID).

### Error Handling

- Exceptions should be handled appropriately (TokenRetrievalException for auth failures).
- Return appropriate HTTP status codes: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404
  Not Found, 409 Conflict, 500 Internal Server Error.
- Use custom exceptions for library-specific errors.

### Model Classes

DTO models like `SoapHeaders` represent SOAP header information.
Model classes are excluded from code coverage requirements (see pom.xml `<sonar.coverage.exclusions>`).

### OpenAPI Annotations

Use SpringDoc OpenAPI annotations to generate API documentation:

```java
@PostMapping("/sign")
@Operation(summary = "Sign a document with a digital signature")
@ApiResponse(responseCode = "200", description = "Document signed successfully")
@ApiResponse(responseCode = "400", description = "Invalid request")
public SignatureResponse signDocument(@RequestBody SignatureRequest request) {
  // ...
}
```

Swagger UI auto-generated at `/swagger-ui.html`.

---

## Testing Conventions

### Unit Tests

Test service/business logic in isolation. Mock repositories and external dependencies.

```java
@ExtendWith(MockitoExtension.class)
class LivenessStateCheckAspectTest {
  @InjectMocks LivenessStateCheckAspect aspect;
  @Mock SomeService service;
  
  @Test
  void shouldSetProbeAliveState() {
    var result = aspect.someMethod();
    
    assertThat(result).isNotNull();
    verify(service).someCall();
  }
}
```

- Use `doReturn(…).when(mock).method(…)` or `when(…).thenReturn(…)` interchangeably.
- Use `doThrow(…).when(mock).method(…)` for exception scenarios.
- Assert with `assertThat(…)` (AssertJ).
- Use `ArgumentCaptor` to verify argument values passed to mocks.
- One behavior per test; descriptive test names (e.g., `shouldSetProbeAliveState()`).

---

## Configuration & Profiles

| Profile | Purpose | Config file |
|---|---|---|
| *(default)* | Production / k8s | `application.yaml` |

### Key Configuration Properties

```yaml
spring:
  application:
    name: soap-api-core
  
keycloak:
  server-url: ${KEYCLOAK_SERVER_URL}
  service-account:
    client-id: ${KEYCLOAK_CLIENT_ID}
    client-secret: ${KEYCLOAK_CLIENT_SECRET}
```

No local development database needed—this is a stateless gateway library.

## Local Development

### Prerequisites

- Java 21 JDK
- Maven 3.8+

### Running the Application

```bash
# Run the application locally:
mvn spring-boot:run

# Application starts on http://localhost:8080
# Swagger UI: http://localhost:8080/swagger-ui.html
# Health check: http://localhost:8080/actuator/health
```

### Gateway Flow

The SOAP-to-REST gateway:
- Accepts SOAP requests via Apache CXF endpoints
- Converts to REST calls via OpenFeign HTTP client
- Manages authentication via Keycloak service account
- Propagates audit context through HTTP headers
- Supports digital signatures and source system identification

---

## Troubleshooting

### Build Hangs on Checkstyle

- Run `mvn clean` to clear cache
- Run `mvn checkstyle:check` in isolation to see violations

### Test Failures

- Ensure all mocked dependencies are properly configured
- Run tests in isolation to identify flaky tests: `mvn test -Dtest=LivenessStateCheckAspectTest`
- Check test logs for framework initialization errors