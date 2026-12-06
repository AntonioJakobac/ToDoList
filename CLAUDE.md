# ToDoList

A to-do list app built with spec-driven development: specs are written first, and code follows from them.

## Repository layout

- `docs/` — specs and design documents. Read the relevant spec before implementing a feature.
  - `docs/domain.md` — domain spec (ubiquitous language, business rules R*/T*, use cases).
  - `docs/arhitecture/backend.md` — backend architecture rules (DDD layers, conventions). Follow it for all `api/` work.
  - `docs/testing.md` — testing rules and the linter / architecture-test split, for all apps.
  - `docs/coding-standards.md` — coding rules for all apps (imported below).
- `web/` — frontend: Next.js 16 (App Router) + React 19, TypeScript. See `web/CLAUDE.md`.
- `api/` — backend (not set up yet).
- `packages/` — shared code used by `web` and `api` (not set up yet).

## Conventions

- TypeScript everywhere (all apps and packages). No plain JavaScript source files.
- Package manager: npm.
- Node.js 24 (LTS).

## Coding standards

@docs/coding-standards.md

## Workflow

- The project is being built step by step. Do only the step asked for; don't scaffold ahead.
- When behavior is defined in a spec under `docs/`, the spec is the source of truth. If code and spec disagree, flag it rather than silently picking one.
