---
name: arch-builder
description: Build a complete project from an arch.md architecture specification. Generates src/ with production-quality code and test/ with UT/DT/SDV test cases. Use this skill whenever a user has an arch.md file and wants to scaffold a project, generate code from architecture, implement modules from a design doc, or create test suites from specifications. Also triggers when the user mentions "generate code from arch", "build from architecture doc", "scaffold project from design", or "implement arch.md".
---

# Arch Builder

Generate a complete, production-quality project from an `arch.md` architecture specification file, following software engineering best practices (SOLID, clean architecture, extensibility, maintainability, testability).

## When invoked

Find and read `arch.md` — look for it:
1. In the current working directory
2. In the path the user mentions
3. If not found, ask the user where it is

If no `arch.md` exists yet, offer to help define one using the template in `references/arch-template.md`.

## Output structure

Generate adjacent to `arch.md`:
```
<project-root>/
├── arch.md
├── src/           ← main project code
└── test/
    ├── unit/      ← UT: unit tests
    ├── integration/ ← DT: design/integration tests
    └── sdv/       ← SDV: system design verification
```

---

## Step 1 — Parse arch.md

Read `arch.md` and extract:

| Field | Where to find it | Fallback |
|---|---|---|
| Project name | H1 heading | directory name |
| Language & framework | `## Tech Stack` section | infer from file extensions in project, or ask |
| Architecture style | `## Architecture` section | layered / clean arch if unspecified |
| Modules | `## Modules` section, each `###` = one module | treat whole project as one module |
| Data models | `## Data Models` section | infer from module interfaces |
| Non-functional requirements | `## Non-Functional Requirements` | apply sensible defaults |

If arch.md is ambiguous or missing key information, ask the user before generating — don't guess at critical design decisions.

---

## Step 2 — Design the source structure

Before writing any files, plan the full directory tree and share it with the user for confirmation. Think about:

- **Module → file mapping**: How many source files does each module need? (interface file, implementation, types/models, etc.)
- **Layering**: Does the architecture call for presentation / application / domain / infrastructure layers?
- **Shared code**: Extract common utilities, base classes, or error types into a `common/` or `shared/` sub-package.
- **Entry point**: Identify or generate the main executable/entry file.

Show the planned tree and briefly explain the reasoning. Proceed only after user confirmation (or immediately if the user has already approved a plan).

---

## Step 3 — Generate src/ code

Write code that embodies these principles. Don't just write code that works — write code that *scales*:

### Extensibility
- Define **interfaces/abstract classes** before implementations. A module's contract should be expressible without its implementation.
- Apply **Open/Closed Principle**: classes open for extension, closed for modification. Use strategy, factory, or observer patterns where natural.
- Keep **dependencies unidirectional** (outer layers depend on inner layers, never the reverse).

### Maintainability
- **Single Responsibility**: each class/function does one thing. If you can't name a function clearly without "and", split it.
- **Meaningful naming**: names should express intent, not mechanics. `UserRepository` > `UserDB`; `calculate_discount()` > `do_calc()`.
- **Small functions**: aim for <20 lines per function. Extract helpers freely.
- Write **docstrings/JSDoc/Doxygen** for every public interface, class, and non-obvious function.

### Testability
- Use **dependency injection** — pass dependencies in constructors or function arguments, not singletons or global state.
- Keep **side effects at the boundary** (I/O, DB, network only in infrastructure layer). Business logic must be pure and unit-testable.
- Avoid `new` inside business logic classes; use factory methods or DI containers.

### Language-specific conventions
Follow the idiomatic patterns of the detected language:
- **Python**: PEP 8, type hints, dataclasses/pydantic for models, `__init__.py` per package, `ABC` for abstract classes
- **TypeScript**: strict mode, explicit types, barrel exports (`index.ts`), `interface` for contracts
- **C++**: header/source split, RAII, smart pointers, namespaces matching directory structure, CMakeLists.txt
- **Java/Kotlin**: package per layer, annotations, dependency injection framework (Spring/Dagger)
- **Go**: interface-first design, error handling with `error` return, package naming conventions
- **Other languages**: apply equivalent idiomatic patterns

For detailed patterns and examples, see `references/code-standards.md`.

---

## Step 4 — Generate test/ code

Tests are first-class code. Write them with the same standards as production code.

### test/unit/ — Unit Tests (UT)

**Goal**: Verify every module in isolation.

Rules:
- One test file per source module (mirror the `src/` structure under `test/unit/`)
- Mock/stub all external dependencies (DB, network, other modules)
- Cover: happy path, edge cases, error/exception cases, boundary values
- Test naming: `test_<function>_<scenario>_<expected>` or equivalent language convention
- Aim for >80% line coverage of business logic

### test/integration/ — Design Tests (DT)

**Goal**: Verify that modules work together as designed, matching the architecture's intended contracts.

Rules:
- Test each interface boundary described in arch.md
- Use real implementations (not mocks) for the modules under test; mock only external I/O (DB, HTTP, filesystem)
- Scenarios should map directly to the module interactions in the architecture doc
- Each test should be traceable to a design decision in arch.md (add a comment: `# Tests: arch.md §ModuleName`)

### test/sdv/ — System Design Verification (SDV)

**Goal**: Verify the system meets its non-functional and architectural requirements end-to-end.

Rules:
- Use real implementations throughout (or lightweight in-memory replacements for expensive dependencies)
- Cover each non-functional requirement in arch.md (performance, scalability, error recovery, etc.)
- Include at least one end-to-end happy-path scenario that exercises the full system
- Include at least one failure/recovery scenario per major external dependency
- Document **what design requirement** each test verifies in a comment or test name

For framework-specific test patterns, see `references/test-patterns.md`.

---

## Step 5 — Project scaffolding files

In addition to `src/` and `test/`, generate the minimal project scaffolding:

| File | Purpose |
|---|---|
| `README.md` | Project overview, how to build and run, how to run tests |
| Language build file | `pyproject.toml` / `package.json` / `CMakeLists.txt` / `build.gradle` / `go.mod` |
| `.gitignore` | Appropriate for the language |
| `src/requirements.txt` or equivalent | Runtime dependencies |
| `test/requirements.txt` or equivalent | Test-only dependencies |

---

## Step 6 — Review and confirm

After generating all files:

1. Print a summary of what was created (file count by category: src, unit tests, integration tests, sdv tests)
2. Highlight any assumptions made where arch.md was ambiguous
3. Suggest next steps (e.g., "run `pytest test/unit/` to verify all unit tests pass")

If you discover a conflict or ambiguity in arch.md that could lead to bad code (e.g., circular dependencies, undefined data types), flag it before generating and ask the user how to resolve it.

---

## Reference files

- `references/arch-template.md` — Canonical arch.md template with all sections explained
- `references/code-standards.md` — Detailed patterns for each language (SOLID examples, design patterns)
- `references/test-patterns.md` — Framework-specific test setup and patterns for UT/DT/SDV
