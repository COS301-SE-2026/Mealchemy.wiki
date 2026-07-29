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

