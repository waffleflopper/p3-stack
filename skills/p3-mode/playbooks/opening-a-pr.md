### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run the **unslop** skill over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines, written with the **open-pr** skill's `## Summary`, `## Evidence` and `## Merge Danger` template, in that order.

Stack follow-ups by base branch with `gh pr create --base <parent-branch>`. Open PRs ready with `gh pr create` without `--draft`, never as a draft. Call `link_pull_request` with the full URL the moment each PR opens, every layer of a stack included. Opening a PR does not start a babysit.
