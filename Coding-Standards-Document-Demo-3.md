# Coding Standards Document

---


## Overview
This document defines the coding conventions, styles and repository structure for Mealchemy. Compliance with this document ensures uniformity, clarity, flexibility, reliability and efficiency in the codebase.

### Table of Content
 - [Core Engineering Principles](Core-Engineering-Principles)  
 - [Frontend (Flutter/Dart)](Frontend-(Flutter/Dart))  
 - [Backend (Spring Boot/Java)](Backend-(Spring-Boot/Java))
 - [Recommendation Engine (Python)](Recommendation-Engine-(Python))
 - [Best Practices & Guidelines](Best-Practices-&-Guidelines)
 - [Repository Structure](Repository-Structure)
 - [Maintenance](Maintenance)

## Core Engineering Principles
**DRY (Don't Repeat Yourself)**  
- Avoid duplication of logic by encouraging reusable components and code. This improves maintainability by ensuring changes are made in one place. DRY works well with modular design.

**KISS (Keep It Simple, Stupid)**  
 - Encourages simplicity in design and development. Simple solutions are easier to understand, implement, maintain and use.

## Frontend (Flutter/Dart)

### Naming Conventions

- **Variables and functions:** lowerCamelCase (e.g. `loadPantryItems()`)
- **Files:** lowercase_with_underscores (e.g. `guided_discovery_provider.dart`)
- **Feature folders:** lowercase_with_underscores (e.g. `shopping_lists`)
- **Subfolder structure per feature:** lowercase (e.g. `models/`, `providers/`, `repositories/`, `screens/`, `widgets/`)
- **Test files:** mirror source files followed by `_test.dart` (e.g. source - `recipe_provider.dart` corresponding test - `recipe_provider_test.dart`)
- Classes, enums, extensions, and typedefs use UpperCamelCase.
- Variables, parameters, methods, providers, and functions use lowerCamelCase.
- Files and directories use lowercase_with_underscores.
- Private Dart declarations begin with an underscore.
- Boolean names should describe a true condition, for example `isLoading`, `hasCachedData`, and `canDeleteShoppingList`.
- Acronyms follow normal Dart casing, for example `apiService`, `recipeId`, and `usdaSourceId`.
- Directory names are case-sensitive and must remain lowercase. Names such as `Molecules/` should be migrated to `molecules/` when safe to do so.

### Frontend Architecture

Flutter code follows a feature-first structure. Each feature may contain models, providers, repositories, screens, widgets, and feature-specific utilities.

Screens and widgets are responsible for presentation and user interaction. They must not construct HTTP requests, access databases, or contain duplicated business logic.

Repositories define data-access boundaries. API, mock, cached, and test implementations should conform to the same repository contract where practical.

Riverpod providers and notifiers coordinate repository calls and expose application state to the UI. Repository dependencies must be injectable or overridable so that tests can run without a live backend.

Models should be immutable where practical. Use constructors, final fields, and copyWith methods when state transitions require modified copies.

### UI implementation

- Reuse components, colours, typography, spacing, and controls from the existing design system.
- Avoid hard-coded colours and duplicate text styles where theme definitions exist.
- Screens must remain usable on supported mobile screen sizes without overflow.
- Scrollable content must remain reachable when fixed bottom controls are used.
- Interactive controls should provide meaningful labels, tooltips, or semantics where appropriate.
- Disabled controls must clearly communicate unavailable actions, particularly while offline.
- User-facing wording should remain consistent across screens, tests, Help content, and API feedback.

### Structure

- Feature-first, under `lib/features/<feature>/`, following MVVM (Model, View, ViewModel via Riverpod providers, Repository).  
- Shared code lives in `lib/core/`.  

```
frontend/lib/
├── core/
│   ├── connectivity/
│   ├── constants/
│   ├── providers/
│   ├── routes/
│   ├── services/
│   ├── shared_widgets/
│   ├── theme/
│   └── utils/
└── features/
    ├── auth/
    ├── dashboard/
    ├── discovery/
    ├── guided_discovery/
    ├── help/
    ├── ingredients/
    ├── offline/
    ├── pantry/
    ├── preference/
    ├── recipe/
    ├── shopping_lists/
    └── vault/
```

### Linting

- `flutter analyze` must pass with no warnings before commit. 
- Ruleset: default `flutter_lints` (`analysis_options.yaml`).

### Testing

- Use `flutter test` for automated tests.
- Use `flutter test --coverage` when generating LCOV coverage reports.

## Git and Pull Request Standards

- Branches use an agreed prefix such as `feature/`, `fix/`, `docs/`, `test/`, or `refactor/`.
- The team must use one consistent feature prefix; do not mix `feature/` and `features/`.
- Branch names should identify the work and owner where required by the team, for example `feature/NutritionApiIntegration/SofiaFinlayson`.
- Commits should describe one coherent change and use an imperative or agreed conventional format.
- Pull requests should describe what changed, tests performed, manual checks, API or database considerations, and known limitations.
- Feature branches should incorporate the latest `dev` before final review.
- Merge conflicts must preserve both the feature’s intended changes and valid changes already merged into `dev`.
- No unrelated formatting, generated-file, or dependency changes should be included in a pull request.

## API and Data Contracts

- Backend JSON fields use snake_case, for example `category_id`, `recipe_id`, `created_at`, and `include_available_pantry_items`.
- Java DTOs use lowerCamelCase component names internally and explicit `@JsonProperty` annotations where the JSON name differs.
- Dart models use lowerCamelCase internally and map snake_case fields explicitly in `fromJson` and request-body construction.
- Frontend code must not assume that JSON integers and decimal values always have the same runtime numeric type. Numeric parsing should safely accept compatible `num` values.
- Request and response DTOs are API contracts and must not expose persistence entities directly.
- Contract changes must update backend DTOs, frontend mapping, repository tests, and relevant documentation in the same feature or coordinated pull requests.
- Optional and nullable API fields must be represented honestly. Do not use non-null assertions unless the contract guarantees the value.

### Repository and provider conventions

- Define a repository interface when a feature supports API, mock, cached, or
  test implementations.
- API repositories are responsible for endpoint paths, request bodies, response
  validation, and JSON-to-model mapping.
- Providers are responsible for loading, mutation state, invalidation, refresh,
  and updating state after successful repository operations.
- Widgets must not instantiate production repositories directly.
- Tests must use provider overrides or injected repository implementations.
- Mock repositories must not silently replace API repositories in production
  configuration.
- Mutations should update or invalidate all affected state so that successful
  backend changes are visible without restarting the application.

### Asynchronous UI states

Every user-facing asynchronous feature must consider:

- loading state
- successful data state
- empty state
- validation failure
- API or repository error
- retry behaviour where appropriate
- offline or cached state where applicable.

Errors shown to users must be understandable and must not expose stack traces, raw exception messages, database details, or secrets.

---

## Backend (Spring Boot/Java)

### Naming Conventions
- **Variables and functions:** lowerCamelCase (e.g. `getPantryIngredientById()`)
- **Classes:** PascalCase (e.g. `PreferenceService`, `VaultService`)
- **Packages:** lowercase, no underscores (e.g. `shoppinglist`, `cuisinetype`)
- **DTO suffixes:**  for incoming requests, dto file ends in `Request.java` and for outgoing responses, dto files end in `Response.java`
- **Test files:** mirror source class name followed by `Test.java` (e.g. source - `PantryService.java` corresponding test - `PantryServiceTest.java`)
- **Integration test files:** mirror source controller name followed by `IntegrationTest.java` (e.g. source - `PantryController.java` corresponding test - `PantryControllerIntegrationTest.java`)

### Structure
- Feature-based packages under `com.mealchemy`, each following Controller → DTO → Model → Repository → Service .
- Non-feature specific shared code (e.g. enums and exception handling) live in `config/` and `shared/` instead of in a feature package.
- Database migrations live in a top level `database/` directory and have version numbers via Flyway (e.g. `V<number>__description.sql`).

```
├── backend/                            ← Backend logic
│   ├── src/main/java/com/mealchemy/
│   │   ├── shoppinglist/
│   │   │        ├── controller/
│   │   │        ├── dto/
│   │   │        ├── model/
│   │   │        ├── repository/
│   │   │        └── service/
|   └── src/test/                       ← Backend unit tests
├──database/                            ← Flyway migration files
```

### Backend implementation

- Controllers handle HTTP concerns, authentication principals, request validation, status codes, and delegation to services.
- Controllers must not contain persistence or business logic.
- Services contain business rules and transaction boundaries.
- Repositories contain database-access operations and queries.
- JPA entities represent persistence and must not be returned directly as public API responses.
- Request and response DTOs should use Java records where immutability and framework compatibility allow.
- Constructor injection is required; field injection should not be used.
- Validation failures and domain errors should be translated through the shared exception-handling mechanism.
- Transactions that modify an aggregate should either complete fully or roll back fully.

### Database migrations

- Flyway migration filenames use `V<number>__description.sql`.
- Existing migrations that have been applied to a shared environment must not be edited. Create a new migration for corrections.
- Migrations should be backward-aware and reviewed for potential data loss.
- Destructive migrations require explicit review and a documented recovery or backup plan.
- Database constraints, indexes, defaults, and nullability should match the assumptions made by the application models.
- Local database-volume deletion is a development reset procedure and must not be treated as a normal migration step.

### Style & Linting
- Google Java Style, enforced via the Maven Checkstyle plugin.  
- Build fails on any violation.


### Testing
- JUnit via Maven, JaCoCo, coverage enforced with JaCoCo rules:
  - 80% module wide minimum coverage across instruction, branch and method coverage.
  - Zero-coverage gate - every class that has not been excluded must have at least one covered line.  

---

## Recommendation Engine (Python)

- *Note: to be revised upon implementation*

### Naming Conventions
- snake_case for files/functions/variables, PascalCase for classes.

### Linting & Type Checking
- Ruff for linting/formatting, Mypy for static type checking.

### Testing
- pytest with pytest-cov, 80% line coverage enforced.


---

## Offline and Local Storage

- Offline data is read-only unless a feature explicitly implements a reviewed synchronization strategy.
- Mutation requests must be blocked centrally while offline, with matching disabled controls in the UI.
- Cached application data must be scoped by user identity.
- Signing in as a different user must switch cache namespaces and must never expose another user’s data.
- Same-user reauthentication may preserve that user’s valid cache.
- Partial or failed synchronization must not replace valid cached aggregates with incomplete data.
- Aggregate data, such as recipes and shopping lists with their child records, should be stored transactionally.
- Cache freshness must be tracked independently for each collection and scope.
- Database and image caches must use platform-appropriate cache storage and should be excluded from cloud backup where supported.
- Cached-data interfaces must clearly show offline status and freshness.
- SQLite schemas and generated database files must be updated through the project’s approved generation and migration process.

### Authentication and secure storage

- Authentication tokens must be stored only in the approved secure-storage implementation.
- Tokens, passwords, JWT secrets, database credentials, and external API keys must never be logged or committed.
- Persisted user identity and token validity must be treated as separate concerns so cached data can be handled safely after token expiry.
- Unreadable or invalid secure-storage values must be handled without crashing.
- Authentication interceptors must avoid infinite refresh or retry loops.
- A failed request must not clear user-scoped cached data unless the application has confirmed that a different user is signing in.

### External services

External services, including USDA, must be accessed through an adapter or provider abstraction rather than directly from controllers or UI code.

- External response models must be translated into internal Mealchemy models.
- Timeouts, missing values, invalid responses, and unavailable services must be handled explicitly.
- External API keys must be supplied through ignored environment files or CI secrets.
- Unit and widget tests must mock external services and must not consume live API quotas.
- External data provenance should be retained where required, for example `source_api` and `source_id`.
- User-facing nutritional information derived from external data must include the approved accuracy disclaimer.

---

## 5. Best Practices & Guidelines
- **Consistency:** follow all naming conventions, module layout and style across entire codebase
- **Code review and CI/CD:** no code merges without passing CI (lint + test + coverage) and peer review.
- **Security:** no secrets or credentials committed to source.
- **Error Handling:** provide user-friendly, descriptive error messages.
- **Dependency management:** 
  - Direct dependencies must be declared explicitly in the appropriate project configuration.
  - Reproducible resolved versions should be retained through approved lock files where the ecosystem supports them.
  - Dependency constraints and upgrades must be reviewed rather than changed incidentally.
  - Generated lockfiles must not be edited manually.
  - Unused dependencies should be removed.
  - Security-related dependency updates should be prioritised and tested.

### Nutrition and measurement data

- Canonical quantity normalization and unit conversion are backend responsibilities.
- Weight is stored canonically in grams and volume in millilitres where defined by the backend contract.
- The frontend displays values in the user’s preferred measurement system using the values returned by the API.
- The frontend must not duplicate backend nutritional scaling or unit-conversion logic.
- Nutritional calculator values may be displayed per recipe or per serving using the corresponding API response fields.
- Nutritional values should be formatted consistently without altering the underlying model values.
- Ingredient calorie percentages may be derived from the returned ingredient and recipe calorie totals, with zero-total handling to prevent division by zero.

---

## Repository Structure

The Mealchemy repository is a monorepo. Everything lives in one repository under the `cos301-se-2026` organisation. The top-level structure is:

```
Mealchemy/
├── .github/
│   ├── workflows/                      ← CI/CD pipeline and automation workflows
│   ├── codecov.yml                     ← Codecov coverage thresholds and flags
│   ├── labeler.yml                     ← PR auto-label rules
│   └── pull_request_template.md
├── .vscode/
│   └── settings.json
├── backend/                            ← Backend logic
│   ├── src/main/java/com/mealchemy/
│   │   ├── auth/
│   │   ├── category/
│   │   ├── config/
│   │   ├── cuisinetype/
│   │   ├── ingredient/
│   │   ├── pantry/
│   │   ├── preference/
│   │   ├── recipe/
│   │   ├── shared/
│   │   ├── shoppinglist/
│   │   ├── unit/
│   │   ├── vault/
│   │   └── MealchemyApplication.java
│   ├── src/main/resources/
│   ├── src/test/                       ← Backend unit tests
│   ├── pom.xml
│   └── mvnw / mvnw.cmd                 ← Maven Wrapper
├── engine/                             ← Python 3.12 recommendation engine
├── frontend/                           ← Flutter mobile app
│   ├── lib/core/                       ← constants, providers, routes, services, shared_widgets, theme, utils
│   ├── lib/features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── discovery/
│   │   ├── guided_discovery/
│   │   ├── ingredients/
│   │   ├── pantry/
│   │   ├── preference/
│   │   ├── recipe/
│   │   ├── shopping_lists/
│   │   ├── vault/
│   │   └── shared/
│   ├── lib/main.dart
│   ├── test/                           ← core, features, widget_test.dart
│   ├── android/, ios/, macos/          ← platform runner directories (auto-generated by Flutter)
│   └── pubspec.yaml
├── database/                           ← Flyway SQL migration files
├── design-spec/                        ← Brand guide and wireframes (deployed to GitHub Pages)
├── diagrams/
├── docs/
├── infrastructure/                     ← Dockerfiles and docker-compose.yml
├── landing-page/                       ← Static site (assets, scripts, styles, index.html)
├── wiki/                               ← Git submodule pointing at Mealchemy.wiki.git
├── .env.example                        ← Template for local Docker credentials
├── .secrets.example                    ← Template for local act CI secrets
├── .gitleaks.toml                      ← Gitleaks scan configuration
├── .gitmodules                         ← Registers the wiki submodule
├── firebase.json                       ← Firebase Hosting / App Distribution config
├── sonar-project.properties
└── README.md
```


## Maintenance
This is a living document - sections will be expanded on or updated as the codebase changes in future sprints.