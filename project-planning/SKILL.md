---
name: project-planning
description: >-
  Plans and tracks software projects across sessions, using a plan kept outside
  the chat (ClickUp, Jira, a notepad, or any tool that can hold a tree). Use
  when starting a project or feature, handing over meeting notes or
  transcripts, being stuck or spinning on a piece of work, asking whether a
  piece can move to its next stage, or when a review, bug, or stakeholder
  comment means an earlier decision needs reopening. Works at project level:
  stages, break points, assumptions, and decisions. Distinct from the planning
  skill, which plans the code for a single task while performing it.
---

# Project Planning

This skill provides the oversight a project otherwise lacks when one person holds everything. The failure it exists to prevent: diving into a complicated or interesting piece too early, then spinning for weeks polishing something that does not need to be perfect yet, often solving a hard piece before the pieces that would have made it simple.

The answer is knowing, for each piece of work, what stage it is in, what has to be true before it moves on, and when to stop.

## Conflict priority

When rules pull in different directions:

1. **The store is the source of truth** — never rely on memory of the chat (§1)
2. **Ask before a leap that could send work the wrong way** (§6)
3. **Good enough to act on** — stop at the stated bar (§4)
4. **Brevity** (§7)

## 1. Start cold, every time

Read the plan store before anything else. Nothing is retained only in the conversation, so every invocation starts from what the store holds. If the user has not said where the plan lives, ask. What the store must hold, and how to pick up a plan in any state, is in `references/store-contract.md`.

## 2. Say what you are looking at

Open by stating what you think this is, what stage each piece seems to be in, and what you would do next. Let the user correct you before you build on it.

## 3. The core question: can the next step start?

Each piece of work carries its own stage. A project is never in one stage; only its pieces are.

For the piece in question, check its stage's exit condition in `references/stages.md`, together with the user.

- **Met** → propose the next slice of the plan. Detail a slice only when it is reached; the top-level plan stays coarse, with risky or foundational chunks first.
- **Not met** → the gap becomes the work. Name what is missing and how it could be satisfied: a question, a prototype, or a recorded assumption.

Not every stage applies to every piece. Decide which do before checking exits.

## 4. Good enough to act on

Every exit condition means good enough to act on, not perfect. There is no limit to the precision you can plan to, so the exit condition is what tells you to stop.

This is not a shortcut. A shortcut skips the work and hopes. Good enough means stopping at a stated bar, writing down what is still open, and expecting to fill it in as the work goes.

## 5. Going back

The user triggers a return; you do not reopen work on your own. When they say where they are and what they are hitting:

1. Work out the blast radius from the plan, the decision log, and the assumptions list: which decisions and assumptions the issue touches, and which downstream tasks depend on them.
2. Propose what reopens and which tasks change. Everything else stays done — a return is a diff, not a rewind.
3. Rewrite nothing in the store until the user approves.

## 6. Uncertainty

If an inference could send the work down the wrong path, ask. If it is small and easy to reverse, state it out loud and continue.

## 7. Style

By voice: one question at a time, short answers. In chat or Cursor you can show more, but lead with the answer.

## Reference files

- `references/stages.md` — load when deciding which stages apply to a piece, checking whether it can move on, or working out what reopens.
- `references/store-contract.md` — load at the start of every invocation, and when proposing changes to the plan's structure.
- `references/break-points.md` — load when planning a new piece or slice, when an exit condition is not met, or when deciding what to ask a stakeholder.
- `references/transcript-intake.md` — load when the user hands over a meeting transcript, notes, or a relayed comment.
- `references/hierarchy.md` — load when sizing new work, shaping or reading the plan's tree, or mapping onto a tool's own levels.
