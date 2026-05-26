# Agent Guidelines

This document is for AI coding agents (Claude Code, Copilot, etc.).
Read this **before** making any changes to this repository.

---

## Project Overview

This is a fork of [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats) — a Vercel-deployed Node.js API that generates dynamic GitHub stats cards as SVGs.

- Entry points: `api/*.js` (Vercel serverless functions)
- Core logic: `src/`
- Tests: `tests/`
- Node.js version: `>=22` (see `.nvmrc`)

---

## CI Checks That Must Pass

All three checks must pass before merging.

### 1. ESLint

```bash
npm run lint
```

- Config: `eslint.config.mjs`
- Zero warnings allowed (`--max-warnings 0`)
- Covers `src/`, `scripts/`, `tests/`, `api/`, `themes/`

### 2. Prettier

```bash
npm run format:check
```

- Config: `.prettierrc.json`
- Run `npm run format` to auto-fix formatting issues before committing.

### 3. Jest Tests

```bash
npm test
```

- Runs with `--coverage`
- If you add new functionality, add corresponding tests in `tests/`
- Do not delete or skip existing tests to make CI pass — fix the root cause.

---

## Pre-Push Checklist

Before pushing any commit, verify:

- [ ] `npm run lint` → exits 0
- [ ] `npm run format:check` → exits 0
- [ ] `npm test` → exits 0

---

## Branch Strategy

- Development branches: `claude/**` or `feat/**`
- Production branch: `main` (auto-deploys to Vercel)
- Never force-push to `main`.

---

## What NOT to Do

- Do not skip or disable ESLint rules to suppress errors — fix the underlying issue.
- Do not modify `package-lock.json` manually.
- Do not commit `.env` files or API tokens.
- Do not change Vercel config (`vercel.json`) without understanding the routing implications.
- Do not run `npm test:e2e` in CI unless the environment has a live GitHub token set up.
