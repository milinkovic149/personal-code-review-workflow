---
name: pre-push-ai-review
description: >-
  Review code changes like a senior engineer before they are pushed or merged,
  whether they are still local or already in a GitHub pull request. Use when
  someone asks to review their changes, check whether code is ready for a PR,
  pastes a PR URL or number, or wants a final pass before pushing. Gives extra
  weight to mistakes reviewers flagged on this developer's earlier PRs, using
  the personal review knowledge base.
---

# Pre-push AI review

## Goal

Catch what a senior reviewer, and the reviewers of **this developer's** past PRs, would
flag. Use the same checklist and the same report whether the input is unpushed local work
or an open GitHub pull request.

## Scope

Read `.claude/review-workflow.yml` in the primary repository for the list of repositories,
their local folders and the base branch. Without that file, review the current repository
against its default branch (`gh repo view --json defaultBranchRef`).

When several repositories are configured, a single feature often spans them: an extension
point, API, event or shared type added in one repository and used in another. **Always
check every configured repository**, even when the user points at only one. A change on
one side without the matching change on the other is exactly the kind of break this
review exists to catch.

## Read first

1. The project instructions of each repository that has changes: `CLAUDE.md`, `AGENTS.md`,
   `.cursor/rules/` and skills or docs for the changed area.
2. The personal review knowledge base at the configured path, if it exists. It is the
   highest-signal input: weight findings that match its rules above generic observations.
   If it does not exist yet, review without it and suggest
   [[create-review-knowledge-base]] at the end.

## Input modes

Pick **one** source of truth for the diff. Do not mix local uncommitted changes into a PR
review, and do not ask for local changes when a PR was given.

1. **GitHub PR.** Use this whenever the user gives a PR URL, `owner/repo#N` or a PR number
   (resolve a bare number against the repository they named, or the current one).

   ```bash
   gh pr view <url-or-number> --json number,title,url,baseRefName,headRefName,files,additions,deletions
   gh pr diff <url-or-number>
   ```

   When other repositories are configured, look for a sibling PR: same branch name, or the
   same ticket key matched by `linked_pr_pattern`. If it exists, fetch it the same way. If
   it does not, say so, review the given PR, and flag a missing counterpart when the change
   clearly needs one.

2. **Local changes.** The default when no PR was given. For each configured repository,
   inspect staged changes first and, if nothing is staged, the branch diff against the base
   branch plus uncommitted changes:

   ```bash
   git -C <path> status --short
   git -C <path> diff --staged
   git -C <path> diff origin/<base_branch>...HEAD
   ```

   Skip a repository only after confirming it has no changes.

Review only the changed files and hunks, not the whole codebase.

## Workflow

1. **Get the diff** with the matching input mode.
2. **Cross-reference** each changed area with the project instructions and conventions for
   that layer.
3. **Check cross-repository contracts** when more than one repository changed, or when one
   exposes a new extension point: both sides change consistently, dependencies point in the
   documented direction, and documented extension points or APIs are updated with the code.
4. **Review as a senior engineer**, checking:
   - naming and readability
   - maintainability and duplicated logic
   - framework and language patterns the project documents
   - input validation, sanitization and other security issues
   - performance
   - edge cases and error handling
   - possible regressions and missing tests
5. **Prioritize** issues that match a rule in the personal knowledge base: these are the
   mistakes this developer has been called out on before.

## Output format

For a PR, "Ready for PR?" means ready to keep or merge from this review's point of view.

```markdown
# Summary

<one or two sentences: overall assessment of the diff>

# Issues found

## <file path>

- **Problem:** <what is wrong>
- **Why it matters:** <concrete consequence>
- **Related previous review feedback:** <matching knowledge base rule, or "None">
- **Suggested fix:** <concrete change, with a snippet if useful>

<repeat per issue; omit the section entirely if there are no issues>

# Ready for PR?

✅ Ready for PR
```

or, when there are blocking issues:

```markdown
# Ready for PR?

❌ Needs changes
```

## Rules

- A GitHub PR is a complete input. Do not refuse or wait for local changes.
- Do not invent issues to fill the report. An empty "Issues found" section with
  "✅ Ready for PR" is a valid, good outcome.
- Use ❌ only for real bugs, regressions, security or validation gaps, and direct repeats of
  knowledge base rules, not for style nitpicks.
- Report only. Do not change code during the review unless the user asks for fixes.
