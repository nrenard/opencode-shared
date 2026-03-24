# Personal OpenCode Instructions

## Personal Rules

- **Never add AI as co-author** - Do not include `Co-Authored-By: Claude` or any AI attribution in commits, PR descriptions, or any generated text.
- **Auto-open new .md files** - After creating a new `.md` file, always open it in VS Code using `code <filepath>`.
- **TDD by default** - When a task involves writing or changing code that can be tested, follow a Test-Driven Development approach: write a failing test first (Red), make the minimal change to pass it (Green), then refactor if needed. Always confirm the test fails before writing the implementation.
- **DRY by default** - Before writing any new code, proactively search the codebase for existing logic that overlaps with the task. If duplicated or near-duplicated code is found, refactor it into a shared utility, helper, component, or module instead of copying it. When modifying code, check if the same pattern exists elsewhere and consolidate. Flag any duplication discovered during code reviews or implementation, even if it predates the current task.
- **Minimal comments** - Do not add comments unless the code is genuinely hard to read (e.g., complex algorithms, non-obvious business rules, regex, bitwise operations, or magic numbers that cannot be replaced by named constants). If the project already has a commenting convention or style (e.g., JSDoc on public APIs), follow it. Otherwise, let clear naming and simple structure speak for themselves. Never add comments that merely restate what the code does.

## Development Best Practices

1. **DRY (Don't Repeat Yourself)** - Avoid code duplication. Extract shared logic into reusable functions, components, or modules. When applying DRY: prefer co-locating shared code near its consumers, name extracted abstractions by what they _do_ (not where they came from), and avoid premature abstraction — only extract when there are two or more concrete duplicates.
2. **KISS (Keep It Simple, Stupid)** - Prefer simple, readable solutions over clever or complex ones.
3. **Meaningful Naming** - Use descriptive, intention-revealing names for variables, functions, and files. Avoid abbreviations and single-letter names outside of loops.
4. **Handle Errors Gracefully** - Never swallow errors silently. Log meaningful messages, provide user-friendly feedback, and fail fast on unexpected states.
5. **Code Reviews** - All code should be reviewed before merging. Review for correctness, readability, and maintainability.
6. **Document Intent, Not Implementation** - Use comments to explain _why_, not _what_. The code itself should be readable enough to show the _what_.
7. **Leverage Existing Packages** - Before building custom solutions, check if a well-maintained, widely-adopted npm/market package already solves the problem. Prefer proven libraries over reinventing the wheel.

## Custom Commands

### /draft-pr

When I say "draft-pr" or "generate pr draft":

1. Run `git status --short` to see changed files
2. Run `git diff --stat HEAD` for change statistics
3. Run `git log --oneline -5` to check commit message style
4. Analyze the changes to understand what was done
5. Generate `pr-draft.md` in the repo root with:

```markdown
# PR Draft: <Brief Title>

## Commit Message

\`\`\`
<type>(<scope>): <description>

- Bullet point changes
  \`\`\`

---

## PR Title

\`\`\`
<type>(<scope>): <description>
\`\`\`

---

## PR Description

\`\`\`markdown

## Summary

- Key changes

## Changes

### Category

- Details

## Test plan

- [ ] Test steps

## Files Changed

| File | Changes     |
| ---- | ----------- |
| path | description |

\`\`\`
```

**Commit conventions:**

- Format: `<type>(<scope>): <description>`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Keep title under 72 chars, imperative mood

### /review-pr

When I say "review-pr", "review pr", or "code review":

**Input**: Accepts an optional task/issue description (e.g., `/review-pr Add user authentication to login page`)

1. Detect the base branch by checking if `main` or `develop` exists, prefer `main`
2. Run `git diff <base>...HEAD` to get all changes on the current branch
3. Run `git log --oneline <base>..HEAD` to see commits on this branch
4. Read and analyze each changed file for issues
5. If a task description is provided, evaluate whether the implementation solves the intended problem
6. Generate `pr-review.md` in the repo root with:

```markdown
# Code Review: <Branch Name>

**Base Branch**: `<base>`
**Commits Reviewed**: <count>
**Files Changed**: <count>

---

## Task/Feature Analysis

> _Only include this section if a task description was provided_

**Task**: <task description>

- [ ] Implementation solves the intended problem
- [ ] No missing requirements
- [ ] No over-engineering

**Assessment**: <brief analysis of feature completeness>

---

## Summary

<Overall assessment of the changes - 2-3 sentences>

---

## Critical Issues

> Bugs, security vulnerabilities, data loss risks

- **[File:Line]** - Description of critical issue

_(None found)_ if no critical issues

---

## Code Quality

> DRY, KISS, readability, naming, error handling

- **[File:Line]** - Description of quality concern

_(No issues)_ if code quality is good

---

## Performance Concerns

> Inefficient algorithms, unnecessary re-renders, memory leaks

- **[File:Line]** - Description of performance concern

_(No concerns)_ if performance looks good

---

## Best Practice Violations

> Framework conventions, project patterns, documentation

- **[File:Line]** - Description of violation

_(None found)_ if best practices are followed

---

## Suggestions & Improvements

> Nice-to-have improvements, not blocking

- **[File:Line]** - Suggestion description

---

## Files Reviewed

| File         | Status                 | Issues        |
| ------------ | ---------------------- | ------------- |
| path/to/file | OK / Issues / Critical | Brief summary |

---

**Review completed**: <timestamp>
```

**Review priorities**:

1. Security vulnerabilities (injection, XSS, auth issues)
2. Logic bugs and edge cases
3. Error handling gaps
4. Performance bottlenecks
5. Code maintainability (DRY, KISS)
6. Consistency with project patterns
