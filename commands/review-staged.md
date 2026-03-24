---
description: Review staged changes for code, comments, and test issues — then fix them
---

Review all staged changes and fix any issues found. This is a two-phase workflow: review first, then fix after I confirm.

**Phase 1 — Review**

1. Run `git diff --cached --stat` to list staged files and change sizes.
2. Run `git diff --cached` to get the full diff.
3. Run `git log --oneline -5` for recent commit context.
4. **Read each changed/new file in full** (not just the diff) to understand surrounding context.
5. **Search the codebase** for related code: consumers of changed APIs, similar patterns, existing tests, shared utilities. This prevents false positives and catches missed opportunities (e.g., DRY violations elsewhere).
6. Analyze every staged change across these categories:

   | Category            | What to look for                                                                                                          |
   | ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
   | **Critical Issues** | Bugs, race conditions, shared mutable state, security holes, data loss risks, silent failures                             |
   | **Code Quality**    | DRY violations, unnecessary complexity, poor naming, missing error handling, dead code, unused imports                    |
   | **Comments**        | Stale/migration context ("was X, now Y"), restating the obvious, missing JSDoc on public APIs (if project convention)     |
   | **Tests**           | Missing coverage for branches/edge cases, flaky patterns (real timers, shared state), redundant tests, fragile assertions |

7. Present findings in a structured review:

   **Summary**: 1-3 sentence overall assessment.

   Then a table per category (skip empty categories):

   | Severity                            | File:Line | Issue       | Suggested fix |
   | ----------------------------------- | --------- | ----------- | ------------- |
   | critical / quality / comment / test | path:line | Description | What to do    |

8. **Ask me** whether to proceed with fixes before making any changes. Do NOT auto-fix.

**Phase 2 — Fix (only after I confirm)**

9. Group fixes by file independence so agents can run in parallel.
10. Create a todo list with one item per fix for progress tracking.
11. Launch parallel agents (via the Task tool) — one per independent group of files. Each agent prompt must:
    - Include the exact file paths and line numbers
    - Describe every fix to apply with before/after context
    - Instruct the agent to read files before editing
    - Follow all Personal Rules from AGENTS.md (no emojis, minimal comments, DRY, meaningful naming)
12. After all agents complete, **read every modified file** to verify correctness.
13. Present a summary table of all changes made:

| File | Changes applied               |
| ---- | ----------------------------- |
| path | Brief description of each fix |

**Rules**:

- Scope is **staged changes only** (`git diff --cached`). Never review unstaged changes.
- Always read full files, not just diffs, before judging — context matters.
- Always search for consumers and related code before flagging an issue.
- Do NOT auto-fix without asking — always present the review first.
- Review priorities: security > bugs > error handling > performance > DRY/KISS > patterns.

$ARGUMENTS
