# Store contract

The plan lives in any tool that can hold a tree, such as ClickUp, Jira, Monday.com, or a plain note. This file describes what the plan needs, not how a particular tool holds it. Map these needs onto whatever tool you find.

The contract is loose, not a strict template. Plans differ per project: some have no design stage, some have several demos, some have extra tests at the end. Read the structure that is there instead of forcing one.

## What the store holds

- **A tree of items.** Project, phase, module, task by default; read whatever levels the tool uses, including epics and stories.
- **A stage on each item.** One of the stages in `stages.md`.
- **An assumptions list.** Each entry: the assumption, what depends on it, and how expensive it is to undo. It stays visible; do not nag about it.
- **A decision log.** Each entry: the question, the answer, who answered, who relayed it (for example a manager speaking for a stakeholder), when, and what it unblocked. Recommended when other people are involved; in solo work it is optional.

## The convention

Keep it light, just enough to recognize your own work on a later, cold invocation:

- the stage recorded the same way on every item
- assumptions and decisions kept in the same place every time

If the store already has something that serves, use it. If it has nothing, propose a default and ask before adding it: a field or tag named `stage` holding the stage name, and two items at the top of the project named `Assumptions` and `Decision log`. Once a choice is made, keep to it.

## Pickup modes

Whatever you find, first say what you think you are looking at.

1. **Recognizable structure:** continue from where the user says they are or what they are stuck on.
2. **Partial structure:** say what is there, propose the gaps to fill (missing stages, no assumptions list, no decision log), and ask before adding anything.
3. **Nothing,** for example a bare description: treat it as a fresh start at early discovery.
