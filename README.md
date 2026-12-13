# spring_practice

A Spring Boot study project organized under the `spring/` directory. The code models a small food and store domain and demonstrates REST controllers, request and response DTOs, JPA entities, validation, and a shared API response and exception-handling layer.

## Requirements and configuration

The Gradle build targets Java 11 and Spring Boot 2.7.17. The application uses MySQL, so configure a local MySQL datasource in `spring/src/main/resources/application.yml` before starting it. The checked-in configuration points to a database named `study` on localhost; provide local credentials and do not commit passwords.

## Run locally

From the repository root, use the wrapper in the project directory:

```bash
cd spring
./gradlew bootRun
```

On Windows, run `gradlew.bat bootRun` from `spring/`. The application entry point is `spring/src/main/java/umc/study/StudyApplication.java`.

Run the tests from `spring/` with:

```bash
./gradlew test
```

## Where to start

- `src/main/java/umc/study/web/controller/` contains REST controllers. For small request and response examples, start with `TempRestController` (`GET /temp/test` and `GET /temp/exception?flag=...`). `MemberRestController` and `StoreRestController` demonstrate validated JSON registration requests.
- `web/dto/` defines API request and response data. `converter/` maps between these DTOs and domain objects.
- `domain/` contains entities such as members, stores, reviews, missions, regions, and food categories. `domain/mapping/` holds relationship entities.
- `repository/` and `service/` separate persistence access from application operations.
- `apiPayload/` contains the shared response, status, and exception handling code. `validation/` contains custom validation annotations and validators.
- `config/SwaggerConfig.java` is the API documentation configuration example.

Follow a controller through its DTO, service, converter, and entity to see how a request moves through the application.
