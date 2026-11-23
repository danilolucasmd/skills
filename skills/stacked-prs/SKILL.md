---
name: stacked-prs
description: Work a stacked-PR chain with cascading merges instead of rebases: update the branches above the current one, sync the stack with main, land the stack, or split one branch into a stack. Use when the user says "rebase the stack", "update the stack", "sync the stack", "merge main into the stack", "propagate this fix up the stack", "land the stack", or "merge the stack", or asks to restack or update the branches sitting on top of the current branch. Also use when they ask to split or break up a branch or PR into several branches or PRs, or to turn one PR into a stack.
---

# Principles

- **Merge, never rebase.** Stacks are kept in sync with `git merge` and pushed with a plain `git push`, so commit hashes and dates stay intact and reviewers never lose their place. This holds even when the user says "rebase the stack": that phrase means update the stack, and the update is done by merging.
- **Cascade strictly bottom up.** Each branch only ever merges its direct parent: `main` into the base, the base into `-2`, `-2` into `-3`. Never merge `main` into a branch above the base, because that drags the lower branches' changes into the upper PR's diff.
- **No force pushes**, except when splitting a branch (see below).

# Updating a stack

When the user asks to update the stack, they have **already committed and pushed** the branch they are on. The ask is about the branches *above* it.

This request is the explicit git authorization the global git rule requires, and it covers the checkouts, merges, and pushes below. It does not extend to anything else.

## Procedure

1. Run `git fetch` and work out the chain from the current branch to the top, using each PR's base (`gh pr view <branch> --json baseRefName`).
2. If the user asked to sync with `main`, start at the base branch: merge `origin/main` into it and push.
3. For each branch above, in order from the bottom up: check it out, fast-forward it to its remote with `git pull --ff-only`, merge its parent, and `git push`.
4. Leave the working tree checked out on the **last** branch of the stack, which is where the user tests.
5. Report the old and new tips.

If the user asks for this while on the base branch of the stack, update and push **every** branch above it, all the way up the chain.

## Checks and conflicts

- Do not re-verify the current branch or re-run its checks. The user has already handled it.
- Run a typecheck on each updated branch.
- Resolve conflicts by keeping both sides' behavior, unless one clearly supersedes the other.
- If the same conflict comes back at several layers, suggest enabling `rerere` (`git config rerere.enabled true`). Do not set it without asking.

# Landing a stack

Merging PRs into `main` is outward-facing. Do it only when the user explicitly asks to land or merge the stack, and confirm which option they want if they did not say.

Before merging anything, check that the repo allows merge commits (`gh api repos/{owner}/{repo} --jq .allow_merge_commit`). This workflow assumes every PR lands with a merge commit. A squash or rebase merge rewrites the hashes on `main`, and every PR above it will then conflict with its own already-merged changes. If merge commits are disabled, stop and tell the user.

## All at once

Merge the top PR into `main` with `gh pr merge <top> --merge`, after retargeting it to `main` if needed. Its branch already contains every lower branch, so the whole stack lands in one merge. Then check the lower PRs: any that GitHub did not mark as merged should be closed, with a comment pointing at the top PR.

## One at a time, bottom up

1. Merge the base PR into `main` with `gh pr merge <base> --merge`.
2. Retarget the next PR to `main` (`gh pr edit <next> --base main`).
3. If it conflicts with `main`, merge `origin/main` into that branch, push, and wait for checks.
4. Merge it with `--merge`, and repeat up the stack.

# Splitting a branch into a stack

When the user asks to split a branch or PR into several, the branch they are **currently on** becomes the bottom of the stack. It keeps its name and its PR points at `main`. Every branch above it is named after that base branch with a number appended, counting up from 2:

```
ddias/abc-123-slug     ->  main
ddias/abc-123-slug-2   ->  ddias/abc-123-slug
ddias/abc-123-slug-3   ->  ddias/abc-123-slug-2
```

Never rename the base branch, and never create a `-1`. The suffix rule holds even when the base name already ends in a digit: `ddias/abc-123-slug2` becomes `ddias/abc-123-slug2-2`.

## Procedure

1. Read the full diff of the current branch against `main`, plus its commits, so the split is based on what actually changed.
2. Propose the split before touching anything: how many branches, what goes in each, in what order. Each one has to build and pass its own checks without the branches above it. Wait for the user to agree.
3. Reset the base branch to hold only the first chunk, then build each branch above it from its parent, in order.
4. Open or retarget each PR against its parent, bottom up. The base PR points at `main`.
5. Leave the working tree on the top branch of the stack.

Splitting rewrites the base branch, so a PR already open on it needs a `--force-with-lease` push. This is the one force push the skill allows, and it is covered by the same authorization as the split itself. Anything beyond the branches and PRs in the stack is not. Once the stack exists, every later update goes through merges as above.
