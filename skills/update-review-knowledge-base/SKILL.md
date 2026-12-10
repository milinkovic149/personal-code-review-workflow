---
name: update-review-knowledge-base
description: >-
  Update an existing personal code review knowledge base with review comments
  from pull requests merged since it was last built. Use when new PRs have been
  reviewed, or when someone asks to "update my review knowledge base" or
  "add my latest PR reviews". Fetches only PRs that are not processed yet and
  merges new feedback without duplicating or losing existing rules.
---

# Update personal review knowledge base

## Goal

Keep the personal review knowledge base current as new reviews land on **this
developer's** PRs, without losing earlier signal or letting the document grow into noise.

## Scope

Personal and local-only. Each developer maintains their own file from their own PR history
(`gh ... --author @me`). The file is never committed or pushed. One file in the primary
repository covers every repository listed in `.claude/review-workflow.yml`.

## Read first

1. `.claude/review-workflow.yml` in the primary repository, for the repositories and the
   knowledge base path.
2. The knowledge base file. If it does not exist, use [[create-review-knowledge-base]]
   instead: there is nothing to update.
3. The `## Coverage` YAML manifest in that file. It must contain `processed_prs` for every
   configured repository. If the manifest is missing or malformed, stop. Do not guess
   coverage from dates, rule examples, headings or commit history: ask the user to rebuild
   the knowledge base or repair the manifest first. If the configuration lists a
   repository the manifest does not have yet, treat its `processed_prs` as empty.

## Workflow

1. **Read coverage.** Parse every `processed_prs` array into a set. Check that
   `github_user` equals `gh api user --jq .login`, and stop on a mismatch, so one developer
   never updates another developer's file.
2. **List merged PR numbers only**, for every configured repository:

   ```bash
   gh pr list --repo <owner>/<repo> --author @me --state merged --limit 1000 --json number --jq '.[].number'
   ```

   Do not filter by base branch.
3. **Compute the exact delta before fetching any comments:**

   ```text
   new_prs = merged_pr_numbers - processed_prs
   ```

   Print the `processed_prs` count and the sorted `new_prs` list for each repository. If
   every `new_prs` set is empty, report "knowledge base is up to date" and stop, without
   calling any per-PR endpoint or changing the document.
4. **Fetch comments only for `new_prs`**, and for no other PR:

   ```bash
   gh api --paginate repos/<owner>/<repo>/pulls/<number>/comments
   gh api --paginate repos/<owner>/<repo>/pulls/<number>/reviews
   gh api --paginate repos/<owner>/<repo>/issues/<number>/comments
   ```

   Include review bots (for example CodeRabbit, Copilot, Cursor Bugbot) alongside human
   reviewers and exclude only the PR author's own replies. Strip HTML comments from bodies
   instead of treating them as noise, and drop only known boilerplate by explicit phrase,
   the same way [[create-review-knowledge-base]] does.
5. **Read the existing rules** in full, then compare every kept new comment against them.
6. **Merge, don't duplicate:**
   - A new comment restates an existing rule: increase that rule's frequency and do not add
     a second entry. If it comes from a repository the rule did not cover yet, widen its
     **Applies to**.
   - A new comment sharpens an existing rule: update the wording in place, keep the
     frequency, and replace the example only if the new one is clearer.
   - A new comment is genuinely new: add it under the right category, in the same format
     as the rest of the document.
7. **Advance coverage last.** Only after every comment of a new PR was fetched and analyzed,
   add that PR number to its `processed_prs` array, sorted and deduplicated. A PR that
   produced no rule still counts as processed. Never add a PR whose fetch or analysis
   failed, so the next run retries it.
8. **Keep it clean.** If a category grows long, tighten the wording rather than adding
   entries. The document should stay easy to scan.

## Rules

- Only add information grounded in real feedback on **this developer's** PRs. Never insert
  generic programming advice, even if it is true.
- Keep existing rules. Do not remove or weaken a rule just because nobody flagged it again.
- Do not restructure categories or reformat unrelated entries during an update. Keep the
  diff focused on what changed.
- Never commit the knowledge base file.

## Quality gates before done

- [ ] Every configured repository checked for newly merged PRs
- [ ] Per-PR endpoints called only for `merged_pr_numbers - processed_prs`
- [ ] An up-to-date run made zero per-PR calls and zero document changes
- [ ] Successfully processed PR numbers added to coverage; failed ones left out
- [ ] No duplicate rules introduced
- [ ] Frequencies and applies-to updated for recurring issues
- [ ] Existing rules intact unless superseded by clearer new feedback
- [ ] Every new rule traces back to an actual new review comment
- [ ] Knowledge base still excluded from git and not staged
