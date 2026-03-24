---
description: Analyze a branch for breaking changes compared to its base
---

Analyze the given branch for breaking changes. Follow these steps:

1. **Determine the branch** — The branch name is provided as `$1`. If no argument is given, use the current branch (`git branch --show-current`). If the current branch is `main`, `master`, or `develop`, stop and ask me which branch to analyze.

2. **Determine the base branch** — Check if `main` or `develop` exists locally or in the remote. Prefer `develop`, then `main`, then `master`. Use `git merge-base <base> <target-branch>` to find the common ancestor.

3. **Get the diff** — Run `git diff <merge-base>..<target-branch>` and `git diff <merge-base>..<target-branch> --stat` to understand the full scope of changes.

4. **Analyze for breaking changes** — Read and analyze every changed file. Specifically check for:

   - **Removed or renamed exports** (functions, classes, constants, components)
   - **Changed function signatures** (removed params, changed param order, changed return types)
   - **Changed component props** (removed props, renamed props, changed prop types or defaults)
   - **Changed API contracts** (request/response shapes, HTTP methods, endpoints)
   - **Changed event names or payloads** (custom events, pub/sub, callbacks)
   - **Changed CSS class names or selectors** that consumers may depend on
   - **Changed `register()` calls** for web components (tag names, observed attributes removed)
   - **Changed configuration shape** (config keys removed or renamed)
   - **Dependency changes** that could affect consumers (major version bumps, removed deps)
   - **Changed behavior** that existing consumers rely on (silent logic changes)

5. **Report findings** — Present the analysis in this format:

   **Branch**: `<branch-name>`
   **Base**: `<base-branch>` (merge-base: `<sha>`)
   **Files changed**: `<count>`

   ### Breaking Changes

   For each breaking change found, list:

   - **[File:Line]** — Description of what broke and why it's breaking
   - **Impact**: Who/what is affected
   - **Migration**: What consumers need to change

   If no breaking changes: state "No breaking changes detected."

   ### Non-Breaking but Notable

   List changes that are safe but worth calling out (new exports, additive props, behavioral changes behind new flags, internal refactors that change implementation details).

   ### Risk Assessment

   A brief overall summary: safe to merge, needs attention, or has blockers.

$ARGUMENTS
