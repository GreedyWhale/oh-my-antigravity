# Multi-Agent Engineering Execution Protocol (`/grill-me` → `/plan` → `/swarm`)

**Scope**: Standalone / **non-BMAD projects only**. In repositories managed by BMAD (`_bmad/` present), follow BMAD's native workflow instead and do NOT load this protocol (use root `AGENTS.md` for project invariants).
**Audience**: Coding Agents (Primary) & Human Operator (Trigger / Approval only).
**Objective**: Maximize long-term codebase quality, architectural integrity, and defect prevention across large multi-module repositories.
**Normative Keywords**: `MUST`, `MUST NOT`, `SHOULD` follow RFC-2119 strictness.

---

## 0. Operator Entry (Human Actions Only)

1. **Precondition**: Ensure repository has an initialized `.git` directory and clean working tree BEFORE starting the agent session (required for `workspace: "share"` / `"branch"` isolation).
2. **Placement**: Store this protocol at `docs/swarm-workflow-playbook.md` (read on demand; `MUST NOT` rename to root `AGENTS.md`).
3. **Standard Invocation Commands**:
   - **Requirements Alignment**: `/grill-me Read @docs/swarm-workflow-playbook.md and execute Phase 1 against <input/docs>.`
   - **Plan & Foundation**: `/plan Read @docs/swarm-workflow-playbook.md and execute Phase 0 + Phase 2. Wait for approval before writing files.`
   - **Parallel Execution**: `/swarm Read @docs/swarm-workflow-playbook.md and execute Phase 3 for the approved wave plan. Stop before git commit.`
   - **Consolidation Refactor**: `Read @docs/swarm-workflow-playbook.md and execute Phase 4.1 (Consolidation Wave). No new features.`
   - **Architecture Snapshot**: `Pause implementation. Output a 1-screen current system map: active modules, data flows, verifiable user paths, and known risks.`
   - **Defect Prevention**: `Convert the recurring defect into a deterministic lint/type/test check or a 1-line AGENTS.md rule per Phase 4.2.`

---

## 1. Execution Modes & Wave Lifecycle

### 1.1 Wave Taxonomy
Large repositories `MUST` progress via four distinct wave types:

| Wave Type | Concurrency | Scope & Invariants |
| :--- | :--- | :--- |
| **W0: Foundation & Walking Skeleton** | Single-agent (`MUST NOT` use `/swarm`) | Core domain schema, error/logging (and auth if applicable) framework, mechanical lint/type gates, isolated test harness, plus **1 end-to-end vertical slice** validating the full stack before scaling out. |
| **W1: Feature Delivery** | Single-agent or `/swarm` | Strategy selected by module nature: **Backend-first** for multi-consumer or high-consistency domain engines (billing, permissions, core workflows); **Vertical slice** for UI/interaction-driven features where UI shape determines API contracts. |
| **W2: Consolidation Refactor** | Single-agent (`MUST NOT` use `/swarm`) | Triggered every 2–3 feature waves. Zero new features. Extract logic/UI duplicated >= 2 times into deep shared modules, migrate callers, update local `index.ts` exports. |
| **W3: Schema / Contract Migration** | Single-agent (`MUST NOT` use `/swarm`) | Any breaking or shared contract/DB schema change. `MUST` use **Expand-Contract** (additive compatible change → migrate callers → remove legacy fields) and pass full regression before resuming parallel waves. |

### 1.2 Mode Selection & Mandatory `/swarm` Admission Gate
- **Single-agent**: W0, W2, W3, 0→1 domain exploration, shared infrastructure edits.
- **`/grill-me`**: Ambiguous requirements, contradictory upstream specs, unsettled architectural trade-offs.
- **`/plan`**: Complex multi-file changes requiring explicit boundary review before code generation.
- **`/swarm` Admission Gate**: Strictly limited to tasks with (a) stable shared contracts, (b) physically disjoint file/directory ownership, and (c) automated verification commands. If the operator requests `/swarm` for W0, W2, W3, deep refactoring, DB migrations, unresolved specs, or concurrency/performance debugging, the agent `MUST` refuse parallel execution, state why in plain language, and propose single-agent execution instead.
- **`/boost`**: Deep single-problem investigation (race conditions, memory leaks, algorithmic or performance regressions).
- **`/teamwork`**: Multi-day, multi-milestone greenfield or migration programs requiring milestone audit gates.

---

## 2. Phase 0: Repository Baseline & Mechanical Enforcement

Agents initializing a repository `MUST` establish these invariants before any parallel wave:

### 2.1 Two-Level Context Architecture (Progressive Disclosure)
- **Level 1 — Root `AGENTS.md` (`MUST` be <= 100 lines)**:
  - `MUST` contain only: repository purpose (1 line), canonical verification command (`typecheck && lint && test && build`), non-negotiable engineering invariants, and 5–8 pointers to Level-2 domain indices.
  - `MUST NOT` enumerate individual functions, UI components, API payloads, or tutorial prose.
- **Level 2 — Local Barrel Exports / Domain Indices (Read on demand)**:
  - Prefer real code entrypoints (`index.ts` with 1-line JSDoc per export) over manually maintained Markdown inventories to eliminate doc drift.
  - Workers `MUST` read only indices relevant to their assigned domain.

#### Canonical Root `AGENTS.md` Template
```markdown
# <Project> Engineering Rules

## Commands
- Verify: `<typecheck> && <lint> && <test> && <build>`

## Invariants
- Security (Tailor to Project): Never leak stack traces or secrets. [If auth/multi-tenancy applies: All endpoints MUST use `<routeFactory>` with explicit auth/tenant policy.]
- No Duplication: Never use raw `fetch` or re-implement existing UI/domain primitives inside feature modules.
- Parallel Boundaries: During `/swarm`, workers MUST NOT edit `docs/spec.md`, shared contracts, DB migrations, or global entrypoints.
- Circuit Breaker: If the same error fails after 2 fix attempts, STOP and escalate root cause to `@coordinator` / operator.
- Test Integrity: Never weaken or delete existing assertions to make a failing build pass.

## Domain Indices (Read Only What Applies)
- Domain glossary & ADRs: `GLOSSARY.md`, `docs/adr/`
- Shared UI primitives: `client/src/components/ui/index.ts`
- Shared backend services: `server/src/shared/index.ts`
- Module specifications: `docs/specs/<module>.md`
```

### 2.2 Mechanical Gates Over Documentation
- Convert architectural boundaries into deterministic checks rather than prose rules:
  - Strict static typing (`strict: true` / `pyright` strict).
  - Module boundary & import linting (e.g., `eslint-plugin-boundaries`, `dependency-cruiser`, banned raw-`fetch` rules).
  - Secure-by-default middleware/route factories enforcing input schema validation, error sanitization, and (when auth/multi-tenancy applies) explicit auth/tenant scoping at compile/runtime.
- **Documentation Scope**: Keep code/types/OpenAPI/`index.ts` as source of truth for signatures. Restrict manual docs to `GLOSSARY.md` (domain terms) and `docs/adr/` (irreversible trade-offs).

### 2.3 Parallel-Safe Test Infrastructure
- Baseline `MUST` include passing smoke tests running under full isolation (per-test temp directory / DB schema / transaction rollback; zero shared mutable state; zero external network calls via deterministic Fake Adapters).
- If tests execute in a port-restricted sandbox, provide an in-process HTTP invocation helper instead of loopback socket listeners.

---

## 3. Phase Execution Specifications

### Phase 1: Requirements Alignment (`/grill-me`)
- **Precondition**: Raw upstream docs or initial prompt provided. `MUST NOT` write production code.
- **Actions**:
  1. Read all upstream sources completely. Never ask the operator for facts discoverable in files.
  2. Separate **Engineering Defaults** (naming, standard wrappers, routine validations) into a compact 1-line-per-item auto-accepted list; reserve interactive questions strictly for genuine business/architectural trade-offs.
  3. Present at most 2–3 high-impact decisions per round using structured choice widgets (`ask_question`) when available, citing exact source file + line evidence for any upstream conflict or scope cut.
  4. Classify unresolved items:
     - **Class A (Technical)**: Recommend and settle directly.
     - **Class B (Reversible Business Detail)**: Adopt recommended default and record under `Assumptions` in `docs/spec.md`.
     - **Class C (Irreversible / High-Risk Business Conflict)**: Draft <= 3 concise multiple-choice questions for the operator to send upstream; block dependent work until resolved.
- **Exit Gate**: MVP scope, `Non-Goals`, canonical domain terms/enums, and irreversible architecture choices settled. For large multi-session projects, create/update `GLOSSARY.md` and `docs/adr/`.

### Phase 2: Specification, Contracts & Baseline (`/plan`)
- **Precondition**: Phase 1 Exit Gate passed.
- **Brownfield Rule**: On existing repositories, map affected call chains and write **characterization tests** locking existing behavior at target seams before designing changes.
- **Actions**:
  1. Produce a reviewable implementation plan specifying: directory layout, mutually exclusive worker ownership, coordinator-owned shared entrypoints, wave schedule, and verification commands.
  2. Upon approval, implement **only** the baseline: `docs/spec.md` (with `Non-Goals` & `Assumptions`), root `AGENTS.md`, shared type/schema contracts, mechanical lint/type config, isolated test harness + smoke tests, and 1 baseline `git commit`. Do not prematurely implement downstream swarm modules.
- **Exit Gate**: Baseline verification command passes with 0 errors; clean `git commit` recorded.

### Phase 3: Parallel Execution & Independent Verification (`/swarm`)
- **Precondition**: Clean git working tree on baseline commit; shared contracts built and read-only; Admission Gate passed.
- **Sizing & Workspace Rules**:
  - Cap parallel write workers at **2–4 per wave** (+ 1 read-only `@verifier`). Split larger scopes into sequential waves rather than spawning 5+ concurrent writers.
  - All write workers `MUST` use `workspace: "share"` (or `"branch"`). Restrict `workspace: "inherit"` strictly to read-only roles (e.g., `@verifier`, researchers) or non-VCS directories.
  - Assign models by task tier: high-reasoning model for coordinator & `@verifier`; lighter/faster models permitted for well-scoped, repetitive leaf modules.
- **Worker Brief Invariants**:
  - Reference `docs/spec.md` and shared contracts as single source of truth.
  - Explicitly state owned directory, forbidden files, exact exported signatures, required unit test scope, and the 2-attempt circuit breaker rule.
- **Integration & `@verifier` Audit Protocol**:
  - Coordinator integrates all completed worker branches/changes into shared entrypoints (`app.ts`, root routers, etc.) **before** terminating any worker.
  - Independent `@verifier` (read-only) `MUST` audit:
    1. **Boundary compliance**: `git status` / `git diff` confirms zero unauthorized edits to forbidden shared files.
    2. **Anti-duplication**: Flag `Duplicated Code` across modules/pages; reject if existing shared primitives were re-implemented.
    3. **Test integrity (Anti-Fake-Green)**: Confirm test count increased proportionally, no prior assertions were weakened/deleted in diff, assertions derive from `docs/spec.md` rather than mirroring buggy implementation, and at least one unmocked cross-module integration/E2E path passes.
    4. **Full suite**: Execute canonical `typecheck && lint && test && build`.
  - Defects `MUST` be routed directly to the owning `@worker` on the board until `@verifier` signs off with 0 defects.
- **Failure Recovery & Cleanup Order**:
  - Single worker drift or minor operator UAT feedback: steer via owning `@worker` or a targeted single-agent fix; do NOT discard healthy parallel work.
  - Wave-level failure or merge corruption: abort and restore via `git reset --hard <wave-baseline-commit>`. Never patch on top of corrupted parallel output.
  - **Mandatory Cleanup Order**: Merge worker changes into coordinator workspace → pass full verification → terminate completed workers (`kill`). `MUST NOT` call `kill` on a `share`/`branch` worker before its work is merged.
- **Delivery Output (Required Before Commit)**:
  - Coordinator outputs a <= 1-screen structured delivery summary containing: (1) updated module/data-flow map, (2) 1–3 concrete operator verification steps (UI path or CLI command), (3) explicit list of remaining limitations/risks.
  - Wait for operator confirmation before local `git commit`. Never auto-push. Start a fresh session or `/compact` at major phase boundaries to prevent context degradation.

### Phase 4: Maintenance & Compounding Quality

#### 4.1 Consolidation Refactor Wave (Every 2–3 Feature Waves)
- Single-agent only. Zero new features.
- Identify duplicated UI, request handling, state machines, or domain validation (>= 2 occurrences); extract into deep modules with narrow interfaces; migrate all call sites; update local `index.ts` exports; pass full verification + E2E.

#### 4.2 Retrospective Flywheel
- Whenever an agent commits a repeatable class of defect (missing auth check, raw `fetch`, forbidden cross-layer import, flaky test setup), `MUST NOT` stop at fixing the symptom.
- Encode prevention permanently in priority order: (1) compiler/type constraint → (2) lint/boundary rule → (3) shared test/runtime helper → (4) 1-line `AGENTS.md` invariant.

---

## 4. Production Risk Matrix (Mandatory Countermeasures)

| Risk Class | Failure Mode | Required Engineering Countermeasure |
| :--- | :--- | :--- |
| **Contract Drift** | Parallel edits to shared DTOs/schemas break unrelated modules | Isolate schema/contract edits into single-agent W3 waves using Expand-Contract + full regression |
| **Fake-Green Tests** | Over-mocked unit tests pass while real stack fails; agents weaken failing assertions | Require unmocked integration/E2E tests on critical paths; `@verifier` audits diff for deleted/weakened assertions |
| **Stale Documentation** | Outdated Markdown misleads agents into generating wrong code | Enforce code/types/`index.ts` as signature truth; convert style/architecture rules into lint gates; limit docs to `GLOSSARY.md` + `ADR` |
| **State / DB Pollution** | Concurrent migrations or shared test DB cause locks and flaky failures | Serialize all DB migrations; isolate test DB per process/case (schema or transaction rollback); wrap third-party APIs behind Fake Adapters |
| **Auth / Security Gaps** | Parallel endpoints omit permission/tenant checks (IDOR) or leak internals | Enforce Secure-by-Default route factories & middleware (when auth applies) and strict error/secret sanitization |
| **Context Decay & Quota Burn** | Long sessions degrade reasoning; workers loop indefinitely on one error | Reset/compact context at phase boundaries; enforce 2-attempt circuit breaker; tier models by complexity |
