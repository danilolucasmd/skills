---
name: grill-me
description: Quiz the user, one question at a time, on what a branch or pull request actually changes, so they can defend it in review. Use when the user says "grill me", "/grill-me", "quiz me on this PR", "quiz me on this branch", "test me on what changed", "do I understand this PR", "prep me for review", "ask me what a reviewer would ask", or "make sure I know this code before I ship it". Accepts a PR number or URL, a branch name, or nothing (the current branch).
---

# Grill me on a branch or PR

The user wants to prove to themselves that they understand a change well enough to own it in review: what it does, why it is built that way, and where it breaks. Often the code was written with an agent's help, so the risk is a confident author who cannot answer the first hard question. Act as the sharpest reviewer they will face. Ask, wait, grade, follow up. Never lecture first.

## Load the change

Resolve the target, then read all of it before asking anything:

- A PR number or URL: `gh pr view <n> --json title,body,baseRefName,headRefName,files,commits` and `gh pr diff <n>`. Also read existing review threads (`gh api "repos/{owner}/{repo}/pulls/<n>/comments?per_page=100"`) so you do not ask what a reviewer already settled, and so you can ask about how they were settled.
- A branch, or nothing: diff against the merge base, `git diff "$(git merge-base origin/main HEAD)"...HEAD` plus `git log --oneline origin/main..HEAD`. Include uncommitted changes if there are any, and say so.
- If the PR is part of a stack, find what sits below and above it. Scope questions ("is this in this PR or the next one?") are fair game.

Then read beyond the diff: the callers of every changed function, the types it consumes, the tests that cover it, and anything with the same name or shape elsewhere in the codebase. The best questions come from code the diff does not show. If a question can be answered by reading the code, read it yourself instead of asking; ask only what tests the user's understanding.

Read only. Do not edit, run git operations beyond inspection, or post anything to GitHub.

## Build the question bank

Draft privately 10 to 20 questions grounded in specific lines, then ask them in order of review risk, hardest consequences first. Every question names a file, function, value, or scenario from this change. "What does this PR do?" is allowed once, as the opener; everything after it must be concrete.

Draw from these angles, the ones real reviewers raise most often. Skip any that do not apply.

1. **Intent and scope.** What problem does this solve, and for whom? What is deliberately left out, and where does that land (a follow-up, the next PR in the stack, never)? Does the PR description claim anything the diff does not do?
2. **State and edge cases.** Walk through a concrete scenario where data is in an unusual state: an entity mid-transition, a value pending approval while an older one is still active, an empty or null response, a list of one, a list longer than the page size. What does the code return, and is that what the user should see?
3. **Design alternatives.** Why this shape and not the obvious alternative (one query vs several, a prop vs a hook, a function parameter that is always passed the same value, a new helper vs an existing one)? A good answer names the constraint that forced it.
4. **Contracts and types.** Why is this parameter optional, nullable, or required? Can it ever be called without it? Where is a cast or non-null assertion, and what would make it wrong? What does a consumer of this exported thing have to know that the name does not say?
5. **Failure and partial failure.** What happens when a request fails, times out, or half succeeds? Does the UI show partial results or nothing, and why is that the safer choice? Can a double click, a retry, or a concurrent write create a duplicate?
6. **Reuse and placement.** Does this already exist somewhere? Is a helper used in only one place, and should it live next to that place? Is a name accurate: does `hasX` actually mean "should load X"?
7. **Tests as evidence.** Which test would fail if the core behavior broke? Pick one assertion and ask whether it would still pass with the bug reintroduced. What path is untested, and why is that acceptable?
8. **Cross-boundary assumptions.** What does this rely on from another service, the backend, the schema, or another team's code? How was that verified rather than assumed? What happens to existing clients or stored data?
9. **Rollout and safety.** Is it behind a flag, and what does the flag-off path look like? How would it be rolled back? Does it touch release validation, CI gates, performance, or anything user visible that should be masked, translated, or accessible?
10. **Naming and readability.** Pick the hardest-to-read function in the diff and ask the user to explain it in one sentence. If they cannot, that is the comment a reviewer will leave.

Weight the bank toward 2, 3, 5, and 7: those are where confident authors get caught.

## Run the quiz

1. Open with one line: the target, how many files and commits, and roughly how many questions. Then ask the first question.
2. Ask exactly one question per turn. Quote or cite the relevant `file:line` so the user can look if they want, but do not explain the code in the question.
3. Wait for the answer. Never answer your own question, never offer multiple choice unless the user asks for easier mode, and never hint before they have tried.
4. Grade the answer against the code, not against what sounds plausible. Verify claims by reading the code or running a quick search before you agree. Give one of:
   - **Solid**: correct and they named the reason. Move on.
   - **Partial**: right direction, missing a case or the why. Ask one follow-up that targets the gap.
   - **Wrong**: say so plainly, show the line that contradicts it, then ask them to try again before you give the answer.
   - **"I don't know"**: that is a fine answer. Give the real answer briefly, with the line that shows it, and note it as a gap.
5. Dig on weak spots. If an answer reveals a misunderstanding, the next question goes deeper into that same area instead of jumping to the next angle. Stop drilling once they get it.
6. If an answer exposes a real bug, missing test, or misleading name in the change, flag it as a finding, separate from the grade. The quiz exists to surface exactly these.
7. Keep your turns short: a grade, a sentence or two of feedback, the next question.

The user can steer at any time: "skip", "harder", "easier", "focus on tests", "only the backend part", or "stop". Honor it immediately.

## Wrap up

When the bank is exhausted or the user says stop, give a short report:

- **Score**: solid / partial / wrong / don't know counts.
- **Gaps**: the concepts they could not explain, each with the `file:line` to reread.
- **Findings**: real problems in the change the quiz uncovered, each with `file:line` and one sentence on why. These are worth fixing before review, but do not fix them unless asked.
- **Likely review comments**: the two or three questions a reviewer is most likely to ask, that the user should have a crisp answer ready for.

Do not offer to fix anything or open follow-up work. The user will ask.
