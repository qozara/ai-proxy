# AGENTS.md — AI Coding Agent Guidelines (`@qozara/ai-proxy-monorepo`)

This document defines operational guidelines, security constraints, and verification commands for AI coding agents working on **`ai-proxy`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Security-First & Stateless Privacy (NON-NEGOTIABLE)**:
   - Maintain **Stateless BYOK Envelope Encryption** (zero server-side secret persistence) and strict **Dynamic Origin Validation** (`*.qozara.org` + `localhost`).
   - Never commit `.env`, `.dev.vars`, or user keys; use `.env.example` / `apps/worker/example.dev.vars` for placeholders.
   - Run `npm audit --audit-level=high` before committing or pushing. If optional maintainer SDLC tooling (`gitleaks`, `semgrep`, or `verify-gates.sh`) is installed, run it as well.

2. **Isomorphic Client SDK Boundary**:
   - Keep `packages/client` (`@qozara/ai-client`) runtime-agnostic so browser apps, Node.js CLIs, and edge workers consume it cleanly without server secrets or DOM assumptions.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest tests *before* modifying worker routes, crypto envelopes, or client SDK code; never skip or weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; use `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - **Staging Pointer Invariant:** `staging` is an ephemeral Vercel `preview.*` pointer—push PR commits for UAT via `git push --force-with-lease origin HEAD:refs/heads/staging` (never commit directly to or open PRs against `staging`), and let `.github/workflows/sync-staging.yml` unconditionally reset `origin/staging` to `origin/main` on every merge to `main`.
   - Never leak absolute local workstation paths (OS user home directories or `file:///`) or `.sqlite`/`.ndjson`/`.db` artifacts into tracked files.

---

## Verification Command Registry

```bash
# Standard baseline verification (required for all contributors)
npm run check
npm test
npm run build
npm audit --audit-level=high

# Optional maintainer SDLC quality gates (if qozara/agent-harness is installed)
# ~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Edge Worker Service | `apps/worker/` |
| Isomorphic Client SDK (`@qozara/ai-client`) | `packages/client/` |
| Architecture Decision Records | `docs/adr/` |
| Package Manifest & Scripts | `package.json` |

---

## Infrastructure & Deployment (`qozara/infra`)

- **Zero ClickOps:** Do not manually edit Cloudflare DNS/R2/TLS or Vercel project/domain/env schemas in web dashboards. Manage all infra declaratively via PR in `qozara/infra/stacks/ai-proxy/` (using `modules/qozara-app`). Isolated state: `apps/ai-proxy/terraform.tfstate`.
- **Domains:** `ai.qozara.org` (preview: `preview.ai.qozara.org`).
- **Secrets & Env Values:** OpenTofu manages env var **names and targets only** (`lifecycle { ignore_changes = [value] }`). Set or rotate actual secret values with `vercel env add` or the Vercel dashboard—never commit them.
- **Release & Rollback:** Push PR commits to `staging` (`git push --force-with-lease origin HEAD:refs/heads/staging`) to smoke-test `preview.*`, pass `verify-gates.sh` + CI before merging to `main` (production deploy), and keep `vercel rollback` ready for instant rollback.
