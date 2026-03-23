# arch.md Template & Specification

This file defines the canonical format for `arch.md` files that the `arch-builder` skill uses as input.

---

## Full Template

```markdown
# <Project Name>

## Overview
One paragraph describing what this project does and why it exists.

## Tech Stack
- **Language**: Python 3.11 / TypeScript 5 / C++17 / Go 1.21 / Java 21
- **Framework**: FastAPI / Express / Qt / Gin / Spring Boot  (omit if not applicable)
- **Database**: PostgreSQL / SQLite / Redis  (omit if not applicable)
- **Key Libraries**: pydantic, sqlalchemy, ...

## Architecture
Describe the high-level architectural style and rationale:
- Layered / Clean Architecture / Hexagonal / Microservices / Event-driven / etc.
- Key design decisions and their reasons

Optional: include a Mermaid diagram
```mermaid
graph TD
  A[API Layer] --> B[Service Layer]
  B --> C[Domain Layer]
  B --> D[Repository Layer]
  D --> E[Database]
```

## Modules

### <ModuleName>
- **Responsibility**: Single-sentence description of what this module owns.
- **Public Interface**:
  - `method_name(param: Type) -> ReturnType`: Brief description
  - `another_method(...)`: Brief description
- **Dependencies**: [OtherModule, AnotherModule] — list only direct dependencies
- **Notes**: Any implementation hints, constraints, or design decisions specific to this module

### <AnotherModule>
- **Responsibility**: ...
- **Public Interface**: ...
- **Dependencies**: []
- **Notes**: ...

## Data Models

### <ModelName>
| Field | Type | Required | Description |
|---|---|---|---|
| id | UUID / int | Yes | Primary key |
| name | string | Yes | Human-readable name |
| created_at | datetime | Yes | Creation timestamp |
| metadata | dict / JSON | No | Optional extra data |

## Non-Functional Requirements
- **Performance**: e.g., "API p95 latency < 100ms under 1000 req/s"
- **Scalability**: e.g., "Must support horizontal scaling; stateless services"
- **Reliability**: e.g., "99.9% uptime; graceful degradation on DB unavailability"
- **Security**: e.g., "Input validation on all endpoints; no secrets in code"
- **Maintainability**: e.g., "Test coverage > 80%; all public APIs documented"

## Error Handling Strategy
Describe how errors propagate through the system:
- Domain errors (business rule violations)
- Infrastructure errors (DB down, network timeout)
- Presentation errors (invalid input from user)

## Configuration
List environment variables or config keys the system needs:
- `DATABASE_URL`: Connection string for the database
- `LOG_LEVEL`: Logging verbosity (default: INFO)
```

---

## Minimal Valid arch.md

If you only have time for the essentials, this is enough for arch-builder to work:

```markdown
# MyProject

## Tech Stack
- Language: Python 3.11

## Modules

### UserService
- **Responsibility**: Manages user registration, login, and profile updates.
- **Public Interface**:
  - `register(email: str, password: str) -> User`
  - `login(email: str, password: str) -> AuthToken`
  - `get_profile(user_id: UUID) -> User`
- **Dependencies**: [UserRepository]

### UserRepository
- **Responsibility**: Persists and retrieves User data from the database.
- **Public Interface**:
  - `save(user: User) -> User`
  - `find_by_email(email: str) -> User | None`
  - `find_by_id(user_id: UUID) -> User | None`
- **Dependencies**: []
```

---

## Tips for Writing Good arch.md Files

1. **One responsibility per module** — if you can't summarize a module in one sentence, split it.
2. **Interfaces are contracts** — specify parameter names, types, and return types. This is what tests will be written against.
3. **List only direct dependencies** — don't list transitive ones.
4. **Non-functional requirements drive SDV tests** — the more specific you are, the better the SDV tests.
5. **Architecture section guides layering** — mention "Clean Architecture" and you'll get domain/application/infrastructure layers; mention "Microservices" and you'll get service boundaries.
