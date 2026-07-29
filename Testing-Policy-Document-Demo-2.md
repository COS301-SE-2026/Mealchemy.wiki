## Introduction

The Mealchemy testing policy defines the standards and procedures followed when testing the system throughout development. Its purpose is to ensure that new features are verified before they are merged, and that existing functionality is protected against regressions as the project grows.

Mealchemy consists of a Flutter frontend, a Spring Boot backend, a PostgreSQL database, and supporting services such as the recipe engine, which will be executed and implemented in the future. The system is split across multiple layers and testing is required at different levels. Unit tests are used to verify individual pieces of logic in isolation. Integration tests are used to confirm that controllers, services, repositories, the database, and API contracts work together correctly. Frontend tests are used to verify model mapping, repository behaviour, provider state management, and important UI interactions.

This policy also supports the team’s development workflow by defining when tests should be written, how they should be run, and what must pass before a feature is considered ready. Testing is treated as a shared responsibility: each user is expected to test the feature they are working on, keep test configuration local where needed, and ensure that automated checks pass before code is merged into the development branch.

The goal of this testing policy is not only to find defects, but also to improve confidence in the reliability, maintainability, and correctness of Mealchemy.

## Testing Objectives

The main objective of testing in Mealchemy is to verify that the system behaves correctly, remains reliable after changes, and meets the functional and non-functional requirements. Testing is used throughout development to identify defects early and reduce regressions before code is merged. 

The testing objects for Mealchemy are to:

* Verify that individual units of code, such as services, repositories, models, and providers, behave as expected.
* Confirm that frontend features correctly communicate with backend API endpoints.
* Ensure that backend controllers, services, repositories, database migrations, and security configuration work together correctly.
* Validate that user-facing workflows, such as authentication, pantry management, shopping lists, recipes, and vault features, function correctly.
* Check that changes do not break existing functionality through regression testing.
* Support maintainability by encouraging clear, testable code.
* Ensure that automated tests and CI checks provide consistent quality feedback before pull requests are merged.
* Identify important non-functional concerns, including performance, usability, security, and reliability, where they affect the quality of the application.

Testing in Mealchemy is not treated as a final step after development, but as part of the development process itself. Each feature should be tested at the appropriate level based on its risk, complexity, and impact on the rest of the system.

## Testing Scope

The testing policy applies to all parts of the Mealchemy system. This includes the Flutter frontend, Spring Boot backend, PostgreSQL database interactions, API integrations, and supporting services used during development. Testing is required for new features, bug fixes, integration work, and changes that may affect existing behaviour.

The scope of testing includes:

* Frontend models, repositories, providers, screens, and important user interactions.
* Backend controllers, services, repositories, DTOs, security behaviour, and error handling.
* API communication between the Flutter frontend and Spring Boot backend.
* Database-related behaviour, including repository queries and Flyway migrations.
* Authentication and protected routes where user-specific data is involved.
* Regression testing for features that may be affected by new changes.
* Non-functional concerns such as usability, security, performance, and maintainability where they are relevant to the feature being tested.

Testing does not require every feature to be tested in the same way. Smaller isolated changes may only need focused unit tests, while features that involve multiple layers, database access, authentication, or API integration require broader integration testing. This ensures that testing effort is proportional to the risk and complexity of the change.

## Testing Levels and Types

Mealchemy uses different levels of testing to verify the system from small isolated units through to larger integrated workflows. The type of testing used depends on the feature being developed, the risk of the change, and the number of system layers involved.

### Unit Testing

Unit testing verifies individual pieces of logic in isolation. These tests should be fast, focused, and independent of external systems such as the database, network, or Docker containers.

In the backend, unit tests are used to test service-layer business logic with mocked dependencies. These tests usually use JUnit 5 and Mockito. In the frontend, unit tests are used for models, repositories with mocked API responses, and Riverpod providers where state changes can be tested without running the full app.

### Integration Testing

Integration testing verifies that multiple parts of the system work together correctly. In Mealchemy, this includes backend tests that load the Spring context, apply database migrations, use the real PostgreSQL database, and test controller behaviour through MockMvc.

Integration testing is especially important for features that involve API endpoints, authentication, database queries, or multiple backend layers. These tests help confirm that the controller, service, repository, DTOs, database schema, and security configuration work together as expected.

### Frontend Widget and UI Testing

Frontend widget tests are used to verify that important screens and UI interactions behave correctly. These tests check that screens render expected content, validation messages appear when required, buttons trigger the correct actions, and provider state updates are reflected in the UI.

For Mealchemy, widget tests are particularly useful for screens such as pantry, vault, shopping lists, login, preferences, and recipe-related workflows.

### API Repository Testing

API repository tests verify that frontend repositories call the correct backend endpoints, send the correct request bodies, and correctly map backend JSON responses into frontend models. These tests are usually kept offline by using mocked Dio responses instead of calling the real backend.

This is important because many Mealchemy features depend on backend integration. Repository tests help catch mismatches between frontend expectations and backend API contracts.

### Regression Testing

Regression testing ensures that existing functionality still works after changes are made. Whenever a bug is fixed or a feature is changed, relevant existing tests should be rerun. Automated CI checks also support regression testing by running tests before code is merged.

### Non-Functional Testing

Non-functional testing focuses on qualities such as performance, usability, reliability, maintainability, portability, and security. These tests may not always be fully automated, but they should be considered when a feature affects user experience, system stability, authentication, protected data, or deployment behaviour.

In Mealchemy, non-functional testing includes checking that the app remains usable on supported screen sizes, API calls respond within acceptable time, protected endpoints require authentication, and the code remains maintainable through linting and review.

## Testing Tools and Technologies

Mealchemy uses a combination of testing tools to support frontend, backend, integration, and quality assurance activities. These tools help the team test features consistently across different parts of the system.

For the Flutter frontend, the main tools are:

* _flutter analyze_ for static analysis and linting.
* _flutter test_ for model, repository, provider, and widget tests.
* Dio interceptors or mocked responses for testing API repository behaviour without calling the real backend.
* Riverpod _ProviderContainer_ and provider overrides for testing state management in isolation.

For the Spring Boot backend, the main tools are:

* JUnit 5 for writing and running automated backend tests.
* Mockito for mocking dependencies in service unit tests.
* Spring Boot Test for full-context backend integration tests.
* MockMvc for testing controller routes and HTTP request/response behaviour.
* Spring Security Test for testing secured endpoints and authenticated controller behaviour.
* Maven commands such as _./mvnw test_, _./mvnw verify_, and _./mvnw checkstyle:check_.

For the local development and integration environment, the team uses:

* Docker Compose to run the backend, PostgreSQL database, and supporting services such as the engine.
* PostgreSQL for database-backed integration testing.
* Flyway migrations to keep the database schema consistent.
* Local environment files such as _.env_ and _application-test.properties_ for developer-specific configuration.

For continuous integration and code quality, the project uses:

* GitHub Actions to run automated checks on pull requests.
* Checkstyle for backend formatting and style rules.
* Test coverage tools, where applicable, to help identify untested areas.
* Security scanning tools such as Trivy where included in the CI pipeline.

These tools ensure that both local testing and pull request validation follow a consistent process across the team.

## Test Environment and Configuration

