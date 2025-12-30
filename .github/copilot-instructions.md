# AI Copilot Instructions for miniature-barnacle

## Project Overview

Spring Boot 3.2 application using Maven 3.8+ with Java 17. Configured with best practices for REST APIs and microservices.

## Quick Start for AI Agents

**Build**: `mvn clean package`  
**Run**: `mvn spring-boot:run`  
**Test**: `mvn test`  
**Package**: `mvn clean install`

See [README.md](../../README.md) for detailed setup instructions.

## Project Structure

```
src/main/java/com/example/miniaturebarnacle/   → Application source code
src/main/resources/                             → Configuration files
  ├── application.yml                           → Spring Boot main config
  └── application-{profile}.yml                 → Profile-specific configs
src/test/java/com/example/miniaturebarnacle/   → Unit and integration tests
pom.xml                                         → Maven dependencies and build config
```

## Code Conventions

### Package Organization
- **Controllers**: REST endpoints (use `@RestController`, `@RequestMapping`)
- **Services**: Business logic (use `@Service`, dependency injection via constructor)
- **Repositories**: Data access (extend `JpaRepository` for database ops)
- **Models/DTOs**: Data transfer objects in `models/` or `dto/` packages
- **Config**: Spring configuration classes in `config/` package

### Naming & Style
- Classes: PascalCase (`UserController`, `UserService`)
- Methods: camelCase with action verbs (`getUserById`, `createUser`)
- Constants: UPPER_SNAKE_CASE
- Use Lombok `@Data`, `@Getter`, `@Setter` to reduce boilerplate on entity classes

### Exception Handling
- Create custom exceptions extending `RuntimeException` in `exception/` package
- Use `@ControllerAdvice` with `@ExceptionHandler` for global error handling
- Return appropriate HTTP status codes (400, 404, 500, etc.)

## Development Workflow

### Adding New Features
1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement in appropriate package structure
3. Write tests in `src/test/` mirroring main structure
4. Run `mvn clean verify` before commit
5. Create pull request

### Testing
- Unit tests in `src/test/` with same package structure as main code
- Use JUnit 5 (via `spring-boot-starter-test`)
- Test naming: `{ClassUnderTest}Tests` or `{ClassUnderTest}Test`
- Mock external dependencies with Mockito

### Debugging
- Modify `application.yml` logging level: `logging.level.com.example: DEBUG`
- Spring Boot DevTools included for hot reload
- IDE debugger works with `mvn spring-boot:run`

## Integration Points

### Dependencies
- **Spring Web**: REST controller support, error handling
- **Spring Validation**: Bean validation annotations (`@NotNull`, `@Email`)
- **Lombok**: Reduce boilerplate (getters, setters, constructors, logging)
- See `pom.xml` for full dependency list

### Configuration
- Use `application.yml` (YAML preferred over properties)
- Environment-specific configs: `application-{profile}.yml` (dev, test, prod)
- Externalize configuration via `@ConfigurationProperties`

## When to Update This File

Update when:
- New architectural layers or patterns are introduced
- Build/test workflows change
- New naming conventions or code organization patterns are established
- New external integrations are added

---

*Last updated: 2025-12-31*
