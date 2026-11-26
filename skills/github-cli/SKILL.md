---
name: github-cli
description: Do anything that lives on GitHub through the `gh` CLI. Use when the user asks to list pull requests, file or read an issue, check CI or a failing check run, look at a PR's diff or status, merge, tag or cut a release. Opening a PR is the `pr-create` skill, updating one with main is `pr-update`, and stacks are `stacked-prs`. `gh` is installed and already authenticated on the user's machines, so never send them to the web UI and never ask them to paste a token.
---

# GitHub through `gh`

Everything that touches GitHub goes through `gh`. It is installed and authenticated on every machine the user works on.

Never tell the user to open a browser, click "New pull request", or copy a URL into the GitHub web UI. Never run `gh auth login`, and never ask for a token: if a command reports missing auth, say so and stop, because the fix is theirs.

Prefer a real subcommand over `gh api`. Reach for `gh api` only when no subcommand covers the request.

## Authorization

The global git rule stands: no git operation unless the user asked for it in that request.

What a request to open or update a PR authorizes is set in `pr-create` and `pr-update`. Nothing here extends it: merging, closing, deleting branches, or editing anything else on the repo is a separate ask, every time.

Never post, reply to, resolve, or react to a comment on GitHub unless the user asked for that specific comment or thread. Permission covers only the comments it names: being allowed to answer a bot such as Greptile is not permission to answer a person's review in the same PR, and fixing what a comment asked for is not a request to reply to it. When a reply would help, draft it in the chat and let the user decide.

## Pull requests

Opening a PR, including its title and body, is the `pr-create` skill. Bringing one up to date with main is `pr-update`. Load those rather than running `gh pr create` or merging from here.

## Stacked PRs

Each PR in a stack targets the branch below it, not the default branch. Only the bottom one targets the default branch. Push every branch before creating any of them, so each `--base` already exists on the remote. Create each one the way `pr-create` does, as a draft.

Say in each body which PR it sits on, so a reviewer landing on the fifth one knows what came before.

After creating them, verify the chain reads the way you intended:

```sh
gh pr list --state open --json number,title,baseRefName,headRefName
```

`stacked-prs` is the skill for updating a chain that already exists.

## Reading state

Use `--json` with `-q` for anything you are going to act on, and plain output only for something the user reads.

```sh
gh pr checks <number>
gh run list --branch <branch> --limit 5
gh run view <run-id> --log-failed
```

`--log-failed` is the one worth remembering: it prints only the failing step's log instead of the whole run.

## Reporting back

Give the user the URL. That is what they asked for, and a PR number alone makes them go look it up.
