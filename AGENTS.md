# Agent Guidelines

This document is for AI coding agents (Claude Code, Copilot, etc.).
Read this **before** making any changes to this repository.

---

## Project Overview

This is a personal fork of [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats), deployed on Vercel as a private stats API server.

- **Purpose**: Self-hosted GitHub stats card API to avoid rate limits on the public shared server.
- **Live URL**: `https://my-github-stats-two-alpha.vercel.app`
- **Used by**: `henry9904/henry9904` profile README
- Entry points: `api/*.js` (Vercel serverless functions)
- Core logic: `src/`
- Node.js version: `>=22` (see `.nvmrc`)

---

## Repository State

This fork has **no GitHub Actions CI workflows**. There are no automated lint/test checks on push.

If you make changes locally and want to verify before pushing:

```bash
npm install
npm run lint          # ESLint (zero warnings)
npm run format:check  # Prettier
npm test              # Jest (with coverage)
```

These are optional but recommended for non-trivial changes.

---

## When to Make Changes

This repo is mostly **set-and-forget**. Common reasons to touch it:

1. **Merge Dependabot PRs** — auto-generated dependency update PRs. Safe to merge directly.
2. **Sync from upstream** — pull in bug fixes or new features from `anuraghazra/github-readme-stats` via GitHub's "Sync fork" button.
3. **Tweak stats card appearance** — adjust query parameters in `henry9904/henry9904` README, not here.

---

## Deployment

- Vercel auto-deploys on every push to `main`.
- The GitHub token (`PAT_1`) is set as an environment variable in Vercel — do **not** commit it to the repo.
- Do not change `vercel.json` routing without understanding the serverless function structure.

---

## What NOT to Do

- Do not commit `.env` files or tokens.
- Do not modify `package-lock.json` manually.
- Do not add GitHub Actions workflows without testing them locally first — this fork has no CI baseline to compare against.
