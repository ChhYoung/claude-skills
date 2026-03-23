# Test Patterns Reference

Framework-specific patterns for UT / DT / SDV tests.

## Table of Contents
1. [Test Structure Principles](#test-structure-principles)
2. [Python (pytest)](#python-pytest)
3. [TypeScript (Jest/Vitest)](#typescript-jestvitest)
4. [C++ (GoogleTest)](#c-googletest)
5. [Go (testing + testify)](#go-testing--testify)

---

## Test Structure Principles

### UT — Unit Tests
- **Scope**: Single class or function
- **Isolation**: All external dependencies mocked
- **Speed**: < 1s per test
- **Location**: `test/unit/` mirroring `src/` structure
- **Rule**: If it touches a DB, file system, or network — it's not a unit test

### DT — Design/Integration Tests
- **Scope**: Multiple modules working together
- **Isolation**: Mock only external I/O (DB, HTTP); real business logic
- **Traceability**: Each test maps to an arch.md interface contract
- **Location**: `test/integration/`
- **Format**: `# Tests: arch.md §<ModuleName>` comment on each class/describe

### SDV — System Design Verification
- **Scope**: Full system end-to-end
- **Isolation**: Minimal mocking (in-memory DB or test containers acceptable)
- **Purpose**: Verifies non-functional requirements from arch.md
- **Location**: `test/sdv/`
- **Format**: Test names include the requirement being verified

---

## Python (pytest)

### UT example
```python
# test/unit/test_user_service.py
import pytest
from unittest.mock import MagicMock, create_autospec
from src.application.user_service import UserService
from src.domain.models import User
from src.domain.errors import DuplicateEmailError
from src.domain.repository import UserRepositoryProtocol

class TestUserService:
    """Unit tests for UserService — all dependencies mocked."""

    @pytest.fixture
    def mock_repo(self):
        return create_autospec(UserRepositoryProtocol)

    @pytest.fixture
    def mock_mailer(self):
        return MagicMock()

    @pytest.fixture
    def service(self, mock_repo, mock_mailer):
        return UserService(repo=mock_repo, mailer=mock_mailer)

    def test_register_new_user_succeeds(self, service, mock_repo, mock_mailer):
        # Arrange
        mock_repo.find_by_email.return_value = None
        mock_repo.save.side_effect = lambda u: u

        # Act
        user = service.register(email="alice@example.com", password="secret")

        # Assert
        assert user.email == "alice@example.com"
        mock_repo.save.assert_called_once()
        mock_mailer.send_welcome.assert_called_once_with(user)

    def test_register_duplicate_email_raises(self, service, mock_repo):
        # Arrange — email already exists
        mock_repo.find_by_email.return_value = User(email="alice@example.com", password_hash="x")

        # Act & Assert
        with pytest.raises(DuplicateEmailError):
            service.register(email="alice@example.com", password="secret")

    def test_register_empty_email_raises_value_error(self, service):
        with pytest.raises(ValueError, match="email"):
            service.register(email="", password="secret")
```

### DT example
```python
# test/integration/test_user_registration_flow.py
# Tests: arch.md §UserService + §UserRepository integration

import pytest
from src.application.user_service import UserService
from src.infrastructure.in_memory_user_repository import InMemoryUserRepository
from unittest.mock import MagicMock

class TestUserRegistrationFlow:
    """Integration tests: real UserService + real InMemoryUserRepository."""

    @pytest.fixture
    def service(self):
        repo = InMemoryUserRepository()
        mailer = MagicMock()
        return UserService(repo=repo, mailer=mailer), repo

    def test_registered_user_can_be_retrieved(self, service):
        svc, repo = service
        user = svc.register(email="bob@example.com", password="pass123")
        found = repo.find_by_email("bob@example.com")
        assert found is not None
        assert found.id == user.id

    def test_second_registration_with_same_email_fails(self, service):
        svc, _ = service
        svc.register(email="carol@example.com", password="pass1")
        from src.domain.errors import DuplicateEmailError
        with pytest.raises(DuplicateEmailError):
            svc.register(email="carol@example.com", password="pass2")
```

### SDV example
```python
# test/sdv/test_system_design_verification.py
# Verifies non-functional requirements from arch.md

import time
import pytest
from src.infrastructure.in_memory_user_repository import InMemoryUserRepository
from src.application.user_service import UserService
from unittest.mock import MagicMock

class TestSystemDesignVerification:
    """SDV: Verify system-level requirements from arch.md §Non-Functional Requirements."""

    @pytest.fixture
    def full_system(self):
        repo = InMemoryUserRepository()
        mailer = MagicMock()
        svc = UserService(repo=repo, mailer=mailer)
        return svc

    def test_registration_latency_under_50ms(self, full_system):
        """Requirement: Registration must complete in < 50ms (arch.md §Performance)."""
        start = time.perf_counter()
        full_system.register(email="perf@test.com", password="pass123")
        elapsed_ms = (time.perf_counter() - start) * 1000
        assert elapsed_ms < 50, f"Registration took {elapsed_ms:.1f}ms, limit is 50ms"

    def test_system_handles_concurrent_registrations(self, full_system):
        """Requirement: Stateless; concurrent requests must not corrupt state (arch.md §Scalability)."""
        import threading
        errors = []

        def register(n):
            try:
                full_system.register(email=f"user{n}@example.com", password="pass")
            except Exception as e:
                errors.append(e)

        threads = [threading.Thread(target=register, args=(i,)) for i in range(20)]
        for t in threads: t.start()
        for t in threads: t.join()
        assert not errors, f"Concurrent registrations raised errors: {errors}"

    def test_service_recovers_when_mailer_unavailable(self, full_system):
        """Requirement: Graceful degradation — mailer failure must not lose the user (arch.md §Reliability)."""
        full_system._mailer.send_welcome.side_effect = ConnectionError("SMTP down")
        # User should still be saved even if email fails
        # Adjust per actual error handling strategy in arch.md
        with pytest.raises(ConnectionError):
            full_system.register(email="robust@test.com", password="pass")
        # Verify user was saved before the mailer was called
        saved = full_system._repo.find_by_email("robust@test.com")
        assert saved is not None
```

---

## TypeScript (Jest/Vitest)

### UT example
```typescript
// test/unit/user-service.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from '../../src/application/user-service';
import { UserRepository } from '../../src/domain/repository';
import { DuplicateEmailError } from '../../src/domain/errors';

const mockRepo = (): UserRepository => ({
  findByEmail: vi.fn(),
  findById: vi.fn(),
  save: vi.fn(),
});

describe('UserService', () => {
  let service: UserService;
  let repo: ReturnType<typeof mockRepo>;

  beforeEach(() => {
    repo = mockRepo();
    service = new UserService(repo, { sendWelcome: vi.fn() });
  });

  it('registers a new user and returns it', async () => {
    vi.mocked(repo.findByEmail).mockResolvedValue(null);
    vi.mocked(repo.save).mockImplementation(async (u) => u);

    const user = await service.register('alice@example.com', 'secret');

    expect(user.email).toBe('alice@example.com');
    expect(repo.save).toHaveBeenCalledOnce();
  });

  it('throws DuplicateEmailError when email is taken', async () => {
    vi.mocked(repo.findByEmail).mockResolvedValue({ id: '1', email: 'alice@example.com' } as any);

    await expect(service.register('alice@example.com', 'pass')).rejects.toThrow(DuplicateEmailError);
  });
});
```

---

## C++ (GoogleTest)

### UT example
```cpp
// test/unit/test_user_service.cpp
#include <gtest/gtest.h>
#include <gmock/gmock.h>
#include "domain/UserService.h"
#include "domain/IUserRepository.h"

using ::testing::Return;
using ::testing::_;

class MockUserRepository : public IUserRepository {
public:
    MOCK_METHOD(std::optional<User>, findById, (const std::string&), (override));
    MOCK_METHOD(std::optional<User>, findByEmail, (const std::string&), (override));
    MOCK_METHOD(User, save, (const User&), (override));
};

class MockEmailService : public IEmailService {
public:
    MOCK_METHOD(void, sendWelcome, (const User&), (override));
};

class UserServiceTest : public ::testing::Test {
protected:
    std::shared_ptr<MockUserRepository> mockRepo = std::make_shared<MockUserRepository>();
    std::shared_ptr<MockEmailService> mockMailer = std::make_shared<MockEmailService>();
    UserService service{mockRepo, mockMailer};
};

TEST_F(UserServiceTest, RegisterNewUserSucceeds) {
    EXPECT_CALL(*mockRepo, findByEmail("alice@example.com"))
        .WillOnce(Return(std::nullopt));
    EXPECT_CALL(*mockRepo, save(_))
        .WillOnce([](const User& u) { return u; });
    EXPECT_CALL(*mockMailer, sendWelcome(_)).Times(1);

    auto user = service.registerUser("alice@example.com", "secret");
    EXPECT_EQ(user.email, "alice@example.com");
}

TEST_F(UserServiceTest, RegisterDuplicateEmailThrows) {
    User existing{"1", "alice@example.com", ""};
    EXPECT_CALL(*mockRepo, findByEmail("alice@example.com"))
        .WillOnce(Return(existing));

    EXPECT_THROW(service.registerUser("alice@example.com", "pass"), DuplicateEmailError);
}
```

---

## Go (testing + testify)

### UT example
```go
// test/unit/user_service_test.go
package unit_test

import (
    "context"
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "myproject/src/application"
    "myproject/src/domain"
)

type MockUserRepo struct{ mock.Mock }

func (m *MockUserRepo) FindByEmail(ctx context.Context, email string) (*domain.User, error) {
    args := m.Called(ctx, email)
    if args.Get(0) == nil { return nil, args.Error(1) }
    return args.Get(0).(*domain.User), args.Error(1)
}
func (m *MockUserRepo) Save(ctx context.Context, user *domain.User) (*domain.User, error) {
    args := m.Called(ctx, user)
    return args.Get(0).(*domain.User), args.Error(1)
}

func TestUserService_Register_Success(t *testing.T) {
    repo := new(MockUserRepo)
    repo.On("FindByEmail", mock.Anything, "alice@example.com").Return(nil, nil)
    repo.On("Save", mock.Anything, mock.AnythingOfType("*domain.User")).
        Return(&domain.User{Email: "alice@example.com"}, nil)

    svc := application.NewUserService(repo, nil)
    user, err := svc.Register(context.Background(), "alice@example.com", "secret")

    assert.NoError(t, err)
    assert.Equal(t, "alice@example.com", user.Email)
    repo.AssertExpectations(t)
}

func TestUserService_Register_DuplicateEmail(t *testing.T) {
    repo := new(MockUserRepo)
    existing := &domain.User{Email: "alice@example.com"}
    repo.On("FindByEmail", mock.Anything, "alice@example.com").Return(existing, nil)

    svc := application.NewUserService(repo, nil)
    _, err := svc.Register(context.Background(), "alice@example.com", "pass")

    assert.ErrorIs(t, err, domain.ErrDuplicateEmail)
}
```
