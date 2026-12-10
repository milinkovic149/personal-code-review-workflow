---
name: create-review-knowledge-base
description: >-
  Build a personal code review knowledge base from the review comments on your
  own merged GitHub pull requests, so AI-assisted reviews stop repeating the
  same mistakes. Use when the knowledge base file does not exist yet, or when
  someone asks to "build my review knowledge base", "learn from my past PR
  reviews" or start a fresh one. Works with one repository or several related
  repositories developed together.
---

# Create personal review knowledge base

## Goal

Turn review comments from **this developer's** past pull requests into a short, local set
of rules, so future AI-assisted reviews catch the mistakes reviewers already pointed out.

## Scope

Personal and local-only. Each developer builds their own file from their own PR history
(`gh ... --author @me`). The file is never committed or pushed.

The workflow works with one repository or with several related repositories that are
developed together (for example a free plugin and its Pro add-on, or a frontend and a
backend repo). One knowledge base file covers all of them and lives only in the
**primary** repository.

## Configuration

Read `.claude/review-workflow.yml` in the primary repository. If it does not exist, create
it with the user before doing anything else:

1. For a single repository, propose defaults from `gh repo view --json nameWithOwner,defaultBranchRef`.
2. Ask whether other repositories are developed together with this one, and where their
   local folders are.
3. Write the file in this shape and show it to the user:

```yaml
version: 1
knowledge_base: docs/ai/personal-review-knowledge-base.md  # path inside the primary repo
base_branch: main                                          # branch PRs are reviewed against
repositories:
  - github: your-org/your-app        # first entry is the primary repository
    path: .                          # local folder, relative to the primary repo
  # - github: your-org/your-app-pro
  #   path: ../your-app-pro
linked_pr_pattern: "[A-Z]+-[0-9]+"   # optional: ticket key in branch names, links PRs across repos
max_prs_per_repo: 50
```

## Read first

1. The project instructions of **every** configured repository: `CLAUDE.md`, `AGENTS.md`,
   `.cursor/rules/`, existing skills and lint or static analysis config. The knowledge base
   must complement these, not restate conventions that are already documented or enforced.
2. The knowledge base file. If it already exists, stop and use
   [[update-review-knowledge-base]] instead. Never overwrite an existing knowledge base.

## Workflow

1. **Collect comments.** For every configured repository, fetch the review comments on
   **this developer's** merged PRs: inline review comments, PR-level review bodies and
   conversation comments.

   ```bash
   gh pr list --repo <owner>/<repo> --author @me --state merged --limit <max_prs_per_repo> --json number
   gh api --paginate repos/<owner>/<repo>/pulls/<number>/comments
   gh api --paginate repos/<owner>/<repo>/pulls/<number>/reviews
   gh api --paginate repos/<owner>/<repo>/issues/<number>/comments
   ```

   Prefer recent, non-trivial PRs and fetch enough of them to get real signal. Do not
   filter by base branch.

   **Reviewers that count:** human reviewers *and* review bots (for example CodeRabbit,
   Copilot, Cursor Bugbot). On many teams bots write most of the comments. Exclude only the
   PR author's own replies.

   **Filtering rules (these are easy to get wrong):**
   - Strip HTML comments (`<!-- ... -->`) from each body. Never use their presence to
     discard a comment: some bots add a hidden fingerprint to every comment.
   - Match bot account names exactly. A substring test can match unrelated reviewers or
     comment text.
   - Discard only known boilerplate, by explicit phrase. Typical examples are "Review
     skipped", "Review limit reached", "Actionable comments posted" summaries and
     "bot is not enabled" notices. Add the phrases you actually see in this project.
   - Before analyzing, print a per-reviewer count of fetched vs. kept comments and confirm
     that every drop is explained by boilerplate alone.
2. **Analyze.** Read every kept comment and identify:
   - recurring mistakes
   - feedback repeated by the same or different reviewers
   - patterns the team expects but has not documented
   - architecture preferences (layering, boundaries, dependency direction)
   - naming and readability issues
3. **Categorize.** Use categories that fit the project's stack, for example: Naming, Code
   quality, Frontend, Backend, Database, Architecture, Performance, Testing, Security.
   Skip categories with no real findings rather than inventing filler rules.
4. **Deduplicate.** Merge comments that express the same underlying rule and keep the
   clearest phrasing.
5. **Convert to rules.** Rewrite each finding as a short, actionable, imperative rule, not
   a paraphrase of the comment. For example: "Read settings through the settings service,
   never straight from the database."
6. **Write the document** at the configured path in the primary repository.
7. **Keep it out of git.** Add the path to `.git/info/exclude` (personal and never shared),
   or to `.gitignore` if the whole team uses this workflow.
8. **Record exact coverage.** Add the coverage manifest below with every PR number whose
   comments were fetched, including PRs that produced no rule. This manifest is the only
   source of truth for [[update-review-knowledge-base]]. Never infer coverage later from
   rule examples or dates.

## Document format

For each rule:

```markdown
### <Category>

- **Rule:** <short actionable statement>
  - **Applies to:** <repo name(s)> | all
  - **Frequency:** seen in N PRs (or "single occurrence")
  - **Example:** <short before/after snippet or quoted comment, only when it clarifies the rule>
```

Merge a rule that holds in several repositories into one entry with a wider
**Applies to**, rather than repeating it per repository.

At the top of the document, before the rules:

````markdown
## Coverage

<!-- Used by update-review-knowledge-base. Keep this exact YAML shape. -->
```yaml
version: 1
github_user: <output of gh api user --jq .login>
repositories:
  <owner>/<repo>:
    processed_prs: [<all fetched PR numbers, ascending>]
```
````

Coverage means "comments fetched and considered", not "produced a rule".

Keep entries terse. An AI reviewer reads this file before every push, so write one rule
per bullet and no essays.

## Rules

- Only include rules grounded in real review comments on **this developer's** PRs. Do not
  add generic best practices that were never flagged.
- Keep every bot finding flagged as a bug or potential issue. Keep bot nitpicks and
  refactor suggestions only when the same issue recurs across PRs.
- Do not duplicate rules that the project instructions or lint and static analysis config
  already enforce. The knowledge base is for *human judgment* feedback.
- If a comment refers to code that no longer exists, still capture the underlying
  principle, phrased so it survives refactors.
- Never commit the knowledge base file.

## Quality gates before done

- [ ] Configuration file exists and lists every related repository
- [ ] Knowledge base created at the configured path, with only categories that have findings
- [ ] PRs from every configured repository were fetched and analyzed
- [ ] Per-reviewer fetched vs. kept counts reviewed; no reviewer silently dropped to zero
- [ ] No duplicate rules within or across categories
- [ ] Every rule traces back to an actual review comment
- [ ] Applies-to and frequency noted for each rule
- [ ] Coverage manifest lists every fetched PR number for every repository
- [ ] Knowledge base excluded from git and not staged
