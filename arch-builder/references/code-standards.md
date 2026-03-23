# Code Standards Reference

Detailed patterns for generating high-quality, maintainable code per language.

## Table of Contents
1. [Universal Principles](#universal-principles)
2. [Python](#python)
3. [TypeScript](#typescript)
4. [C++](#c)
5. [Go](#go)
6. [Java](#java)

---

## Universal Principles

### SOLID Applied

**Single Responsibility**
```
Bad:  class UserManager — handles auth, profile, email, and reporting
Good: class AuthService, UserProfileService, EmailNotifier, UserReportGenerator
```

**Open/Closed**
```
Bad:  if type == "A": ... elif type == "B": ...  # add elif for every new type
Good: Define an interface; each type implements it; new types = new class, no edits
```

**Liskov Substitution**
- Subclasses must be usable wherever the parent is used — no surprise overrides that change behavior.

**Interface Segregation**
- Prefer several small interfaces over one large one.
- A `ReadOnlyRepository` and `WriteRepository` are better than one `FullRepository` when callers only need reads.

**Dependency Inversion**
- High-level modules depend on abstractions, not concrete classes.
- Pass dependencies via constructor (constructor injection) — not `new Concrete()` inside a class.

### Design Patterns to Apply

| Scenario | Pattern |
|---|---|
| Need to swap implementations at runtime | Strategy |
| Object creation is complex or polymorphic | Factory / Abstract Factory |
| One-to-many event notification | Observer / Event Bus |
| Wrap external libraries | Adapter |
| Add behavior without subclassing | Decorator |
| Expensive object creation | Singleton (use sparingly, prefer DI) |
| Sequential steps, each optional | Chain of Responsibility |

---

## Python

### Project structure
```
src/
├── __init__.py
├── domain/              # Pure business logic, no framework imports
│   ├── __init__.py
│   ├── models.py        # dataclasses or pydantic models
│   └── <module>.py
├── application/         # Use cases / service layer
│   ├── __init__.py
│   └── <service>.py
├── infrastructure/      # DB, HTTP, file I/O
│   ├── __init__.py
│   └── <repo>.py
└── main.py              # Entry point / app factory
```

### Interface pattern
```python
from abc import ABC, abstractmethod
from typing import Protocol  # prefer Protocol for structural typing

# Option A: ABC (nominal typing — subclass must declare it)
class UserRepository(ABC):
    @abstractmethod
    def find_by_id(self, user_id: str) -> "User | None": ...

    @abstractmethod
    def save(self, user: "User") -> "User": ...

# Option B: Protocol (structural typing — duck typing with type safety)
class UserRepositoryProtocol(Protocol):
    def find_by_id(self, user_id: str) -> "User | None": ...
    def save(self, user: "User") -> "User": ...
```

### Dependency injection
```python
# Pass dependencies in __init__, never create them inside
class UserService:
    def __init__(self, repo: UserRepositoryProtocol, mailer: EmailServiceProtocol) -> None:
        self._repo = repo
        self._mailer = mailer

    def register(self, email: str, password: str) -> "User":
        existing = self._repo.find_by_email(email)
        if existing:
            raise DuplicateEmailError(email)
        user = User.create(email=email, password=hash_password(password))
        saved = self._repo.save(user)
        self._mailer.send_welcome(saved)
        return saved
```

### Error handling
```python
# Domain errors — always custom exceptions
class DomainError(Exception): pass
class DuplicateEmailError(DomainError):
    def __init__(self, email: str) -> None:
        super().__init__(f"Email already registered: {email}")

# Don't let infrastructure exceptions leak into domain
class SqlUserRepository(UserRepositoryProtocol):
    def find_by_id(self, user_id: str) -> "User | None":
        try:
            return self._session.get(UserRow, user_id)
        except SQLAlchemyError as e:
            raise RepositoryError("Failed to fetch user") from e
```

### Models
```python
from dataclasses import dataclass, field
from uuid import UUID, uuid4
from datetime import datetime

@dataclass
class User:
    email: str
    password_hash: str
    id: UUID = field(default_factory=uuid4)
    created_at: datetime = field(default_factory=datetime.utcnow)

    @classmethod
    def create(cls, email: str, password: str) -> "User":
        return cls(email=email, password_hash=hash_password(password))
```

### pyproject.toml template
```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = []

[project.optional-dependencies]
test = ["pytest>=7", "pytest-cov", "pytest-mock"]

[tool.pytest.ini_options]
testpaths = ["test"]
addopts = "--cov=src --cov-report=term-missing"
```

---

## TypeScript

### Project structure
```
src/
├── index.ts             # barrel export / entry
├── domain/
│   ├── models.ts        # interfaces and value objects
│   └── <module>.ts
├── application/
│   └── <service>.ts
├── infrastructure/
│   └── <repo>.ts
└── config.ts
```

### Interface pattern
```typescript
// Always define interfaces in domain/ — implementations in infrastructure/
export interface UserRepository {
  findById(userId: string): Promise<User | null>;
  save(user: User): Promise<User>;
}

export interface EmailService {
  sendWelcome(user: User): Promise<void>;
}
```

### Dependency injection
```typescript
export class UserService {
  constructor(
    private readonly repo: UserRepository,
    private readonly mailer: EmailService,
  ) {}

  async register(email: string, password: string): Promise<User> {
    const existing = await this.repo.findByEmail(email);
    if (existing) throw new DuplicateEmailError(email);
    const user = User.create({ email, passwordHash: hashPassword(password) });
    const saved = await this.repo.save(user);
    await this.mailer.sendWelcome(saved);
    return saved;
  }
}
```

### Error hierarchy
```typescript
export class DomainError extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}
export class DuplicateEmailError extends DomainError {}
export class NotFoundError extends DomainError {}
```

---

## C++

### Project structure
```
src/
├── CMakeLists.txt
├── domain/
│   ├── IUserRepository.h   # pure virtual interface
│   ├── User.h / User.cpp
│   └── UserService.h / UserService.cpp
├── infrastructure/
│   ├── SqlUserRepository.h / .cpp
│   └── SmtpEmailService.h / .cpp
└── main.cpp
```

### Interface pattern
```cpp
// IUserRepository.h
#pragma once
#include <optional>
#include <memory>
#include "User.h"

class IUserRepository {
public:
    virtual ~IUserRepository() = default;
    virtual std::optional<User> findById(const std::string& userId) = 0;
    virtual User save(const User& user) = 0;
};
```

### Dependency injection via constructor
```cpp
class UserService {
public:
    UserService(std::shared_ptr<IUserRepository> repo,
                std::shared_ptr<IEmailService> mailer)
        : repo_(std::move(repo)), mailer_(std::move(mailer)) {}

    User registerUser(const std::string& email, const std::string& password);

private:
    std::shared_ptr<IUserRepository> repo_;
    std::shared_ptr<IEmailService> mailer_;
};
```

---

## Go

### Project structure
```
src/
├── go.mod
├── main.go
├── domain/
│   ├── user.go          # types and domain logic
│   └── repository.go    # interface definitions
├── application/
│   └── user_service.go
└── infrastructure/
    └── postgres_user_repo.go
```

### Interface-first design
```go
// domain/repository.go
package domain

type UserRepository interface {
    FindByID(ctx context.Context, id string) (*User, error)
    Save(ctx context.Context, user *User) (*User, error)
}
```

### Error handling
```go
// domain/errors.go
var (
    ErrUserNotFound    = errors.New("user not found")
    ErrDuplicateEmail  = errors.New("email already registered")
)

// Wrap infrastructure errors
func (r *PostgresUserRepo) FindByID(ctx context.Context, id string) (*User, error) {
    row := r.db.QueryRowContext(ctx, "SELECT ... WHERE id = $1", id)
    if errors.Is(err, sql.ErrNoRows) {
        return nil, domain.ErrUserNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("FindByID: %w", err)
    }
    ...
}
```

---

## Java

### Project structure
```
src/main/java/com/example/
├── domain/
│   ├── model/User.java
│   ├── repository/UserRepository.java  (interface)
│   └── service/UserService.java
├── application/
│   └── usecase/RegisterUserUseCase.java
├── infrastructure/
│   └── persistence/JpaUserRepository.java
└── Application.java
```

### Interface + DI
```java
// domain/repository/UserRepository.java
public interface UserRepository {
    Optional<User> findById(UUID id);
    User save(User user);
}

// application/usecase/RegisterUserUseCase.java
@Service
public class RegisterUserUseCase {
    private final UserRepository userRepository;
    private final EmailService emailService;

    // Constructor injection (preferred over @Autowired on field)
    public RegisterUserUseCase(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
}
```
