## Architectural Patterns

Mealchemy follows a layered N-tier architecture with service-oriented components. The system is divided into layers responsible for presentation, business logic, data access, persistence, and external integrations. This supports separation of concerns, maintainability, scalability, and independent development across frontend, backend, database, and recommendation components.

### Client-Server Architecture

Mealchemy follows a client-server architecture. The mobile frontend acts as the client and is responsible for presenting the user interface and capturing user actions. The backend server is responsible for processing requests, enforcing business rules, managing authentication, accessing stored data, and coordinating services such as recipe management, pantry management, shopping lists, and recommendations.

This pattern is appropriate because the frontend should not access the database directly. All user actions are routed through the backend. This protects system data and ensures consistent validation and access control.

### Layered N-Tier Architecture

The backend follows a layered structure where each layer has a specific responsibility:

- **Controller Layer:** Receives requests from the frontend and returns responses.
- **Service Layer:** Contains business logic, validation, and ownership checks.
- **Repository Layer:** Handles data access.
- **Entity/Model Layer:** Represents persistent data structures.

This pattern is used to keep the system modular and maintainable. Controllers do not directly access the database, and repositories do not contain business logic. This matches the backend architecture described in the project documentation, where requests move through Controller, Service, Repository, and Entity/Model layers.

---

## Client-Server Architecture

Mealchemy follows a client-server architecture. The mobile application acts as the client, while the backend acts as the server responsible for authentication, business logic, recommendation coordination, and data access.

The frontend does not communicate directly with the database. All requests and data operations are routed through backend services to ensure security, validation, and consistent application behaviour.


