# <Project Name> Engineering Rules

> **Purpose**: <One-line description of what this repository does and its core tech stack.>
>
> _Keep this file strictly **≤ 100 lines** (Level-1 Progressive Disclosure). Do not list individual functions, UI components, or API payloads here — point agents to real code barrels (`index.ts`) and on-demand docs instead._

## Canonical Commands

- **Verify (required before completion)**: `<typecheck> && <lint> && <test> && <build>`
- **Unit / Integration Tests**: `<test command>`
- **Dev Server**: `<dev command>`

## Non-Negotiable Invariants

- **Secure by Default**: All external endpoints MUST use `<routeFactory / authMiddleware>` with an explicit auth & tenant policy. Never leak stack traces, internal errors, or secrets.
- **No Duplication**: Never use raw `fetch` or re-implement existing UI / domain primitives inside feature modules; reuse shared exports listed below.
- **Parallel Boundaries (`/swarm`)**: Workers MUST NOT edit `docs/spec.md`, shared type/schema contracts, database migrations, or global entrypoints (`app.ts`, root routers, lockfiles).
- **2-Attempt Circuit Breaker**: If the exact same error fails after 2 fix attempts, STOP immediately and escalate the root cause to `@coordinator` or the operator.
- **Test Integrity (Anti-Fake-Green)**: Never weaken, skip, or delete existing assertions to force a failing build green. Tests must verify real contract behavior, not mirror buggy implementations.
- **VCS Discipline**: During parallel waves, workers MUST NOT run `git add`, `git commit`, or `git push`.

## Domain Indices (Read Only What Applies)

- **Multi-agent execution protocol (on demand)**: `docs/swarm-workflow-playbook.md`
- **Product & architecture spec**: `docs/spec.md`
- **Domain glossary & ADRs**: `GLOSSARY.md`, `docs/adr/`
- **Shared UI primitives**: `client/src/components/ui/index.ts`
- **Shared backend services & middleware**: `server/src/shared/index.ts`
- **Shared contracts / DTOs / schemas**: `packages/shared/src/index.ts`
- **Module specifications**: `docs/specs/<module>.md`
