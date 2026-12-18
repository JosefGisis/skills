---
name: commit-split
description: >-
  Splits a large set of uncommitted changes into small, logically ordered
  commits. Each round stages one coherent piece of work and hands the user a
  specific plain-imperative commit message to paste. The user does every commit
  themselves. Use when explicitly asked to split, organize, or stage changes
  into commits. Requires explicit invocation.
disable-model-invocation: true
---

# Commit Split

AI-assisted work often leaves one large pile of changes that gets committed as a single block with a message like "improve flow for better functionality". History like that can't be reviewed, bisected, or reverted piece by piece. This skill turns the pile into a sequence of small commits. Each commit is one piece of work with a message that says exactly what it does.

You stage the changes and write the messages. The user runs every commit.

## Priorities

When these conflict, the higher one wins:

1. **Never commit.** Do not run `git commit` in any form, and do not run anything that commits on the user's behalf. The user wants to read the staged diff and own the commit. Staging and unstaging are your tools. Committing is theirs.
2. **One logical piece per commit.** A commit is one coherent piece of work.
3. **Clear, short messages.** The user reads the message before reviewing the staged diff, so it acts as the summary they check the code against. A short, plain message lets them see at a glance what the commit does and spot anything in the diff that doesn't belong. Later readers of `git log` get the same benefit.
4. **Brevity.** Keep your round-by-round output short.

Do not change the working tree. Don't edit files, stash, reset, or check out other versions. You are organizing work that already exists, not improving it. If a change looks wrong, mention it and leave it alone.

## 1. Inspect

Read everything before you plan anything:

- `git status` for modified, deleted, and untracked files
- `git diff` for unstaged changes
- `git diff --staged` for anything already staged
- untracked files, read as whole files, since they have no diff

If something is already staged, don't silently fold it into your plan. Ask whether it is the first piece or should be unstaged and regrouped.

## 2. Plan the groups

Sort the changes into logical pieces of work. A good piece:

- can be described in one sentence without "and". If the description needs "and", it is usually two commits.
- is complete on its own. A new function goes in with its first caller or its tests, not in a separate "add helper" commit that nothing uses.
- is the right size. A one-line typo fix can be its own commit. Fifty lines of one feature can be one commit. Size follows meaning, not line count.

Typical seams to look for:
- refactors or renames that change no behavior, vs. the new behavior built on them
- formatting or whitespace churn, vs. real edits
- dependency or config changes, vs. the code that needs them
- unrelated fixes picked up along the way
- tests: these go with the code they test

**Order** the groups so each commit stands on the ones before it: foundations first (types, config, dependencies, behavior-neutral refactors), then the features that use them, then follow-ups. Aim for every commit to leave the project in a working state, because that is what makes bisecting and reverting useful. When that isn't possible, put the dependency earlier and say so.

Show the plan once, before staging anything: a numbered list of the commit subjects, plus one line per group naming its files or hunks. Keep it skimmable. Then start round 1. Adjust the plan if the user changes it.

## 3. Stage one group

Stage exactly the current group and nothing else:

- **Whole files:** `git add <paths>`. Deleted files: `git rm --cached <path>` or `git add <path>`.
- **Part of a file:** when a file mixes changes from different groups, stage only the relevant hunks. Interactive `git add -p` usually isn't available to an agent. Instead, write a patch with only the wanted hunks to a temporary file and run `git apply --cached <patch>`. If a single hunk mixes two concerns, split it into smaller hunks in the patch and recompute the hunk headers. Check with `git apply --cached --check` first.
- **When the split can't be made cleanly:** sometimes two concerns are tangled on the same lines. Don't rewrite code to separate them. Put them in one commit, say why, and let the message cover both.

Verify before handing off: `git diff --staged --stat` and a read of `git diff --staged` must match the group exactly. If something extra got in, unstage it with `git restore --staged <path>`.

## 4. Hand off the message

Write the message in plain imperative style. Keep it clear and short. The subject alone should tell the user what the commit does, so they know what they are about to review in the staged diff. A long message buries that, and so does a clever one.

- **Subject:** imperative mood ("Add", "Fix", "Rename", "Remove"). Name the specific thing that changed in plain words. About 50 characters, 72 at most. No type prefix (`feat:`, `fix(scope):`), no trailing period.
- **Body (optional):** usually leave it out. Add one only when the *why* isn't obvious from the subject, and keep it to a line or two. Leave a blank line after the subject and wrap at 72. Don't restate the diff or list files.

Vague words hide what changed: "improve", "update", "enhance", "refactor stuff", "fix issues", "better functionality", "cleanup", "misc". Replace them with the actual change.

| Vague | Specific |
|---|---|
| Improve login flow | Redirect to the original page after login |
| Update utils | Move date formatting into formatDate helper |
| Fix bugs | Handle empty cart in checkout total |
| Refactor for better functionality | Extract retry logic from ApiClient into withRetry |

Each round, output:

```
Round N of M — <one-line description of the group>
Staged: <files, noting "partial" where only some hunks were staged>
```

Then the message alone in its own fenced block, ready to copy:

```
Add retry with backoff to ApiClient requests

Transient 503s from the billing service were surfacing as hard
failures. Retry up to 3 times with exponential backoff.
```

Then stop and wait. The user commits, then tells you to continue.

## 5. Repeat

When the user says to continue, run `git status` and `git diff` again before staging the next group. The user may have edited the message, adjusted the staging, or changed files in between, so work from the actual state, not from your plan. If the remaining changes no longer fit the plan, revise the plan and say so in one line.

Finish when the working tree has no uncommitted changes left, or when only changes remain that the user says to leave out. Close with a one-line summary of the commits made.
