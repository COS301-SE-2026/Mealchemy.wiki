## Introduction

The Mealchemy testing policy defines the standards and procedures followed when testing the system throughout development. Its purpose is to ensure that new features are verified before they are merged, and that existing functionality is protected against regressions as the project grows.

Mealchemy consists of a Flutter frontend, a Spring Boot backend, a PostgreSQL database, and supporting services such as the recipe engine, which will be executed and implemented in the future. The system is split across multiple layers and testing is required at different levels. Unit tests are used to verify individual pieces of logic in isolation. Integration tests are used to confirm that controllers, services, repositories, the database, and API contracts work together correctly. Frontend tests are used to verify model mapping, repository behaviour, provider state management, and important UI interactions.

This policy also supports the team’s development workflow by defining when tests should be written, how they should be run, and what must pass before a feature is considered ready. Testing is treated as a shared responsibility: each user is expected to test the feature they are working on, keep test configuration local where needed, and ensure that automated checks pass before code is merged into the development branch.

The goal of this testing policy is not only to find defects, but also to improve confidence in the reliability, maintainability, and correctness of Mealchemy.