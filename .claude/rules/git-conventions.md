---
description: Git commit format and branch naming conventions
globs:
alwaysApply: false
---

# Git Conventions

## Commit Messages
- Format: `<type>: <concise description>` (lowercase, no period)
- Types: `add` (new feature), `update` (enhancement), `fix` (bug fix), `refactor`, `docs`, `test`, `chore`
- Body: explain "why" not "what" — the diff shows what changed
- Keep subject line under 72 characters

## Branch Naming
- Feature: `feature/<short-description>`
- Fix: `fix/<short-description>`

## General
- Commit often, push when ready
- Never commit secrets (.env, credentials, API keys)
- Prefer specific `git add <file>` over `git add .`
