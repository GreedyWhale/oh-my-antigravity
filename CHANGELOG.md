# Changelog

All notable changes to `oh-my-antigravity` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Global handoff & automation prompt discipline rule (`rules/handoff-prompt-discipline.md`) enforcing doc verification before drafting cross-session/subagent/`/swarm` prompts and explicit mode, verification, write-path whitelist, and halt clauses.
- Highest-priority user-facing communication & anti-drift rules (`rules/communication-guardrails.md`), covering 6 rules: display override against skill boilerplate, zero-fact-loss plain Chinese, terminology vs. buzzword discipline, single unambiguous recommendation, root-cause-first corrections, and Bad-vs-Good self-check.
- Bilingual repository homepage (`README.md` in Chinese and `README.en.md` in English) with workflow Mermaid diagram, quick start commands, and Antigravity mode cheatsheet.
- Human-facing walkthrough guide for multi-agent workflows (`docs/guides/swarm-workflow-guide.md`).
- Progressive-disclosure starter template for project root `AGENTS.md` (`templates/AGENTS.md`).
- Repository governance & community files (`CONTRIBUTING.md`, `CHANGELOG.md`, `.gitignore`, and GitHub Issue / PR templates).

### Changed
- Relocated `swarm-workflow-playbook.md` to `docs/swarm-workflow-playbook.md` to align with its own placement convention (`docs/swarm-workflow-playbook.md`).

## [0.1.0] - 2026-12-21

### Added
- Initial repository setup with MIT `LICENSE`.
- Multi-Agent Engineering Execution Protocol (`swarm-workflow-playbook.md`) covering `/grill-me` → `/plan` → `/swarm` wave lifecycle, baseline gates, `@verifier` audit protocol, and production risk matrix.
