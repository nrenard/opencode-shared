---
description: Review staged changes, commit, push, and generate PR draft
model: github-copilot/claude-sonnet-4.6
---

Follow these steps in order:

0. **Check current branch** — Run `git branch --show-current` to determine the current branch. If the branch is `main`, `master`, or `develop`, do NOT proceed with commit/push. Instead:

   - Analyze the staged changes to understand what they do.
   - Ask the user for the ticket number (e.g. XDDD-3152).
   - Suggest 3-5 branch names using the convention `<type>-<TICKET>` where type is one of: `feature`, `bugfix`, `hotfix`, `release`, `chore`. Examples: `feature-XDDD-3152`, `bugfix-XDDD-3152`, `chore-XDDD-3152`. Pick the type based on the nature of the staged changes.
   - Ask the user to pick one or type their own.
   - Create and switch to the chosen branch (`git checkout -b <branch>`), then continue with the steps below.

1. **Review staged changes** — Run `git diff --cached` and `git status --short` to review all staged changes. Analyze the changes for correctness, potential issues, and summarize what they do.

2. **Commit** — Based on the staged changes, create a commit using the conventional commit format: `<type>(<scope>): <description>`. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`. Keep the title under 72 chars, imperative mood. If there are no staged changes, stop and inform me.

3. **Push** — Push the commit to the remote branch. If no upstream is set, push with `-u origin <current-branch>`.

4. **Generate PR draft** — Create a `pr-draft.md` file in the repo root using the template below. Adapt each section to accurately reflect the actual staged changes. Use the example structure and tone as a guide but fill in real content based on the diff.

```markdown
# PR Draft: <Brief Title>

## Summary

This PR addresses <TICKET-ID if available> by <concise description of what this PR does and why>.

<1-2 sentences of additional context: what was broken or missing, and how this change fixes or improves it.>

## Changes Made

For each logical change, write a line in this format:

**<type>(<scope>): <short description>** — <detailed explanation of what changed and why.>

Examples:

- **fix(footer): replace margin-left with margin-inline-start on social media link spacing** — In GlobalFooterXdV1.scss, the > li + li rule inside .xd-global-footer-social now uses margin-inline-start: 1.5em instead of margin-left: 1.5em. This ensures the gap between social media icons appears on the correct side in both LTR and RTL layouts.
- **feat(dev-server): add footer RTL test page** — New dev-server/footer-rtl-test.html page that renders two footer instances: one in LTR (English) and one in RTL (Arabic), with a toggle button to switch the RTL footer to LTR for comparison.
- **chore(dev-server): add RTL test page link to index** — Added a link to the new footer-rtl-test.html in the dev-server index page for easy access during development.

## Steps to Test

1. <Step-by-step instructions to verify the changes locally.>
2. <Include specific pages to visit, actions to perform, and expected outcomes.>
3. <Include regression checks where relevant.>

## Screenshots (if applicable)

**Before:**

**After:**

## Review Process Checklist

- [ ] Review the ticket to understand the acceptance criteria.
- [ ] Verify that the pull request (PR) meets the definition of done and is ready for review.
- [ ] Check if unit tests are included and passing.
- [ ] Initially, go through the entire PR without making comments to grasp the scope of changes and avoid commenting without full context.
- [ ] Run the code locally, as it is a critical step that is almost always necessary.
- [ ] Test the code against the acceptance criteria. Is the component functioning as expected? Are there any obvious defects? If defects are found, mark the PR as "changes required" and communicate the issues to the submitter through PR comments or tasks.
- [ ] Review the code line by line and provide feedback on code that could be simplified, is duplicated or could be placed in a better location for sharing, etc.
- [ ] Comment on any unclear or undocumented code.
- [ ] Ensure that no new build warnings or errors are introduced.
- [ ] Verify that appropriate log levels (debug, info, warn, error) are set for logs.
- [ ] Remember that the person approving the PR shares equal responsibility for accepting the code into the develop branch. Rushing or bypassing this process is not acceptable.
- [ ] A standard feature code review should typically take several hours, at a minimum, if the process is correctly followed.
```

5. **Create PR and share URL** — Detect the hosting platform from `git remote -v`. If GitHub, use `gh pr create` to open a draft PR. If Bitbucket or another platform, construct the PR URL manually (e.g. `https://bitbucket.org/<workspace>/<repo>/pull-requests/new?source=<branch>&dest=<base-branch>`). Use the PR title from the commit message and the contents of `pr-draft.md` as the PR body. At the end, display the PR URL so I can open it directly.

$ARGUMENTS
