<div align="center">

# oh-my-antigravity

**Battle-tested engineering protocols, workflow guides, starter templates, and practical tips for Antigravity.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Built for Antigravity](https://img.shields.io/badge/Built%20for-Antigravity-6366f1.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![GitHub Stars](https://img.shields.io/github/stars/GreedyWhale/oh-my-antigravity?style=social)](https://github.com/GreedyWhale/oh-my-antigravity)

[简体中文](./README.md) | **English**

[Quick Start](#-quick-start) · [Catalog](#-catalog) · [Workflow Overview](#-core-workflow-overview) · [Command Cheatsheet](#-antigravity-mode-cheatsheet) · [Principles](#-core-design-principles) · [Contributing](#-contributing)

</div>

---

## ✨ Why `oh-my-antigravity`?

Ad-hoc prompting works fine on standalone scripts, but breaks down quickly on **large, multi-module, long-lived repositories** where coding agents run into predictable failure modes:

- **Context Decay**: Bloated root instructions and endless sessions cause agents to forget invariants and drift.
- **Contract Drift**: Concurrent edits to shared types, DTOs, or schemas silently break sibling modules.
- **Fake-Green Tests**: Over-mocked unit tests or weakened assertions pass CI while real end-to-end flows fail.
- **Stale Documentation**: Manually maintained Markdown inventories quickly diverge from source code and mislead agents.

`oh-my-antigravity` curates production-grade **Antigravity playbooks, templates, and practices** that cleanly separate **agent-facing execution protocols** from **human-facing guides**, turning Antigravity into a predictable, auditable, compounding engineering workflow.

---

## 📚 Catalog

| Resource | Type | Audience | Purpose |
| :--- | :--- | :--- | :--- |
| [`docs/swarm-workflow-playbook.md`](./docs/swarm-workflow-playbook.md) | Protocol | **Agents (Primary)** / Operator | Strict RFC-2119 multi-agent execution protocol (`/grill-me` → `/plan` → `/swarm`), loaded on demand |
| [`docs/guides/swarm-workflow-guide.md`](./docs/guides/swarm-workflow-guide.md) | Guide (ZH) | **Human Developers** | Deep-dive explanation of Wave W0–W3, workspace isolation, `@verifier` audits, and real-world pitfalls |
| [`rules/communication-guardrails.md`](./rules/communication-guardrails.md) | Global Rule | **Agents (Always-On)** | Highest-priority communication & anti-drift rules (6 rules): override English skill boilerplate, zero-fact-loss plain Chinese, no cryptic literal translations or buzzwords, single unambiguous recommendation, zero apologies on correction |
| [`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md) | Global Rule | **Agents (Always-On)** | Cross-session, subagent, `/swarm`, and automation prompt discipline: verify real docs before drafting, mandate explicit mode, verification commands, write-path whitelist, and halt rules |
| [`templates/AGENTS.md`](./templates/AGENTS.md) | Starter Template | **Repository Root** | Progressive-disclosure root `AGENTS.md` template (strictly ≤ 100 lines) |

---

## 🚀 Quick Start

Adopt the `/grill-me` → `/plan` → `/swarm` protocol in any Git repository in 3 steps.

### 1. Fetch the Playbook & Starter Template

Ensure your repository has an initialized `.git` directory and a clean working tree, then run:

```bash
mkdir -p docs

# Fetch the on-demand agent protocol (do NOT rename to root AGENTS.md)
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/docs/swarm-workflow-playbook.md \
  -o docs/swarm-workflow-playbook.md

# Optional: fetch the minimal root AGENTS.md starter template
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/templates/AGENTS.md \
  -o AGENTS.md

# Optional: fetch always-on rules for project-level or global use
mkdir -p .agents/rules
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/rules/communication-guardrails.md \
  -o .agents/rules/communication-guardrails.md
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/rules/handoff-prompt-discipline.md \
  -o .agents/rules/handoff-prompt-discipline.md
```

> 💡 To apply these rules globally across **all workspaces**, paste [`rules/communication-guardrails.md`](./rules/communication-guardrails.md) and [`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md) into your Antigravity User Rules (or `~/.gemini/config/rules/`).

### 2. Customize `AGENTS.md`

Fill in the placeholders in your root `AGENTS.md` (keep it ≤ 100 lines):
- Your canonical verification command (e.g. `pnpm typecheck && pnpm lint && pnpm test && pnpm build`)
- Non-negotiable engineering invariants (secure-by-default route factory, no raw `fetch`, 2-attempt circuit breaker)
- 5–8 pointers to domain indices (`index.ts` barrels, `GLOSSARY.md`, `docs/adr/`)

### 3. Invoke by Phase in Antigravity

Copy and run the standard invocation commands at each phase boundary:

```text
# Phase 1: Requirements Alignment (no production code)
/grill-me Read @docs/swarm-workflow-playbook.md and execute Phase 1 against <input/docs>.

# Phase 2: Architecture Plan, Contracts & Baseline (review before writing)
/plan Read @docs/swarm-workflow-playbook.md and execute Phase 0 + Phase 2. Wait for approval before writing files.

# Phase 3: Parallel Execution & Independent @verifier Audit (pause before commit)
/swarm Read @docs/swarm-workflow-playbook.md and execute Phase 3 for the approved wave plan. Stop before git commit.
```

---

## 🔄 Core Workflow Overview

```mermaid
flowchart LR
    P1["Phase 1: /grill-me<br/>Requirements & Scope Alignment"]
    P2["Phase 2: /plan<br/>Contracts, Baseline & W0 Skeleton"]
    P3["Phase 3: /swarm<br/>Disjoint Parallel Execution"]
    V["Independent @verifier<br/>Boundary / Duplication / Test Audit"]
    P4["Phase 4: W2 Consolidation<br/>& Retrospective Flywheel"]

    P1 -->|"Exit Gate:<br/>MVP / Non-Goals / ADR"| P2
    P2 -->|"Exit Gate:<br/>Green Baseline Commit"| P3
    P3 --> V
    V -->|"Defects Found<br/>Route to @worker"| P3
    V -->|"0 Defects Signed Off<br/>Operator Confirms Commit"| P4
    P4 -->|"Every 2-3 Feature Waves<br/>Encode Rules into Lint / AGENTS.md"| P2
```

### Wave Taxonomy

| Wave Type | Concurrency | Scope & Invariants |
| :--- | :--- | :--- |
| **W0: Foundation & Walking Skeleton** | Single-agent only (`MUST NOT` use `/swarm`) | Core schema, auth/error/logging framework, mechanical lint/type gates, isolated test harness, plus 1 end-to-end vertical slice |
| **W1: Feature Delivery** | Single-agent or `/swarm` | Parallel module delivery under stable shared contracts and mutually exclusive directory ownership |
| **W2: Consolidation Refactor** | Single-agent only (`MUST NOT` use `/swarm`) | Triggered every 2–3 feature waves; zero new features; extract logic/UI duplicated ≥ 2 times into deep shared modules |
| **W3: Schema / Contract Migration** | Single-agent only (`MUST NOT` use `/swarm`) | Breaking or shared contract/DB changes using Expand-Contract with full regression before resuming parallel waves |

---

## ⚡ Antigravity Mode Cheatsheet

| Mode / Slash Command | Best For | Avoid For |
| :--- | :--- | :--- |
| **Single-agent (Default)** | W0 foundations, W2 consolidation refactors, W3 migrations, 0→1 domain exploration | Large batches of independent leaf modules |
| `/grill-me` | Ambiguous requirements, conflicting upstream specs, unsettled architectural trade-offs | Straightforward, well-defined bug fixes |
| `/plan` | Complex multi-file changes needing explicit boundary & wave review before coding | Trivial single-file edits |
| `/swarm` | Parallel execution with stable shared contracts, 100% disjoint file ownership, and automated verification | Deep refactoring, DB migrations, concurrency/performance debugging |
| `/boost` | Deep single-problem investigation (race conditions, memory leaks, algorithmic regressions) | Routine feature scaffolding |
| `/teamwork` | Multi-day, multi-milestone greenfield or migration programs requiring milestone audit gates | Small single-session tasks |
| `/compact` | Compacting context at major phase boundaries to prevent reasoning decay | — |
| `/learn` | Persisting hard-won corrections or environment setups into reusable agent guidance | — |

---

## 🧠 Core Design Principles

1. **Two-Level Progressive Disclosure**
   - **Level 1**: Keep root `AGENTS.md` strictly **≤ 100 lines** — canonical verification command, non-negotiable invariants, and domain index pointers only.
   - **Level 2**: Rely on real code entrypoints (`index.ts` barrels with 1-line JSDoc) and on-demand playbooks rather than stale Markdown inventories.
2. **Mechanical Gates Over Prose Rules**
   - Encode architectural and security boundaries as strict types, import-boundary lints, and secure-by-default route factories before resorting to prose rules.
3. **Independent `@verifier` Against Fake-Green Tests**
   - Pair every parallel wave with a read-only `@verifier` auditing boundary compliance (`git diff`), code duplication, assertion integrity, and at least one unmocked cross-module integration/E2E path.
4. **Retrospective Flywheel**
   - Whenever an agent commits a repeatable class of defect, permanently prevent recurrence in priority order: `type/compiler constraint` → `lint/boundary rule` → `shared test/runtime helper` → `1-line AGENTS.md invariant`.

---

## 🗂️ Repository Layout

```text
oh-my-antigravity/
├── README.md                              # Chinese README (Default)
├── README.en.md                           # English README (This file)
├── CONTRIBUTING.md                        # Contribution & authoring guidelines
├── CHANGELOG.md                           # Release & content changelog
├── LICENSE                                # MIT License
├── docs/
│   ├── swarm-workflow-playbook.md         # [Agent Protocol] Multi-Agent Execution Protocol
│   └── guides/
│       └── swarm-workflow-guide.md        # [Human Guide] Practical Walkthrough (ZH)
├── rules/
│   ├── communication-guardrails.md        # [Global Rule] Communication & Anti-Drift Rules
│   └── handoff-prompt-discipline.md       # [Global Rule] Handoff & Automation Prompt Discipline
└── templates/
    └── AGENTS.md                          # [Starter Template] Minimal root AGENTS.md
```

---

## 🗺️ Roadmap

- [x] Multi-Agent Engineering Execution Protocol (`/grill-me` → `/plan` → `/swarm`) & walkthrough guide
- [x] Progressive-disclosure root `AGENTS.md` starter template
- [x] Always-on communication & collaboration guardrails ([`rules/communication-guardrails.md`](./rules/communication-guardrails.md))
- [x] Cross-session & automation handoff prompt discipline ([`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md))
- [ ] Drop-in Antigravity **Skills** collection (`.agents/skills/<name>/SKILL.md`)
- [ ] Reusable **Rules & Hooks** templates (module boundary enforcement, security gates, isolated test harnesses)
- [ ] Context hygiene, model tiering, and quota optimization notes

Star or Watch the repository to follow upcoming additions, or open an [Issue](https://github.com/GreedyWhale/oh-my-antigravity/issues) to suggest a topic.

---

## 🤝 Contributing

Contributions of battle-tested Antigravity playbooks, skills, templates, and tips are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

## 📄 License

Released under the [MIT License](./LICENSE).
