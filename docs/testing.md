# Testing & Code Quality

How code is tested and checked in all apps. App-specific details are in [arhitecture/backend.md](arhitecture/backend.md) (section *Testing the backend*) and [arhitecture/frontend.md](arhitecture/frontend.md).

---

## 1. Test types

| Type | Purpose | Status |
|---|---|---|
| **Unit** | Business rules and logic in isolation. Fast, no database, no network, no framework app. | Required |
| **Integration** | Our code working with real infrastructure (database, framework wiring). | Required |
| **Architecture** | The structure of the code follows the architecture rules. | Required (backend) |
| **E2E** | Full user flows through the running frontend and backend. | Decided later, once both apps exist |

Most tests are unit tests; fewer integration tests; few E2E tests (test pyramid).

---

## 2. General rules

- **TST-1. Location.** Tests live in a `test/` folder in each app, **outside** `src/`, mirroring the `src/` folder structure. `src/` contains no test files.

  ```
  api/
  ├── src/modules/tasks/domain/task.ts
  └── test/
      ├── unit/modules/tasks/domain/task.spec.ts
      ├── integration/modules/tasks/infrastructure/mongo-task.repository.int-spec.ts
      └── architecture/layers.arch-spec.ts
  ```

- **TST-2. File suffixes.**

  | Type | Folder | Suffix |
  |---|---|---|
  | Unit | `test/unit/` | `.spec.ts` |
  | Integration | `test/integration/` | `.int-spec.ts` |
  | Architecture | `test/architecture/` | `.arch-spec.ts` |

- **TST-3. Test names describe behaviour and reference the rule** they verify: `"T6: cannot complete a planned task"`, `"R3: rejects a password without a symbol"`. This replaces comments (coding-standards.md CS-5).
- **TST-4. Every business rule has a test.** Each rule in [domain.md](domain.md) (`R*`, `T*`) is covered by at least one unit test.
- **TST-5. Time is controlled.** Code never reads the system clock directly; tests use a fake clock so time-based rules (expiry, statuses, deletion windows) are deterministic.
- **TST-6. Tests are independent.** No test depends on another test's result or order. Integration tests start from an empty database.
- **TST-7. Arrange / Act / Assert.** Each test has one clear setup, one action, and assertions about that action's outcome. One behaviour per test.
- **TST-8. Test through public behaviour.** Tests use the public methods of what they test, never private fields or internals.
- **TST-9. Coding standards apply to tests**, including no comments and no magic values (test constants and builders are allowed and encouraged).
- **TST-10. All tests, lint and type checks pass** before code is merged.

---

## 3. Linting vs. architecture tests

The linter and the architecture tests must **never check the same thing**.

| Linter (ESLint + Prettier) | Architecture tests |
|---|---|
| Checks **one file at a time**: how code is written | Checks **relations between files**: how the code is structured |
| Formatting (Prettier) | Layer dependencies (inward-only rule) |
| TypeScript strictness: no `any`, no floating promises, no unused code | Forbidden framework imports in inner layers |
| Naming of variables, functions, classes | No imports across bounded contexts except their public API |
| No magic numbers, function length / parameter limits | `shared/` never imports `modules/` |
| Named exports only (with framework exceptions) | File placement: `*.handler.ts` only in `application/`, `*.controller.ts` only in `interface/`, `*.schema.ts` only in `infrastructure/`, etc. |
| React / Next.js rules (web only) | Class rules: every domain error extends `DomainError`, every aggregate has a repository interface |

- **LNT-1.** The ESLint config lives in `packages/eslint-config` and is shared by `api` and `web`. Each app may add rules on top but not weaken the shared ones.
- **LNT-2.** **No import/boundary rules in ESLint** (e.g. `no-restricted-imports` for layers, `eslint-plugin-boundaries`). Import structure is owned by the architecture tests.
- **LNT-3.** Architecture tests use an ArchUnit-style library (similar to NetArchTest in .NET) running in the app's test runner. The exact library is chosen when the app is set up.
- **LNT-4.** When a new rule is added to a spec, decide which side checks it using the table above, and add it to that side only.
