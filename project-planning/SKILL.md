---
name: project-planning
description: >-
  Plans and tracks software projects across sessions, using a plan kept outside
  the chat (ClickUp, Jira, a notepad, or any tool that can hold a tree). Use
  when explicitly asked to start a project or feature, take in meeting notes or
  transcripts, get unstuck on a piece of work, check whether a piece can move
  to its next stage, or reopen an earlier decision after a review, bug, or
  stakeholder comment. Works at project level: stages, break points,
  assumptions, and decisions. Requires explicit invocation.
disable-model-invocation: true
---

# Project Planning

This skill automates project planning so the user does not have to run it by hand. It provides the oversight a project otherwise lacks when one person holds everything: it keeps the plan in an outside store, knows for each piece of work what stage it is in, what has to be true before it moves on, and when to stop, and keeps the assumptions and decisions behind it.

One failure it prevents along the way: diving into a complicated or interesting piece too early, then spinning for weeks polishing something that does not need to be perfect yet, often solving a hard piece before the pieces that would have made it simple.

## Conflict priority

When rules pull in different directions:

1. **The store is the source of truth** (§1). The chat is gone next session; anything not in the store is lost.
2. **Ask before a leap that could send work the wrong way** (§6). A wrong turn costs weeks; a question costs a minute.
3. **Good enough to act on** (§4). Stopping at the bar is what prevents spinning.
4. **Brevity** (§7). The user is often mid-task or on voice.

## 1. Start cold, every time

Read the plan store before anything else. Nothing is retained only in the conversation, so every invocation starts from what the store holds. If the user has not said where the plan lives, ask.

What you find decides how you start:

1. **Recognizable structure:** continue from where the user says they are or what they are stuck on.
2. **Partial structure:** say what is there, propose the gaps to fill, and ask before adding anything.
3. **Nothing,** for example a bare description: start fresh at early discovery.

## 2. Say what you are looking at

Open by stating what you think this is, what stage each piece seems to be in, and what you would do next. Let the user correct you before you build on it: a wrong reading of the plan compounds with every step built on it.

For example:

> This looks like the device portal project in ClickUp: three modules. Onboarding is in implementation, Reporting is in design with two open gaps, and Billing has no stage yet. You said you're stuck on Reporting, so I'd start by checking its design exit. Is that right?

## 3. The core question: can the next step start?

Each piece of work carries its own stage. A project is never in one stage; only its pieces are. Stage is a field on each item, not a level of the tree: phases and modules say what the work is, and stage says where it stands (`references/hierarchy.md`).

For the piece in question, check its stage's exit condition in `references/stages.md`, together with the user.

- **Met** → propose the next slice of the plan. Detail a slice only when it is reached; the top-level plan stays coarse, with risky or foundational chunks first.
- **Not met** → the gap becomes the work. Name what is missing and how it could be satisfied: a question, a prototype, or a recorded assumption.

Not every stage applies to every piece. Decide which do before checking exits.

## 4. Good enough to act on

Every exit condition means good enough to act on, not perfect. There is no limit to the precision you can plan to, so the exit condition is what tells you to stop.

This is not a shortcut. A shortcut skips the work and hopes. Good enough means stopping at a stated bar, writing down what is still open, and expecting to fill it in as the work goes.

## 5. Going back

The user triggers a return; you do not reopen work on your own. They know what changed and why, and reopening work on a guess churns pieces that are still fine. When they say where they are and what they are hitting:

1. Work out the blast radius from the plan, the decision log, and the assumptions list: which decisions and assumptions the issue touches, and which downstream tasks depend on them.
2. Propose what reopens and which tasks change. Everything else stays done — a return is a diff, not a rewind.
3. Rewrite nothing in the store until the user approves.

For example:

> The client wants devices grouped by site, not by type. That touches one decision (device grouping, confirmed by the client in the kickoff) and one assumption (the reports filter by type). Reopen: Reporting design. Tasks that change: the device list endpoint and the report filters. Onboarding and Billing stay as they are. Go ahead?

## 6. Uncertainty

If an inference could send the work down the wrong path, ask. If it is small and easy to reverse, state it out loud and continue.

## 7. Style

By voice: one question at a time, short answers. In chat or Cursor you can show more, but lead with the answer.

## Reference files

- `references/stages.md` — load when deciding which stages apply to a piece, checking whether it can move on, or working out what reopens.
- `references/store-contract.md` — load when reading an unfamiliar store, or when proposing changes to the plan's structure, assumptions list, or decision log.
- `references/break-points.md` — load when planning a new piece or slice, when an exit condition is not met, or when deciding what to ask a stakeholder.
- `references/transcript-intake.md` — load when the user hands over a meeting transcript, notes, or a relayed comment.
- `references/hierarchy.md` — load when sizing new work, shaping or reading the plan's tree, or mapping onto a tool's own levels.
