---
name: autopilot-stack
description: Autopilot-full without the merge. Build and verify the queue with full autonomy, then hand the verified PRs to the operator to land.
---

### Autopilot-stack

Run the Autopilot-full playbook (`playbooks/autopilot-full.md`), but do not merge.

1. **In place of step 5, stop at verified.** Stop when each PR is verified and green at its current head, then hand the PRs to the operator. After the handoff, nobody pushes without the operator's go. Every wake re-reads this file with Autopilot-full, so each wake sees the no-merge rule.
2. **Stack a PR only when it builds on another PR.** This is the one exception to step 3. Base the PR on the other PR's branch in place of trunk, with `gh pr create --base <parent-branch>` per `playbooks/opening-a-pr.md`, and call `link_pull_request` for every layer. In place of step 2's rebase onto trunk, each PR rebases onto its parent PR's branch, and the stack root rebases onto trunk. The root owns every restack. A new head on the lower PR restacks the PRs above it. A PR whose `git patch-id` the restack leaves unchanged keeps its verdict, and CI reruns at its new head. Hand off only after every pending restack has landed and each moved PR is mergeable and green at its new head.

**Reply:** list each PR with its verdict, in place of what merged.
