# CLAUDE.md — AI Assistant Guide for My-website

This file provides guidance for AI assistants (like Claude) working in this repository.

---

## Project Overview

**My-website** is the company website project. As of its initial state, the repository is a blank slate ready for development. This document should be updated as the project evolves.

- **Repository:** Fumiyas02092024/My-website
- **Remote:** `http://local_proxy@127.0.0.1:30368/git/Fumiyas02092024/My-website`
- **Created:** January 2026
- **Status:** Early stage — no framework or tooling selected yet

---

## Repository Structure

```
My-website/
├── CLAUDE.md        # This file — AI assistant guidance
└── README.md        # Project description
```

As the project grows, update this section to reflect the actual directory layout.

---

## Current State

This repository contains only foundational files. No framework, package manager, build tool, or test suite has been configured yet. The first development tasks will likely include:

- Choosing a tech stack (e.g., static site, Next.js, Astro, plain HTML/CSS/JS)
- Setting up a package manager (`npm`, `pnpm`, or `yarn`)
- Adding a build pipeline and development server
- Establishing a testing strategy

---

## Git Workflow

### Branches

| Branch | Purpose |
|--------|---------|
| `main` / `master` | Stable, production-ready code |
| `claude/<description>-<id>` | AI-assisted feature/fix branches |

### Branch Naming Convention

- Human-initiated features: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted work: `claude/<description>-<session-id>`

### Commit Messages

Use clear, imperative commit messages:

```
Add homepage hero section
Fix navigation link alignment
Update CLAUDE.md with project structure
```

Avoid vague messages like "update files" or "fix stuff".

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

Feature branches should be pushed and opened as pull requests — **never push directly to `main`/`master`**.

---

## Development Guidelines (To Be Established)

Once a tech stack is chosen, document the following here:

### Setup

```bash
# Example — update once stack is chosen
npm install
npm run dev
```

### Build

```bash
npm run build
```

### Tests

```bash
npm test
```

### Linting / Formatting

Document linter (ESLint, Prettier, Stylelint, etc.) commands and configuration here.

---

## Key Conventions for AI Assistants

1. **Read before editing.** Always read a file fully before modifying it.
2. **Minimal changes.** Only change what is directly requested. Do not refactor surrounding code unless asked.
3. **No new files without necessity.** Prefer editing existing files. Don't create helpers or utilities for one-off uses.
4. **No over-engineering.** Avoid adding error handling, abstractions, or configurability beyond what the task requires.
5. **Security first.** Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
6. **Commit clearly.** Use descriptive commit messages that explain *why*, not just *what*.
7. **Branch discipline.** All AI work goes on the designated `claude/...` branch. Never push to `main`/`master` directly.
8. **Ask before destructive actions.** Confirm before deleting files, force-pushing, resetting branches, or any action that is hard to reverse.
9. **Keep this file current.** When the stack, structure, or conventions change, update CLAUDE.md to reflect reality.

---

## Notes for Future Updates

When the project gains a tech stack, expand this file to include:

- Actual directory structure
- Environment variable requirements (`.env` setup)
- Database or API configuration
- Deployment process (hosting provider, CI/CD pipeline)
- Testing strategy and coverage requirements
- Accessibility and performance standards
- Design system or component library in use
