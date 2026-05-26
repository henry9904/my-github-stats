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

---

## AI Agent Mistakes Log

이 섹션은 AI 에이전트가 이 레포에서 실수한 내용을 기록합니다.
새로운 실수를 발견하면 아래에 추가하세요.

형식:
```
### YYYY-MM-DD — Agent: [이름]
**실수**: 무슨 일이 있었는지
**영향**: 어떤 문제가 생겼는지
**수정**: 어떻게 고쳤는지
**교훈**: 다음에 뭘 확인해야 하는지
```

---

### 2026-05-26 — Agent: Claude Code

**실수**: AGENTS.md 초안에서 "ESLint / Prettier / Jest CI 체크를 통과해야 머지 가능" 이라고 명시함.

**영향**: 실제로는 `.github/workflows/` 디렉토리 자체가 없어 CI가 전혀 없음. 다른 에이전트가 이 문서를 읽으면 존재하지 않는 CI gate를 통과하려고 시간을 낭비할 수 있음.

**수정**: "CI 체크 없음, 로컬에서 수동 확인 가능" 으로 정정.

**교훈**: CI 요구사항을 문서화하기 전에 반드시 `.github/workflows/` 존재 여부를 먼저 확인할 것. `package.json`에 스크립트가 있다고 CI가 있다는 뜻이 아님.
