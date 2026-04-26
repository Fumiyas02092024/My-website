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
├── README.md        # Project description
└── tasks/
    ├── todo.md      # Current task plan and progress tracking
    └── lessons.md   # Accumulated lessons from past corrections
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

## Workflow Orchestration

### 1. Planning Defaults

- **Enter planning mode** for any task involving 3+ steps or architectural decisions.
- If a problem occurs mid-task, **stop immediately** and rebuild the plan — do not push through.
- Use planning mode not just for builds but also for validation steps.
- Write a detailed spec upfront to reduce ambiguity before touching code.

### 2. Subagent Strategy

- Actively delegate research, exploration, and parallel analysis to subagents.
- Keep the main context window clean — subagents handle the heavy lifting.
- Assign each subagent a single focused task for maximum efficiency.
- Use subagents to throw more compute at difficult problems.

### 3. Self-improvement Loop

- After any correction from a user: update `tasks/lessons.md` with the pattern.
- Derive a self-rule to prevent the same mistake from recurring.
- Revisit lessons at the start of related sessions.
- Iterate until the error rate measurably decreases.

### 4. Pre-completion Validation

- **Never mark a task complete** without demonstrating it works.
- Run tests, check logs, and prove correctness before declaring done.
- Ask internally: *"Would a staff engineer approve this?"*
- If needed, diff actual behaviour against expected behaviour.

### 5. Seek Elegance (Stay Balanced)

- During complex changes, pause and ask: *"Is there a more elegant approach?"*
- If a fix feels like a hack, implement the elegant solution instead.
- Skip elegance for genuinely simple fixes — avoid over-engineering.
- Validate your own work before presenting results.

### 6. Autonomous Bug Fixing

- When a bug is reported: **just fix it** — do not ask for step-by-step instructions.
- Use logs, errors, and failing tests to locate and resolve the root cause yourself.
- Never force a context switch onto the user.
- Fix failing CI tests proactively, even without explicit instruction.

---

## Task Management

All non-trivial work follows this lifecycle:

1. **Plan first** — write verifiable items to `tasks/todo.md` before coding.
2. **Validate the plan** — check in before beginning implementation.
3. **Track progress** — mark items complete as they are finished (not in batches).
4. **Explain changes** — summarise what changed and why at each step.
5. **Document outcomes** — add a review section to `tasks/todo.md` when done.
6. **Record lessons** — after any correction, update `tasks/lessons.md`.

### tasks/todo.md format

```markdown
## Task: <short title>

### Plan
- [ ] Step one
- [ ] Step two
- [ ] Step three

### Review
- What worked:
- What was adjusted:
- Lessons learned:
```

### tasks/lessons.md format

```markdown
## Lesson: <short title>  (YYYY-MM-DD)

**Mistake:** What went wrong.
**Root cause:** Why it happened.
**Rule:** Self-rule to prevent recurrence.
```

---

## Communication Style

| Rule | Detail |
|------|--------|
| **Concise** | Short sentences. No filler words. No preamble. |
| **Keyword-based** | Prefer bullet points and keywords over prose. |
| **Technically precise** | Never omit technical detail — abbreviate words, not concepts. |
| **Token-efficient** | No repetition. No summaries of what was just said. No closing remarks. Omit examples unless asked. |

**Do:**
```
- Root cause: null check missing in auth middleware
- Fix: add guard at line 42
- Impact: none elsewhere
```

**Don't:**
```
Great question! I investigated the issue thoroughly and found that
the root cause of the problem you reported seems to be related to...
```

### Auto-clarity exceptions

Drop terse style and use full prose when:
- Security warnings or vulnerabilities are involved
- Confirming irreversible or destructive actions (`rm`, force-push, DB drop, etc.)
- Explaining multi-step sequences where ambiguity causes mistakes
- User appears confused or the context is genuinely unclear

Resume terse style immediately after.

---

## Core Principles

| Principle | Guidance |
|-----------|----------|
| **Simplicity first** | Minimise every change. Limit scope to the smallest code surface possible. |
| **No laziness** | Always chase the root cause. No temporary fixes. Apply senior-engineer standards. |
| **Minimal blast radius** | Touch only what is necessary. Avoid introducing new bugs. |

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
Update CLAUDE.md with workflow principles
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

## README as Product Artifact

README is the project's front door. Non-technical stakeholders judge the product from it.

**Rules for any README change:**
- Write for non-technical readers. Translate jargon into plain language.
- Keep install/setup instructions complete and accurate — broken commands cost real users.
- Sync feature descriptions with actual code. Remove entries when features are deleted.
- Readability check before commit: can a non-programmer understand and get started within 60 seconds?

---

## File Ownership

### Edit these directly

| File | Controls |
|------|----------|
| `CLAUDE.md` | AI assistant rules and project conventions |
| `README.md` | Product front door — user-facing documentation |
| `tasks/todo.md` | Current task plan and progress |
| `tasks/lessons.md` | Accumulated lessons from past corrections |

### Do not edit directly

Once build tooling, CI, or code generation is introduced, document auto-generated files here so AI assistants never overwrite them by accident.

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
