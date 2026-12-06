# Build plan: project-planning skill

Turns the "AI Project Planning System: Brainstorm Notes" doc into a skill in this repo. The skill is built in six slices, with a pause for your review after each. Each slice gets a detailed plan only when it's reached.

## What we're building

A new skill, `project-planning`. The existing `planning` skill stays as it is.

- **`planning`** plans the code for one piece of work, inside one conversation.
- **`project-planning`** tracks a whole project across sessions. It reads a plan kept outside the chat, tracks each piece's stage, finds blockers, and keeps assumptions and decisions.

There's one skill with reference files, not one skill per stage, because a piece of work can straddle stages. SKILL.md stays short and always loaded; the reference files load only when needed.

## Files and what goes in them

**`SKILL.md`** (always loaded)
- Read the plan store first; nothing lives only in the chat.
- Open by saying what it sees and what stage each piece seems to be in.
- Core question: can the next step start? If yes, propose the next slice of the plan. If no, the gap becomes the work.
- "Good enough to act on" is every exit bar.
- Ask before a leap that could go the wrong way; say small inferences out loud.
- Voice: one question at a time.

**`references/stages.md`**
- The flow: early discovery, requirements, design (only if needed), implementation, quality control, release, post-release tail.
- Each stage's exit condition (when it can move on) and return condition (when it goes back).
- Going back is a diff, not a rewind: only the affected piece reopens, and you approve first.

**`references/store-contract.md`**
- What the plan store must hold: a tree of items, a stage on each, an assumptions list, a decision log.
- Works with any tool: ClickUp, Jira, a notepad.
- Three pickup modes: continue an existing plan, fill gaps in a partial one, or start fresh.

**`references/break-points.md`**
- Find the spots where work can't continue until something is decided, and put them in order.
- Ask up front only if the answer changes the path or is expensive to undo. Everything else goes ahead on a recorded assumption.
- Questions are short yes/no assumptions to confirm.

**`references/transcript-intake.md`**
- Sort a meeting transcript into decided, assumed and missing.
- The missing items become numbered yes/no questions for stakeholders.

**`references/hierarchy.md`**
- Project, phase, module, task. A default shape, not a rule; it maps onto epics and stories where a workplace already uses them.
- Size sets the level: a tiny change is a task; small projects drop levels.

**Also:** a Cursor rule that points at these files, and a README entry.

## Build order

| Slice | Files | Done when a dry run shows… |
| --- | --- | --- |
| 1 | `SKILL.md`, `stages.md` | It tells you a piece's stage, whether it can move on, and what reopens when something is wrong |
| 2 | `store-contract.md` | It starts cold from an empty, partial or full plan and says what it sees |
| 3 | `break-points.md` | It orders blockers and asks only the questions that change the path |
| 4 | `transcript-intake.md` | A sample transcript becomes decided / assumed / missing, plus yes/no questions |
| 5 | `hierarchy.md` | A one-step change is treated as a task, and stages that don't apply are skipped |
| 6 | Cursor rule, README | "Plan the code for this endpoint" goes to `planning`; "start planning the new portal" goes to `project-planning` |

Dry runs use a scratch notepad store, not a real ClickUp space.

## Open questions

**Needed before slice 1**
1. Is "alignment confirmed" its own stage, or part of an earlier stage's exit? The notes describe it both ways.
2. When a piece is ready to build, should this skill hand off to `planning`? The notes don't say.

**Can wait**
3. How stages are labelled in the plan store, for example a `stage:` tag. Needed by slice 2.
4. The existing Cursor rules copy their skill's full text. Can this one point at the files instead, so there's one source of truth? Check in Cursor before slice 6.
5. A better name than "module". Keep it as a placeholder for now.
