---
name: orchestration
description: Split one batch of work into several PRs and run each in its own Herdr worktree space with its own coding agent, while this session stays the orchestrator. Use when the user says "orchestrate these", "make a worktree for each one", "one PR per task", "each in its own branch and PR", "spin up a session for each", "fan these out", "add a worktree in herdr for each", or lists several tasks and asks for a separate branch, worktree, or agent per task. Also use when they come back to the orchestrator session to ask how the PR sessions are doing, or to send an update to one of them. Also use when they say "lets test X", "start the server on Y", or "next one" to move testing between the PR worktrees; the server itself is run through the `testing-server` skill.
---

# Roles

- **Orchestrator.** This session. It plans the whole batch, creates the spaces, briefs each agent, relays updates, and reports status. It does not write the tasks' code itself.
- **PR session.** One coding agent per branch, inside its own worktree space. It implements its task and leaves the changes unstaged. The user reviews the work there.

The user asks the orchestrator for anything that spans the batch. Anything specific to one PR (commit, push, open the PR, update its description, address comments) the user asks for in that PR's own session, not here. If such a request lands in the orchestrator anyway, tell the user which session owns it and offer to relay it.

# Before creating anything

1. Confirm the orchestrator is inside Herdr: `test "${HERDR_ENV:-}" = 1`. If not, say so and stop.
2. Plan the batch: one entry per PR, each with a goal, the files it touches, and how to verify it. Read the code enough to make each brief concrete.
3. Decide dependencies. Branch every task from the default branch unless it truly needs another task's code. When a change lives in shared code that other tasks call, the others usually do not need it to build, so they can stay independent. Only when one task needs another's code does it become a stack, and the whole stack shares one worktree and one session.
4. Ask the user about anything unclear before creating spaces. Creating them is cheap; rebriefing five agents is not.

# Creating the spaces

Run every command from the orchestrator's own checkout, so the new workspaces are linked to the same repo and show up as children of the current space.

1. `git fetch origin <default-branch>`.
2. For each PR (or each stack), create the worktree workspace. `--workspace` and `--cwd` are mutually exclusive, so pass only `--workspace`:

   ```sh
   herdr worktree create --workspace "$HERDR_WORKSPACE_ID" --branch <branch> --base origin/<default-branch> --path <worktree-root>/<branch-slug> --no-focus
   ```

   Keep `--path` alongside the user's existing worktrees (`herdr worktree list` shows where they live). Read the new workspace ID and root pane ID from the JSON response.
3. Inspect the layout before adding panes: `herdr pane list --workspace <id>` and `herdr pane layout --pane <root-pane>`. The user's worktree template may already open an editor and start an agent. If it did, use that agent; do not split in a second one. Only build the layout yourself, matching the orchestrator's own tab, when the template did not.
4. Name each PR's agent after its branch or ticket so it can be targeted: `herdr agent rename <pane-id> <name>`.
5. Run `herdr workspace list` and confirm every new workspace shows the same `repo_root` as the orchestrator.

## Shell pitfalls

- Never name a loop variable `path` in zsh. It is tied to `PATH` and wipes out every command after it.
- Tab and pane IDs look like `w2H:t1`. Inside a double-quoted string, `$ws:t1` is parsed as a zsh modifier, so write `"${ws}:t1"`.
- Read IDs from the JSON responses rather than predicting them.

# Briefing each session

Send each brief as soon as its space is ready: `herdr agent prompt <name> "<brief>"`. Every brief contains:

- The task's goal, its tracker ticket if there is one, and the design links.
- A pointer to the full plan file, with an instruction to implement only its own section.
- Any gating or constraints shared across the batch.
- Which sibling PRs exist in parallel and what not to duplicate from them.
- How to verify: typecheck, lint, the relevant tests.
- **Leave every change unstaged. No `git add`, commit, push, or PR.** The user reviews in that space and asks for git work there later.
- When done, reply with a short summary, the verification results, and any open questions.

# While the sessions work

- Check progress with `herdr agent list` and `herdr agent read <name> --source recent-unwrapped --lines 60`. Report status in a table, one row per PR.
- When the user gives an update for one PR (new copy, a design decision), send it with `herdr agent prompt <name> "..."`. A prompt sent while the agent is working is queued and applied when it reaches it. Say so.
- A session in `blocked` state is waiting on an approval or a question. Show the user what it is asking; do not answer it on their behalf.
- Do not close panes, tabs, or workspaces you did not create.

# Testing one PR at a time

The user tests the PRs one by one and moves between them: "lets test X", "start the server on Y", "next one". They can ask either here in the orchestrator or in that PR's own session.

- **In the orchestrator:** resolve X to its worktree space by branch, ticket, or task name, asking if it is ambiguous. Then follow the `testing-server` skill with that space as the target.
- **In a PR session:** the session follows `testing-server` with its own space as the target.

`testing-server` handles the server tab, a server that is already running, and another worktree's server on the same port.

# Outward-facing actions

Closing an old PR, linking tickets, or anything else visible to other people waits for the user's explicit go-ahead in the orchestrator, even when it is part of the plan.
