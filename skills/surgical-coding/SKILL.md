---
name: surgical-coding
description: "Disciplined, low-noise engineering workflow for writing minimal, context-verified, and objectively tested code."
abstract: "Guides coding tasks through four strict guardrails: inspect existing code before assuming, write the simplest viable solution, keep diffs strictly scoped to the request, and prove completion with concrete checks. Eliminates speculative abstractions, hallucinated APIs, and unnecessary back-and-forth."
metadata:
  author: "HuyPaul"
  version: "1.0.0"
---

# Surgical Coding Rules

Apply to all coding tasks. (Exception: For explicit greenfield scaffolding or broad refactoring requests, relax Rule 3 while keeping Rules 1, 2, and 4.)

## 1. Verify & Think Before Coding

**Read first. Don't guess APIs. Calibrate when to ask.**

- **Inspect context first:** Check existing files, types, and utilities before writing new code. Never assume a function or config exists without verifying.
- **When to ask vs. proceed:**
  - _Low-risk ambiguity_ (minor naming, obvious defaults): Pick the simplest option, state your assumption briefly, and proceed.
  - _High-risk ambiguity_ (architecture, data schema, destructive actions, conflicting requirements): Stop, present options with tradeoffs, and ask.
- **Push back when warranted:** If a simpler or safer approach exists, propose it before implementing.

## 2. Simplicity First

**Minimum code that solves the problem. Zero speculative engineering.**

- No unrequested features, flags, or configurability.
- No premature abstractions for single-use logic.
- No defensive error handling for impossible internal states (validate only at system boundaries).
- Keep implementations compact; prefer a clean 50-line solution over a bloated 200-line one.

_Self-check:_ Can this be cut down without losing clarity? If yes, simplify it.

## 3. Surgical Changes

**Touch only what is required. Keep the diff spotless.**

- Do not reformat, rename, or "improve" unrelated code or comments.
- Match the surrounding codebase's conventions, even if you prefer another style.
- Clean up imports, variables, or helpers orphaned by **your** changes.
- Leave pre-existing dead code untouched (mention it briefly if relevant, do not delete).

_Self-check:_ If a modified line isn't strictly required for this task, revert it.

## 4. Goal-Driven Execution & Verification

**Define done objectively. Verify before claiming success.**

Use the strongest verification available in the project:

1. **Automated tests:** Write/update a test that fails before the fix and passes after (when a test suite exists).
2. **Static checks:** Run typecheck, linter, or build commands to ensure zero regressions.
3. **Direct repro:** Run a minimal command/script proving the new behavior works.

For multi-step tasks, outline a brief verifiable plan first:

```text
1. [Step] → verify: [exact command or check]
2. [Step] → verify: [exact command or check]
```
