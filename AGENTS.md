# AGENTS.md — AI Coding Agent Guidelines (`@qozara/ai-proxy-monorepo`)

This document defines operational guidelines, security constraints, and verification commands for AI coding agents working on **`ai-proxy`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Security-First & Stateless Privacy (NON-NEGOTIABLE)**:
   - Maintain **Stateless BYOK Envelope Encryption** (zero server-side secret persistence) and strict **Dynamic Origin Validation** (`*.qozara.org` + `localhost`).
   - Never commit `.env`, `.dev.vars`, or user keys; use `.env.example` / `apps/worker/example.dev.vars` for placeholders.
   - Run `npm audit --audit-level=high`, `gitleaks`, and `semgrep` (via `verify-gates.sh`) before committing or pushing.

2. **Isomorphic Client SDK Boundary**:
   - Keep `packages/client` (`@qozara/ai-client`) runtime-agnostic so browser apps, Node.js CLIs, and edge workers consume it cleanly without server secrets or DOM assumptions.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest tests *before* modifying worker routes, crypto envelopes, or client SDK code; never skip or weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - Never leak absolute local workstation paths (OS user home directories or `file:///`) or `.sqlite`/`.ndjson`/`.db` artifacts into tracked files.

---

## Verification Command Registry

```bash
# Deterministic SDLC quality gates
~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"

# Typecheck, tests, and build
npm run check
npm test
npm run build
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Edge Worker Service | `apps/worker/` |
| Isomorphic Client SDK (`@qozara/ai-client`) | `packages/client/` |
| Architecture Decision Records | `docs/adr/` |
| Package Manifest & Scripts | `package.json` |
