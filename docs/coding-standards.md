# Coding Standards

Rules for all code in the repository: `api`, `web` and `packages`. App-specific rules are in [arhitecture/backend.md](arhitecture/backend.md) and [arhitecture/frontend.md](arhitecture/frontend.md); testing rules are in [testing.md](testing.md).

**Enforce with tools first.** If a rule here can be checked by ESLint, TypeScript or an architecture test, it must be. This document is for rules that tools cannot fully check and to explain the rules that tools do check.

---

## 1. Principles

- **CS-1. KISS.** Choose the simplest solution that meets the spec. A clever solution needs a reason that the simple one fails.
- **CS-2. YAGNI.** Build only what the current spec and current step need. No code for imagined future requirements, no unused parameters, options or abstractions "for later".
- **CS-3. DRY, within a boundary.** The same knowledge (a rule, a value, a calculation) exists in one place. DRY applies **inside** a bounded context and **inside** an app. Code in different bounded contexts that only *looks* similar is not duplication and must not be merged (see backend.md SHR-4).
- **CS-4. Ubiquitous language.** Names of classes, functions, variables, files and constants use the terms from [domain.md](domain.md). No synonyms (`todo`, `item`, `job` when the domain says `task`).

---

## 2. No comments

- **CS-5. No comments in code.** None: no line comments, block comments or JSDoc. Code explains itself through names, small functions and types.
- **CS-6.** If code seems to need a comment, change the code instead: extract a well-named function or variable, introduce a named constant, or reference the rule id in a test name (`"T6: cannot complete a planned task"`).
- **CS-7.** The only exception is **tool directives** that are not explanations, such as `// @ts-expect-error` or `// eslint-disable-next-line`. Each one needs a reason in the pull request, and they should be rare.
- **CS-8.** No commented-out code. Deleted code lives in git history.

---

## 3. Clean code

- **CS-9. Names reveal intent.** A name says what something is or does, not how. Booleans read as questions (`isVerified`, `hasExpired`). Functions are verbs (`completeTask`), values are nouns. No abbreviations except universal ones (`id`, `url`, `dto`).
- **CS-10. Small functions that do one thing.** If a function needs "and" to describe it, split it. Aim for functions that fit on one screen without scrolling.
- **CS-11. Return early.** Handle invalid cases first and return or throw. Avoid nesting `if`s more than two levels deep, and avoid `else` after `return`/`throw`.
- **CS-12. Few parameters.** At most 3 parameters; more than that becomes one object parameter with named fields.
- **CS-13. No side effects hidden in names.** A function named `getX` does not change state; a function that changes state says so.
- **CS-14. Explicit types at boundaries.** Exported functions and public methods declare their parameter and return types. No `any`; use `unknown` and narrow it.
- **CS-15. Immutability by default.** Use `const` and `readonly`. Mutate only when the design requires it (e.g. an aggregate's private state).
- **CS-16. No dead code.** Unused variables, imports, functions and files are deleted.

---

## 4. No hard-coded values

- **CS-17. No magic numbers or strings.** Every value with a meaning is a named constant: `VERIFICATION_CODE_TTL_MINUTES = 15`, not `15`. Allowed literals: `0`, `1`, `-1`, `''`, `true`/`false`, and values whose meaning is obvious from a name right next to them.
- **CS-18. Constants live with their owner, not in one global folder.** A constant belongs to the bounded context and layer that own its meaning, in a `<owner>.constants.ts` file in that layer:

  | Kind of value | Example | Where it goes |
  |---|---|---|
  | Business rule value (from domain.md) | Password min length, code TTL, 30-day deactivation window, 1-month occurrence horizon | `modules/<context>/domain/<context>.constants.ts` |
  | Technical value of one layer | Mongo collection names, job intervals | That layer, e.g. `modules/<context>/infrastructure/<context>.constants.ts` |
  | Value used by several contexts with the same meaning | Shared error codes | `shared/<layer>/shared.constants.ts` |
  | Value shared by `api` and `web` | API error codes, route paths | `packages/contracts` |
  | Value that differs per environment or is secret | Database URL, JWT secret, token lifetimes, email provider settings | **Environment variables**, never a constant (backend.md INF-8) |

  A single global `constants/` folder is not used: it would make every context depend on one file and break the bounded-context and layer rules.
- **CS-19.** Constants are `UPPER_SNAKE_CASE`. A group of related constants is an `as const` object (`TASK_STATUS = { Planned: 'PLANNED', ... } as const`).
- **CS-20.** A value is defined once (CS-3). If the frontend needs a business value (e.g. the password minimum length for form validation), it comes from `packages/contracts`, not a copy.

---

## 5. Formatting and style

- **CS-21.** Formatting is done by Prettier, never by hand. Code is not discussed in review for formatting.
- **CS-22.** Named exports only, except where a framework requires a default export (e.g. Next.js `page.tsx`, `layout.tsx`).
- **CS-23.** One main concept per file (one class, one component, one value object), and the file name matches it.
