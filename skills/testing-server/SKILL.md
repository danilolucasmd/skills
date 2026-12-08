---
name: testing-server
description: Start the project's dev server for manual testing in the "server" tab of the current Herdr space, handling a server that is already running and one from another worktree holding the same port. Use when the user says "start the server", "run the server", "spin up the dev server", "restart the server", "lets test this", "lets test X", "start the server on Y", or "next one" while testing, in any session running inside Herdr. The `orchestration` skill also uses it to run a specific PR worktree's server.
---

# Where the server runs

Always in the "server" tab of the target Herdr space. Never in the calling agent's own pane, and never in a different space than the one being tested.

- **Standalone session:** the target space is the caller's own, `$HERDR_WORKSPACE_ID`.
- **Orchestrator:** the target space is the one for the PR the user named. The `orchestration` skill resolves it.

Confirm you are inside Herdr first: `test "${HERDR_ENV:-}" = 1`. If not, say so and stop.

# Procedure

1. **Find the server tab.** Run `herdr tab list --workspace <target>` and pick the tab whose label contains "server".
   - If there is none, create it: `herdr tab create --workspace <target> --cwd <dir> --label server --no-focus`. Read its root pane from `.result.root_pane.pane_id`. Use as `<dir>` the directory the server is started from, under the space's checkout.
   - The tab holds a single shell pane. If it has extra panes, close only those that `herdr pane process-info` shows as idle shells.
2. **Check whether this space's server is already running.** Run `herdr pane process-info --pane <server-pane>`. If its foreground process is anything other than the bare shell, a server is running. Tell the user, then ask with a numbered choice:
   1. Rerun it: `herdr pane send-keys <server-pane> ctrl+c`, wait for the prompt, then start it again.
   2. Leave it running. Report its URL from `herdr pane read` and stop.
3. **Check for another worktree on the same port.** Run `herdr workspace list` and keep the other workspaces with the same `repo_root`. For each one, find its server tab and run `herdr pane process-info` on the server pane. If one is running, name it and ask the user to confirm stopping it before going on. If they confirm, send `ctrl+c` and confirm that pane is back at its prompt. If they decline, stop without starting anything.
4. **Start the server.** Run `herdr pane run <server-pane> "<start command>"`. Use the project's plain start command, from its docs or scripts. Do not add env vars or options taken from shell history, and do not ask about them; the user names any they want.
5. **Wait and report.** Run `herdr pane wait-output <server-pane> --match <ready text> --timeout 600000`, then tell the user it is ready and give the URL in its own code block. If it fails, show the error from `herdr pane read <server-pane> --source recent-unwrapped --lines 60`.
6. **Do not change focus.** The user switches to the space and tab themselves.

# Pitfalls

- In zsh, `"$ws:t1"` is parsed as a history modifier. Write `"${ws}:t1"`.
- `herdr pane run` sends Enter to whatever is in the foreground. Only run it once process-info shows a bare shell.
