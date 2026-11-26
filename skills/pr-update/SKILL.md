---
name: pr-update
description: Bring a single pull request up to date with main by merging `origin/main` into its branch, never rebasing. Use when the user says "update the PR", "update the PR with main", "update this branch", "merge main into the PR", "sync the PR with main", "rebase the PR", or "rebase on main" about one PR or branch. For a branch that is part of a stack, use `stacked-prs` instead.
---

# Principles

- **Merge, never rebase.** Update with `git merge origin/main` and push with a plain `git push`, so commit hashes stay intact and reviewers keep their place. This holds even when the user says "rebase": for a PR, that phrase means update it, and the update is a merge.
- **No force pushes.**
- The request is the explicit git authorization the global git rule requires. It covers the fetch, the merge, conflict resolution, the merge commit, and the push below, and nothing else.

# Procedure

1. Check the branch is not part of a stack: its PR's base (`gh pr view --json baseRefName`) is `main`, and no open PR uses this branch as its base (`gh pr list --base <branch>`). If either check fails, switch to the `stacked-prs` skill.
2. If the working tree has uncommitted changes, stop and tell the user. Do not stash or commit them.
3. Run `git fetch origin`, then `git pull --ff-only` so the local branch matches its remote.
4. Run `git merge origin/main`. Keep the default merge commit message and add no trailers.
5. If the branch has no commits of its own, the merge is a fast-forward. That is fine.
6. Push with `git push`. If the branch has no upstream yet and no PR, ask before pushing, because that publishes a new branch.
7. Run a typecheck for the areas the PR touches.
8. Report the old and new tips, and whether the merge was a fast-forward.

# Conflicts

- Resolve them by keeping both sides' behavior, unless one clearly supersedes the other.
- Show the user what you resolved before you commit the merge.
- If a conflict is not clear-cut, stop and ask rather than guess.
