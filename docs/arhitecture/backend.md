# Backend Architecture

Rules for building the API (`api/`). The business rules themselves live in [../domain.md](../domain.md): this document describes **how** that domain is turned into code.

Rules are numbered (e.g. `DOM-3`) so code reviews and tests can refer to them. A rule here is a requirement, not a suggestion: if a rule gets in the way, change this document first, then the code.

---

## 1. Tech stack

| Concern | Choice |
|---|---|
| Language | TypeScript (strict mode), Node.js 24 |
| Framework | NestJS |
| CQRS / mediator | `@nestjs/cqrs` (commands, queries, events; equivalent of MediatR) |
| Database | MongoDB, run as a single-node **replica set** (required for transactions) |
| ODM | Mongoose (`@nestjs/mongoose`), **only** in the infrastructure layer |
| Request validation | `class-validator` + `class-transformer` |
| API docs | Swagger / OpenAPI (`@nestjs/swagger`) |
| Authentication | JWT access token + refresh token in an httpOnly cookie |
| Time zones | Luxon |
| Background jobs | `@nestjs/schedule` |
| Email | `EmailSender` port; Mailpit in development (real provider decided later) |
| Tests | Jest (unit, integration, architecture) |
| Lint / format | ESLint (shared config with `web`) + Prettier |
| Package manager | npm workspaces |

---

## 2. Architecture overview

Each bounded context is a NestJS module with four layers. Dependencies point **inward only**:

```
   Interface (HTTP)  ─┐
                      ├──▶  Application  ──▶  Domain
   Infrastructure  ───┘
```

- **Domain**: business rules. Depends on nothing (except the shared kernel).
- **Application**: use cases. Depends on Domain.
- **Infrastructure**: database, email, hashing, jobs. Implements interfaces from Domain and Application.
- **Interface**: HTTP controllers. Sends commands and queries to Application.

Bounded contexts (from domain.md):

| Context | Module | Aggregates |
|---|---|---|
| Identity & Access | `identity` | `User` |
| Task Management | `tasks` | `Task`, `RecurringTask` |

---

## 3. Folder structure

```
ToDoList/
├── api/
│   ├── src/
│   │   ├── modules/
│   │   │   ├── tasks/
│   │   │   │   ├── domain/
│   │   │   │   │   ├── task.ts                       # Aggregate root
│   │   │   │   │   ├── recurring-task.ts             # Aggregate root
│   │   │   │   │   ├── value-objects/
│   │   │   │   │   │   ├── task-id.ts
│   │   │   │   │   │   ├── task-title.ts
│   │   │   │   │   │   ├── task-schedule.ts          # Daily | Range
│   │   │   │   │   │   └── task-status.ts
│   │   │   │   │   ├── events/
│   │   │   │   │   │   └── task-completed.event.ts
│   │   │   │   │   ├── errors/
│   │   │   │   │   │   └── task-not-editable.error.ts
│   │   │   │   │   ├── task.repository.ts            # Interface only
│   │   │   │   │   └── tasks.constants.ts            # Business values (e.g. occurrence horizon)
│   │   │   │   │
│   │   │   │   ├── application/
│   │   │   │   │   ├── commands/
│   │   │   │   │   │   ├── create-task/
│   │   │   │   │   │   │   ├── create-task.command.ts
│   │   │   │   │   │   │   └── create-task.handler.ts
│   │   │   │   │   │   └── complete-task/...
│   │   │   │   │   ├── queries/
│   │   │   │   │   │   └── get-tasks-for-day/
│   │   │   │   │   │       ├── get-tasks-for-day.query.ts
│   │   │   │   │   │       └── get-tasks-for-day.handler.ts
│   │   │   │   │   ├── event-handlers/
│   │   │   │   │   │   └── user-deleted.handler.ts   # Reacts to identity events
│   │   │   │   │   └── ports/
│   │   │   │   │       └── user-time-zone.provider.ts
│   │   │   │   │
│   │   │   │   ├── infrastructure/
│   │   │   │   │   ├── persistence/
│   │   │   │   │   │   ├── task.schema.ts            # Mongo document shape
│   │   │   │   │   │   ├── task.mapper.ts            # Document <-> Domain
│   │   │   │   │   │   └── mongo-task.repository.ts
│   │   │   │   │   └── jobs/
│   │   │   │   │       └── sync-task-statuses.job.ts
│   │   │   │   │
│   │   │   │   ├── interface/
│   │   │   │   │   └── http/
│   │   │   │   │       ├── tasks.controller.ts
│   │   │   │   │       └── dto/
│   │   │   │   │           └── create-task.request.ts
│   │   │   │   │
│   │   │   │   ├── tasks.public-api.ts               # What other contexts may use
│   │   │   │   └── tasks.module.ts                   # NestJS wiring (DI)
│   │   │   │
│   │   │   └── identity/                             # Same 4 layers
│   │   │
│   │   ├── shared/                                   # Shared kernel
│   │   │   ├── domain/
│   │   │   │   ├── aggregate-root.ts
│   │   │   │   ├── entity.ts
│   │   │   │   ├── value-object.ts
│   │   │   │   ├── domain-event.ts
│   │   │   │   └── domain-error.ts
│   │   │   ├── application/
│   │   │   │   └── ports/
│   │   │   │       └── clock.ts
│   │   │   ├── infrastructure/                       # Mongo connection, system clock, ...
│   │   │   └── interface/                            # Exception filter, auth guard, ...
│   │   │
│   │   ├── app.module.ts
│   │   └── main.ts
│   │
│   └── test/
│       ├── unit/                                     # Mirrors src/ (domain + application)
│       │   └── modules/tasks/domain/task.spec.ts
│       ├── integration/                              # Real MongoDB
│       │   └── modules/tasks/mongo-task.repository.int-spec.ts
│       └── architecture/                             # Structural rules (BTS-3)
│           └── layers.arch-spec.ts
│
├── packages/
│   ├── contracts/                                    # Request/response types shared with web
│   └── eslint-config/                                # Shared lint rules for api + web
│
└── web/
```

---

## 4. Shared kernel (`src/shared/`)

- **SHR-1.** `shared/domain/` contains only **generic DDD building blocks**: `AggregateRoot`, `Entity`, `ValueObject`, `DomainEvent`, `DomainError`. It never contains business concepts (no `User`, `Task`, `Email`).
- **SHR-2.** `shared/` never imports from `modules/`.
- **SHR-3.** Each shared sub-folder follows the same layer rules as a module (`shared/domain` has no framework imports, etc.).
- **SHR-4.** Something is moved into `shared/` only when at least two contexts need it **and** it means the same thing in both.

---

## 5. Domain layer rules

- **DOM-1.** Pure TypeScript. No imports from NestJS, Mongoose, `class-validator`, `@nestjs/swagger`, or any other framework. The only allowed external library is **Luxon** (time-zone calculations are domain logic).
- **DOM-2.** May import only: its own context's `domain/`, and `shared/domain/`.
- **DOM-3.** **Aggregates protect their own rules.** State changes only through methods named in the ubiquitous language (`task.complete(now)`, `user.verifyEmail(code, now)`). No public setters, no public mutable fields.
- **DOM-4.** Aggregates are created through static factory methods (`Task.createDaily(...)`) that enforce all creation rules, and restored from the database through a separate method (`Task.restore(...)`) that does **not** re-run creation rules or raise events.
- **DOM-5.** **No anemic models.** If a rule from domain.md is about an aggregate, the code for it lives in that aggregate or its value objects, not in a handler or service.
- **DOM-6.** **Value objects** are immutable, validate themselves on creation, and are compared by value. A value object that exists is always valid (an invalid `Email` cannot be constructed).
- **DOM-7.** Primitive values with rules or meaning get a value object: ids, `Email`, `Password`, `PersonName`, `TimeZone`, `TaskTitle`, `TaskSchedule`, `TaskStatus`, `RepeatRule`, `VerificationCode`, etc.
- **DOM-8.** The domain **never reads the clock**. Methods that depend on time take `now: Date` as a parameter.
- **DOM-9.** Aggregates create their own ids (UUID, `crypto.randomUUID()`). Mongo `ObjectId` is never used as a domain id.
- **DOM-10.** Aggregates record **domain events** (`TaskCompleted`, `UserRegistered`), in past tense. The application layer publishes them after saving.
- **DOM-11.** Rule violations throw a specific error extending `DomainError`, each with a unique `code` (e.g. `TASK_NOT_EDITABLE`). Never throw plain `Error` for business rules.
- **DOM-12.** **Repository interfaces** are defined in the domain, one per aggregate, working with whole aggregates only (`findById`, `save`, `delete`), never with partial documents.
- **DOM-13.** One aggregate never holds a reference to another aggregate object, only its id (`Task.recurringTaskId`, not `Task.recurringTask`).
- **DOM-14.** Names come from the ubiquitous language in domain.md. A new business term is added to domain.md before it appears in code.

---

## 6. Application layer rules

- **APP-1.** One use case = one command or query + one handler (`create-task.command.ts` + `create-task.handler.ts`), matching the use-case list in domain.md.
- **APP-2.** May import only: its own context's `domain/` and `application/`, `shared/domain/`, `shared/application/`, and `@nestjs/cqrs` / `@nestjs/common` (for handler decorators and dependency injection only).
- **APP-3.** **Command handlers orchestrate, they don't decide:** load aggregate(s) → call domain method(s) → save → publish events. Business conditions (`if (task.status === ...)`) in a handler are a violation of DOM-5.
- **APP-4.** A command changes **one aggregate**. The exception is deleting several selected tasks, which runs in one transaction (all-or-nothing, domain.md T13a).
- **APP-5.** **Query handlers** do not load aggregates and do not change state. They read through a read-only query interface (implemented in infrastructure) and return plain read models.
- **APP-6.** External services are used through **ports** (interfaces) defined in the application layer: `Clock`, `EmailSender`, `PasswordHasher`, `TokenService`, `UserTimeZoneProvider`. Handlers depend on the interface, never on the implementation.
- **APP-7.** Handlers get the current time from the `Clock` port and pass it into domain methods (DOM-8).
- **APP-8.** Side effects that follow from an event (send the verification email after `UserRegistered`) are done in **event handlers**, not inside the command handler.
- **APP-9.** Every command and query carries the id of the user performing it. Handlers ensure users only touch their own data, by loading through repository methods that filter by owner.

---

## 7. Infrastructure layer rules

- **INF-1.** Implements ports and repository interfaces from the domain and application layers. Nothing else in the app knows these implementations exist (they are bound to the interfaces in `*.module.ts`).
- **INF-2.** Mongoose schemas are **not** domain entities. Every repository uses a **mapper** to convert document → aggregate (`Aggregate.restore`) and aggregate → document.
- **INF-3.** **One aggregate = one document = one collection** (`users`, `tasks`, `recurring_tasks`). Value objects are stored inside their aggregate's document.
- **INF-4.** Every aggregate document has a `version` field. `save` fails with a concurrency error if the stored version differs from the one loaded (optimistic concurrency).
- **INF-5.** All dates are stored in **UTC**.
- **INF-6.** Indexes are defined next to their schema, and every query used by a repository or query handler must be backed by an index.
- **INF-7.** **Jobs** (`@nestjs/schedule`) contain no logic: they only send commands. Jobs:

  | Job | Interval | Command |
  |---|---|---|
  | Sync task statuses | every minute | Planned → In progress, In progress → Failed (calls `task.syncStatus(now)`) |
  | Generate occurrences | daily | Create occurrences up to 1 month ahead |
  | Delete unverified users | every minute | Delete users unverified 30 min after registration |
  | Delete deactivated users | hourly | Delete users deactivated more than 30 days ago |

- **INF-8.** Configuration (connection strings, secrets, token lifetimes) is read from environment variables through `@nestjs/config` and validated at startup. Secrets are never committed.

---

## 8. Interface layer rules

- **ITF-1.** **Controllers are thin:** validate the request DTO → send a command/query → map the result to a response. No business logic and no repository access.
- **ITF-2.** Request DTO classes use `class-validator` for **shape** (required, type, length limits). **Business** validation (password policy, email format meaning, schedule rules) happens in value objects (DOM-6). The two are not duplicated.
- **ITF-3.** Request and response DTO classes `implement` the matching types from `packages/contracts`, so the API and `web` cannot drift apart.
- **ITF-4.** Domain objects are never returned from a controller. Responses are mapped to response DTOs.
- **ITF-5.** Every endpoint and DTO is documented with `@nestjs/swagger` decorators. Swagger UI is served at `/api/docs` outside production.
- **ITF-6.** Authentication is done by a global guard: every endpoint requires a valid access token unless explicitly marked public (register, verify, login, refresh, password reset).

---

## 9. Communication between bounded contexts

- **CTX-1.** A context **never imports another context's** `domain/`, `application/`, `infrastructure/` or `interface/`.
- **CTX-2.** Contexts communicate only through:
  1. **Integration events** published on the event bus (e.g. `identity` publishes `UserDeleted`; `tasks` handles it by deleting that user's tasks and recurring tasks).
  2. The other context's **public API** file (`identity.public-api.ts`), which exposes a small set of functions/types (e.g. `getUserTimeZone(userId)`). `tasks` uses it through its own port (`UserTimeZoneProvider`), implemented in `tasks/infrastructure`.
- **CTX-3.** Events and public API types contain only primitive data (ids, strings, dates), never domain objects.
- **CTX-4.** Events are in-process for now (`@nestjs/cqrs` EventBus), published after the database write succeeds.

---

## 10. Key design decisions

- **DEC-1. Task status is stored**, not calculated on read, so tasks can be filtered by status in MongoDB. Time-driven changes (domain.md T8) are applied by the *sync task statuses* job, which calls `task.syncStatus(now)`; the rule itself lives in the domain.
- **DEC-2. A task's active period is stored in UTC.** When a task is created, its schedule is converted to a UTC start/end using the owner's time zone at that moment. Status sync then needs no time-zone lookups.
- **DEC-3. Errors are exceptions**, not `Result` objects: the domain throws `DomainError` subclasses (DOM-11), and one global exception filter maps them to HTTP responses (section 11).
- **DEC-4. Ids are UUIDs generated by the domain** (DOM-9).
- **DEC-5. Authentication:**
  - Access token: JWT, 15 minutes, sent in the `Authorization: Bearer` header.
  - Refresh token: long-lived, random, stored **hashed** in the database, sent as an httpOnly, Secure, SameSite cookie. Rotated on every refresh.
  - Logout and account deactivation revoke the user's refresh tokens.
  - Passwords are hashed with a slow algorithm (argon2 or bcrypt) behind the `PasswordHasher` port.
- **DEC-6. Email** goes through the `EmailSender` port. Development uses Mailpit; the production provider will be decided later and only needs a new adapter.

---

## 11. API conventions

- **API-1.** REST, JSON, all routes under `/api/v1`.
- **API-2.** Resource names are plural nouns (`/tasks`, `/recurring-tasks`, `/users/me`). Actions that are not plain CRUD use a sub-resource verb: `POST /tasks/{id}/complete`, `POST /tasks/{id}/retry`, `POST /tasks/bulk-delete`.
- **API-3.** Every error uses the same body:
  ```json
  { "code": "TASK_NOT_EDITABLE", "message": "Completed tasks cannot be edited.", "details": {} }
  ```
  `code` is the `DomainError` code (or a generic one like `VALIDATION_FAILED`, `UNAUTHORIZED`). The frontend relies on `code`, never on `message`.
- **API-4.** Status codes:

  | Situation | Status |
  |---|---|
  | Request shape invalid (DTO validation) | 400 |
  | Not logged in / invalid token | 401 |
  | Not allowed | 403 |
  | Resource not found **or owned by another user** | 404 |
  | Business rule violated (`DomainError`) | 409 or 422 (defined per error) |
  | Concurrency conflict (INF-4) | 409 |

- **API-5.** List endpoints support filtering (by date, status) and pagination with `limit` + `cursor`.
- **API-6.** Dates in requests and responses are ISO 8601 strings in UTC; calendar dates (for daily tasks) are `YYYY-MM-DD`.

---

## 12. Testing the backend

General testing rules, file locations, suffixes and the linter / architecture-test split are in [../testing.md](../testing.md). Backend specifics:

- **BTS-1. Unit tests** (Jest) are required for every aggregate, value object and command/query handler. Handlers are tested with in-memory fakes of their ports and repositories, without a NestJS app.
- **BTS-2. Integration tests** cover repositories, mappers, query handlers and jobs, against a real MongoDB replica set in Docker.
- **BTS-3. Architecture tests** check the structural rules of this document: DOM-1, DOM-2, APP-2, SHR-2, CTX-1, CTX-2, NAM-1 (file placement), DOM-11 (errors extend `DomainError`), DOM-12 (repository per aggregate).
- **BTS-4.** The fake clock (testing.md TST-5) is an in-memory implementation of the `Clock` port.

---

## 13. Naming conventions

- **NAM-1.** Files: `kebab-case`, with a suffix that says what they are:

  | Suffix | Contains |
  |---|---|
  | `.command.ts` / `.query.ts` | Command / query class |
  | `.handler.ts` | Command, query or event handler |
  | `.event.ts` | Domain or integration event |
  | `.error.ts` | `DomainError` subclass |
  | `.repository.ts` | Repository interface (domain) |
  | `mongo-*.repository.ts` | Repository implementation (infrastructure) |
  | `.schema.ts` / `.mapper.ts` | Mongoose schema / document ↔ domain mapper |
  | `.controller.ts` | HTTP controller |
  | `.request.ts` / `.response.ts` | HTTP DTOs |
  | `.job.ts` | Scheduled job |
  | `.module.ts` | NestJS module |
  | `.public-api.ts` | A context's public API |
  | `.constants.ts` | Named constants of that context and layer (coding-standards.md CS-18) |

  Aggregates and value objects have **no suffix** (`task.ts`, `email.ts`): they are the domain language.
- **NAM-2.** Classes: `PascalCase` matching the file (`create-task.handler.ts` → `CreateTaskHandler`). Interfaces are not prefixed with `I` (`TaskRepository`, implemented by `MongoTaskRepository`).
- **NAM-3.** Events in past tense (`TaskCompleted`), commands in imperative (`CompleteTask`), queries as questions (`GetTasksForDay`).

---

## 14. Review checklist

Before merging backend code:

- [ ] Does every new business rule live in an aggregate or value object (not in a handler/controller)?
- [ ] Is every new term in domain.md's ubiquitous language?
- [ ] Is the domain still free of framework imports?
- [ ] Does each command change only one aggregate (or is it the documented exception)?
- [ ] Are new domain rules covered by unit tests named after the rule?
- [ ] Are new endpoints in Swagger, and do DTOs implement `packages/contracts` types?
- [ ] Do architecture tests and lint pass?
