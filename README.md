# Personal Code Review Workflow

Three Claude Code skills that turn the review comments on your past pull requests into a
personal knowledge base, then use it to review your changes before you push, so the same
feedback stops coming back.

## How it works

1. **create-review-knowledge-base** reads the review comments on your merged PRs with the
   GitHub CLI, from human reviewers and from bots such as CodeRabbit, Copilot and Cursor
   Bugbot. It turns them into short, deduplicated rules grouped by category.
2. **update-review-knowledge-base** adds only the PRs merged since the last run, tracked in
   an exact coverage manifest, and merges new feedback without duplicate rules.
3. **pre-push-ai-review** reviews your local changes or an open GitHub PR like a senior
   engineer, flags repeat mistakes first and ends with a clear "Ready for PR?" verdict.

It works with one repository or with several related repositories developed together, for
example a free plugin and its Pro add-on, or a frontend and a backend.

## Requirements

- [Claude Code](https://claude.com/claude-code) (the skills use the standard `SKILL.md` format)
- [GitHub CLI](https://cli.github.com/), logged in with `gh auth login`
- git

## Install

Copy the three folders from `skills/` into one of these:

- `.claude/skills/` in your project, to share them with your team
- `~/.claude/skills/`, to use them in all your projects

Optionally copy `review-workflow.example.yml` to `.claude/review-workflow.yml` in your
primary repository and fill it in. If you skip this, the first skill asks you for the
details and creates the file.

## Use

Ask Claude Code in plain language:

- "Build my review knowledge base"
- "Update my review knowledge base"
- "Review my changes before I push"
- "Review PR #123"

## Privacy

The knowledge base is personal. Each developer builds it from their own PRs, and it stays
on their machine, excluded from git. The skills only read comments that GitHub already
shows on your pull requests.

## Background

Originally built for a team developing a commercial WordPress plugin with separate free and
Pro repositories, where three developers used it to check their code before pushing.
