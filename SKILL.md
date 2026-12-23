---
name: github-app-gated-merge
description: Run the canonical GitHub App-gated PR verification and personal-lane squash-merge workflow (local quality gate, GitHub App commit-status publication, sequential linear-history PR queue syncing, and verified squash-merge). Use whenever merging PRs in Plupin or any repo where branch protection pins a required status check (such as "Quality Gate") to a custom GitHub App (such as jarpis-bot), when gh pr merge fails with "Required status check ... was not set by the expected GitHub app", or when managing a multi-PR merge queue, worktree cleanup, and Issue-first delivery lifecycle.
allowed-tools: client
---
# GitHub App Gated Merge

Verify pull requests through a repository's local quality gate, publish the required GitHub commit status using the delivery GitHub App, and land squash merges through the personal review lane without bypassing branch protection.

## When to Use

- The user asks to merge one or more PRs into a protected `main` or `dev` branch in Plupin (or another repo using `scripts/report-quality-gate.sh` and `scripts/merge-reviewed-pr.sh`).
- `gh pr merge` fails with `Required status check "Quality Gate" was not set by the expected GitHub app.` even though GitHub Actions passed.
- A multi-PR queue needs sequential rebase/merge syncing, verification, and linear squash-merge promotion into `main`.
- The user asks to audit or clean up git worktrees after landing PRs.

## Prerequisites

- Run `git`, `gh`, `docker`, and `bun` commands in the native macOS environment via `orca-bridge` (persistent Orca REPL), not inside the sandbox.
- Ensure Docker is running (required for the disposable Postgres container in `scripts/quality-gate.sh`).
- Ensure the delivery GitHub App private key exists and is mode `600` (default: `~/.config/plupin-ops/jarpis-bot.pem`, App ID `4583504`, installation `153492850`). Verify token minting without printing the token:

```bash
scripts/gh-app-token.sh >/dev/null && echo "APP_TOKEN_OK"
```

- Ensure `gh` CLI is authenticated as the personal owner account (`himanusia`) for the merge lane (`scripts/merge-reviewed-pr.sh` refuses non-personal identities).

## Steps

### 1. Preflight the PR Queue

1. Fetch and prune remotes (`git fetch origin --prune`).
2. List open PRs and inspect each PR's `headRefName`, `headRefOid`, `mergeable`, and body Issue linkage (`Closes #N` or `Refs #N` in the same repository).
3. Verify each PR's local worktree is clean (`git status --short`). If unrelated uncommitted WIP exists, stash it with a descriptive message (`git stash push -m "wip: ..." -- <files>`) before running the gate, because both `report-quality-gate.sh` and `merge-reviewed-pr.sh` fail closed on dirty worktrees.
4. Confirm SpecGate consistency (`specgate verify` and `specgate pending`) before committing any rebase or conflict resolution. Never edit `specs/` directly and never use `git commit --no-verify`.

### 2. Sync Each PR to `origin/main` Before Verification

Because `scripts/merge-reviewed-pr.sh --base main` enforces linear content promotion (`behind_by == 0` and `head_tree == merge_tree`), a PR cannot merge if `main` has moved ahead of its head.

- For clean linear feature branches: rebase onto `origin/main` and push with `git push --force-with-lease`.
- For long-lived branches that already contain merge commits: merge `origin/main` (`git merge --no-commit --no-ff origin/main`), resolve conflicts, renumber colliding SQL migrations if needed, recompile i18n bundles if locale files conflicted, commit as `himanusia <himhimahim1@gmail.com>`, and push normally.

### 3. Run Local Quality Gate and Publish Delivery App Status

From the clean PR worktree whose `HEAD` matches GitHub's PR head SHA, run:

```bash
scripts/report-quality-gate.sh --pr <NUMBER>
```

Why this script instead of GitHub Actions:

- Branch protection pins the required `Quality Gate` status context to the delivery GitHub App (`jarpis-bot[bot]`), not GitHub Actions.
- The script mints an installation token via `scripts/gh-app-token.sh` when `GITHUB_TOKEN`/`GH_TOKEN` are unset, validates same-repo Issue linkage, posts `pending`, runs `scripts/quality-gate.sh` (frozen install, lint, typecheck, unit, contract, i18n, doc links, SDK/CLI checks, disposable Postgres double `db:push` convergence, upgrade rehearsal, integration tests, and build), posts `success` bound to the exact SHA/PR/Issue, and reads back the published status for provenance validation.

### 4. Merge Through the Personal Lane

Immediately after `report-quality-gate.sh` succeeds, run from the same clean worktree:

```bash
scripts/merge-reviewed-pr.sh --pr <NUMBER> --base main
```

This script verifies the `jarpis-bot[bot]` status, checks `required_approving_review_count` dynamically from branch protection, verifies `behind_by == 0`, executes the single-parent squash merge via the personal `himanusia` account, and asserts post-merge tree equality (`head_tree == merge_tree`) plus Issue auto-close.

### 5. Advance Sequential Multi-PR Queues

When landing multiple PRs in one session, land them strictly one by one (smallest/lowest-conflict PRs first, largest PRs last):

1. Land PR 1 via Steps 2-4.
2. Fetch `origin/main` in PR 2's worktree, sync (rebase or merge `origin/main`), and push the new head SHA.
3. Run `scripts/report-quality-gate.sh --pr <PR2>` on the new head SHA.
4. Run `scripts/merge-reviewed-pr.sh --pr <PR2> --base main`.
5. Repeat until the queue is clear.

### 6. Clean Up Merged Worktrees (After User Approval)

1. Cross-check `git worktree list` against both `git merge-base --is-ancestor` and `gh pr list --state merged` (squash merges are not git ancestors, so checking GitHub PR state is mandatory to avoid false negatives).
2. Remove only clean, merged (or explicitly approved closed-PR) worktrees with `git worktree remove <path>` (never `--force` without checking untracked files) and finish with `git worktree prune`.
3. Never delete the primary repo root checkout, active open-PR worktrees, or dirty worktrees without explicit confirmation.

## Gotchas

- **Never weaken branch protection to work around `app_id` mismatch**: If `gh pr merge` says `Required status check "Quality Gate" was not set by the expected GitHub app`, do not change branch protection to GitHub Actions or disable `enforce_admins`. Run `scripts/report-quality-gate.sh --pr <N>` instead.
- **Unset `GITHUB_TOKEN` and `GH_TOKEN` before `report-quality-gate.sh` if needed**: If either env var is set to a personal token, `report-quality-gate.sh` will post the status as the user instead of minting the `jarpis-bot` App token, failing provenance validation.
- **Never print secrets**: Never echo the output of `scripts/gh-app-token.sh` or the contents of `~/.config/plupin-ops/jarpis-bot.pem`.
- **Sequential rebase requirement**: Publishing `Quality Gate` on all PRs in parallel before merging the first one wastes work, because `merge-reviewed-pr.sh --base main` rejects any PR whose head is behind the updated `main` tip.
- **Keep Orca REPL responsive**: Always write multi-step scripts to `/tmp/<step>.sh`, redirect verbose output to `/tmp/out_*.txt`, and invoke `bash /tmp/<step>.sh` with sufficient `timeoutMs` (300000ms+ for full quality-gate runs).
