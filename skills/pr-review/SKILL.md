---
name: pr-review
description: Review someone else's GitHub pull request with the user: find real bugs, important risks, and nits, verify each one against the code, then walk through them together and draft review comments in the user's voice. Use when the user says "review this PR", "/pr-review", "help me review PR 123", "go through this PR with me", "what should I comment on this PR", "is this PR ready to approve", "check this PR for bugs", or pastes a pull request URL and asks for a review. For replying to comments left on the user's own PR, use `pr-comments-review`.
---

# Reviewing a pull request with the user

The user is the reviewer. You do the reading, find what is worth saying, prove each point against the code, and help them decide what to post. The goal is a short list of comments that are true, matter, and are phrased the way a good colleague would phrase them. Ten verified findings beat forty plausible ones: a false positive costs the author time and costs the user credibility.

Read only. Never edit files, check out the branch in the user's worktree, or post, approve, request changes, react, or resolve anything on GitHub unless the user asks for that specific action.

## 1. Load the context

Resolve the PR from a number, URL, or the current branch, then gather everything before judging anything:

```sh
gh pr view <n> --json number,title,body,author,baseRefName,headRefName,headRefOid,files,commits,labels,isDraft,reviewDecision
gh pr diff <n>
gh pr checks <n>
gh api "repos/{owner}/{repo}/pulls/<n>/comments?per_page=100"
gh api "repos/{owner}/{repo}/issues/<n>/comments?per_page=100"
```

- Read the description and any linked ticket to learn the intent. A review that does not know what the PR is for can only find typos.
- Read existing review threads, from humans and bots. Do not raise what is already raised; note what was answered and whether the answer holds up.
- If the PR is part of a stack, identify the PRs below and above it. Something missing here may land in the next PR; check before flagging it.
- Read the repo's agent and contributor docs (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, and any in the changed directories). Their rules are review criteria, and violating one is a legitimate finding when you can quote the rule.
- To read the PR's code beyond the diff without touching the user's checkout, use `gh api "repos/{owner}/{repo}/contents/<path>?ref=<headRefOid>" -H "Accept: application/vnd.github.raw"`, or a temporary worktree at `headRefOid` that you remove afterwards.

Give the user one line before you go further: what the PR does, its size, CI status, and whether it is too large to review well in one pass (roughly over 500 changed lines of non-generated code). For a large PR, ask whether to review all of it or a part.

## 2. Hunt

Review the diff in the context of the code around it: callers of changed functions, the types they consume, the tests that cover them, and similar code elsewhere. Most real bugs live in the interaction between the diff and code the diff does not show.

For a large PR, split the passes across parallel subagents (one per lens below, or per area of the codebase), each given the diff, the intent, and the repo rules, and each told to return findings with `file:line`, a concrete failure scenario, and evidence. Otherwise do the passes yourself.

Look through these lenses, in this order of importance:

1. **Correctness.** Logic errors, off-by-one, wrong conditions, inverted booleans, unhandled null or empty states, wrong defaults. Walk through concrete scenarios with unusual data: an entity mid-transition, a pending value alongside an older active one, an empty list, a list longer than the page size, a missing optional field.
2. **Failure and concurrency.** What happens when a call fails, times out, or half succeeds. Retries and double submits that create duplicates. Races between reads and writes, stale caches after a mutation, errors swallowed or turned into misleading empty states.
3. **Contracts and compatibility.** Changed signatures, schemas, API shapes, or stored formats that break existing callers, clients, or data. Optional parameters that should be required, casts or non-null assertions that hide a real type mismatch, exported values whose names promise something they do not do.
4. **Security and privacy.** Missing authorization or scoping checks, unvalidated input reaching queries or markup, secrets in client code or logs, sensitive data shown or logged without masking.
5. **Tests as evidence.** Does a test exercise the new behavior, and would it fail if the behavior broke? Tests that assert on mocks rather than outcomes, assertions that would pass with the bug reintroduced, async assertions that are never awaited, untested branches the PR description claims work.
6. **Rollout.** Behavior that should be behind a flag and is not, a flag-off path that changed anyway, migrations that cannot be rolled back, missing release validation or monitoring for a risky change.
7. **Design and reuse.** A new helper that duplicates an existing one, logic in the wrong layer, a parameter always passed the same value, an abstraction that a simpler shape would replace. Flag only when the better option is concrete.
8. **Readability and nits.** Misleading names, dead code, leftover debugging, comments that restate code, inconsistency with the file's own patterns. Skip anything a linter or formatter in the repo already enforces.

For each candidate, record: `file:line`, the claim, a concrete trigger (input or state, then the wrong outcome), and the evidence.

## 3. Verify, then rank

Challenge every candidate before keeping it. Assume it is wrong and try to prove that:

- Reread the code at the PR's head, not your memory of the diff. Check callers, guards upstream, framework behavior, and types that may already rule the scenario out.
- Confirm it is introduced or made worse by this PR. A problem on lines the PR did not touch is pre-existing: keep it only if it is serious, and label it as such.
- Confirm it is not already raised in a thread, already handled in a stacked PR, or explicitly out of scope in the description.
- Where cheap, prove it: run the relevant test in a temporary worktree, or search for the call site that triggers it.

Then assign each survivor one severity:

- **Blocking**: a bug, data loss, security hole, broken contract, or a user path that fails. Must change before merge.
- **Important**: a real risk or gap that should be addressed, such as a missing test for the core behavior, unhandled failure, or misleading name in an exported API. Reasonable people could merge with a follow-up.
- **Nit**: optional polish. Keep at most a handful, and only ones the user would actually bother saying.
- **Question**: something you could not settle from the code, where the author knows the answer (intent, an assumption about another system, product behavior). Phrase it as a genuine question.

Drop anything that is speculative, stylistic preference with no repo rule behind it, or that you could not tie to a concrete scenario.

## 4. Report

Lead with a one-line verdict: **approve**, **approve with comments**, or **request changes**, and why in a clause. Then the findings, most severe first:

```
### Blocking (n)
1. `path/to/file.ts:42`: <claim>. <trigger: when X, Y happens instead of Z>.

### Important (n)
### Nits (n)
### Questions (n)
```

Omit empty sections. If nothing survived verification, say so plainly; a clean review is a valid outcome. End with anything you could not check (files skipped, tests you could not run, a stacked PR you did not read).

## 5. Walk through it together

Then go finding by finding, starting with the most severe. For each, show the finding and a draft comment, and wait for the user to keep, edit, drop, or discuss it. If they push back, recheck the code before conceding or holding your position; agree because the code says so, not because they said so.

Draft comments the way a thoughtful reviewer writes them:

- Short: one to three sentences, pointed at the exact line.
- Ask when unsure ("What happens here if `items` is empty?"), state when certain ("This throws when `user` is null, which the query allows.").
- Give the concrete scenario, and a suggestion only when it is not obvious. Use a GitHub `suggestion` block for small, exact fixes.
- Prefix nits with `nit:` and keep them clearly optional.
- No praise padding, no restating what the code does, no lecturing, and no sentence dashes.

## 6. Post, only when asked

When the user says to post, confirm what goes where, then post the approved comments as a single pending review so the author gets one notification:

```sh
gh api "repos/{owner}/{repo}/pulls/<n>/reviews" -X POST --input review.json
```

with `commit_id` set to `headRefOid`, each comment carrying `path`, `line`, `side: "RIGHT"`, and `body`, and `event` set to whatever the user chose (`COMMENT`, `APPROVE`, or `REQUEST_CHANGES`). Leave out `event` to create a pending review the user submits themselves from GitHub. If the user did not choose, ask. Read the review back after posting and give the user its URL.
