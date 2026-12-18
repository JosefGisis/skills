---
name: bug-triage
description: >-
  Triages a finding list from any source end to end: dedupes and ranks it,
  decides which findings are real and how to fix them using bug-fix judgment,
  implements those fixes in isolated worktrees, then brings them into the
  user's working tree one at a time, unstaged, for review. Never commits on
  the user's branch. Asks the user only when the intended product behavior is
  ambiguous. Use when explicitly asked to triage bugs, process PR review
  comments, or handle a prefabricated error list. Does not discover issues — use
  bug-session for multi-agent review discovery. Requires explicit invocation.
disable-model-invocation: true
---

# Bug Triage

Explicit entry point. Takes a **finding list from any source** and runs it to completion: rank, decide, implement, then bring each fix into the user's working tree for review.

Fixes never land as commits on the user's branch. The user has to see every change before it becomes history, so each fix arrives unstaged, one at a time, and the user commits it.

This skill does **not** surface new issues. For parallel Bugbot-class discovery, invoke `bug-session` (which hands its list to this skill).

Disclose briefly once that bug-triage is in use. The agent running this skill is the **orchestrator**. It makes every triage decision itself. Spawned agents never approve their own work, decide what to skip, or resolve comments.

## Workflow

Run steps 1–6 in order without stopping for approval. Step 7 waits for the user.

### 1. Obtain the finding list

Accept any of:

- Output from `bug-session`
- A linked PR’s review / issue comments (fetch and normalize)
- A pasted list, CI log excerpt, or other prefabricated findings

If the source is unclear, ask once. Normalize into a common shape per finding: id, summary, location (file/line if known), source ref (e.g. comment URL), raw text.

### 2. Dedupe, rank, and score confidence

- Merge duplicates that describe the same underlying issue.
- **Confidence**: when multiple independent sources (e.g. multiple session reviewers) report the same issue, mark higher confidence (agreement count). When there is only one source (one PR comment, one pasted item), label confidence **`single-source`** — never invent consensus.
- Order findings by confidence, then severity and location. Use this order for the rest of the run.

### 3. Propose

For each finding, spawn a subagent. Tell it to follow `bug-fix` for judgment only: no edits, no commits. Give it the finding payload (and linked comment text if any). It returns:

```markdown
## Verdict
fix

## Rationale
Property `foo` was removed to silence the type error, but callers still send it for discounts.

## Proposal
In `src/order.ts`, map `foo` to `discountCode` before the API call. Do not drop the field.
```

Use `not a concern` and omit `## Proposal` when the issue is absent or immaterial. The proposal must be concrete enough to apply without rediscovering the bug. Trade-offs and “this needs a refactor” come back in the result — the agent does not start that work.

If a proposal depends on how the product is meant to behave and the code and report do not settle it, the agent returns that as an open question. It does not ask the user itself.

### 4. Decide

The orchestrator reviews every proposal and decides:

- **Implement** a `fix` proposal that is concrete, in scope, and not refactor-sized.
- **Skip** `not a concern`, weak proposals, and refactor-sized work. Record each skip and the reason.
- **Ask the user** only for an open product-behavior question (for example: "is this meant to work this way or another way?"). Ask those questions once, together, and continue with the rest of the list while waiting.

Do not ask which findings to pursue, whether to continue, or whether to approve a proposal.

### 5. Implement

Fixes are built in worktrees so they can run in parallel without touching the user's files. If worktrees are unavailable, **stop and say so**. Do not edit the main working tree instead.

**Set up the base.** Check `git status --porcelain` and record whether the user's tree is **clean** or **dirty**. That mode drives step 7.

- **Clean:** the base is `HEAD`.
- **Dirty:** findings may be about the uncommitted code, so the worktrees need it too. Create a throwaway branch `bug-triage/base` from `HEAD` in its own worktree. Copy the user's uncommitted changes into it: apply `git diff HEAD --binary`, then copy the untracked files listed by `git ls-files --others --exclude-standard`. Commit them there as one commit. This commit only exists on the throwaway branch. It lets each fix become its own clean commit on top, separate from the user's work. Don't touch the user's tree or index while doing this.

**Build each fix.** For each finding marked for implementation:

1. Create a worktree on a new branch `bug-triage/<finding-id>` from the base.
2. Spawn a subagent in that worktree. Tell it to follow `bug-fix` and `implementation`, apply **only** the decided proposal, commit it as one commit on that branch, and not touch PR comments. If the proposal cannot be applied as written, it stops and reports that. It does not invent a different fix.

Run implement agents in parallel when safe.

### 6. Report

Summarize:
- each fix that is ready: the finding, a one-line description of the change, and the files it touches
- what was skipped and why
- what is pending a product question
- any worktree blockers
- the tree mode (clean or dirty) and what that means for step 7

Then wait. Bring nothing in until the user says to.

### 7. Bring in, one fix at a time

When the user says to bring the fixes in, run one round per fix, in the step 2 order. The user never runs git commands for this. You do.

**Each round:**

1. **Check the tree.**
   - **Clean mode:** the tree should be clean again, meaning the user committed the previous fix. If it isn't, ask whether to continue anyway. Continuing would mix this fix into the uncommitted one.
   - **Dirty mode:** compare the lines this fix changes with the user's uncommitted changes (`git diff HEAD`). If they overlap, say so before applying. Those changes can't be cleanly separated later. Let the user choose whether to apply it or skip it.
2. **Apply** the fix's own commit to the user's tree as unstaged changes: `git diff <fix>^ <fix> --binary | git apply`. Don't stage it, commit it, or use `--3way`, which touches the index. If it doesn't apply cleanly, usually because the user edited those lines since triage, stop and report it. Don't force it in.
3. **Show it.**
   - **Clean mode:** `git diff` now shows exactly this fix. Give the finding, a short description of the change, and point the user to their diff view.
   - **Dirty mode:** the fix is now mixed into the user's own changes, so their diff view can't isolate it. Show the fix's own diff in chat (the output of `git diff <fix>^ <fix>`) together with the finding and description. That diff holds exactly the fix's lines and nothing of the user's.
   - **Both modes:** if the finding came from a PR review comment, link the comment this fix addresses.
4. **Clean up** that fix's worktree and branch.
5. **Stop and wait.** The user reviews and commits (`commit-split` can help in dirty mode). Then they say "next" or "skip".

**Reject.** If the user rejects a fix after it was applied, remove it with `git diff <fix>^ <fix> --binary | git apply -R`. That reverses only the fix and leaves the user's own changes in place.

**When done,** remove the `bug-triage/base` branch and worktree if there is one. List any fixes that were skipped or never brought in.

**PR comments.** Don't resolve or reply on PR comments. The fixes aren't shipped until the user commits and pushes them. Once the last fix is in, list which comments each brought-in fix addresses. Resolve them only if the user asks after pushing.

## Composability

- **Solo one-off fix** → invoke `bug-fix` directly (not this skill).
- **Discovery then triage** → `bug-session` → this skill.
- **Already have a list** → this skill only.
- **Committing brought-in fixes** → `commit-split`, especially in dirty mode, where fixes are mixed with the user's own work.
