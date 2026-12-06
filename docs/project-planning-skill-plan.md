# Build plan: project-planning skill

Turns the "AI Project Planning System: Brainstorm Notes" doc into a skill in this repo. The skill is built in slices; each slice gets its own detailed plan only when it's reached.

## What we're building

A new skill, `project-planning`, with a short SKILL.md and reference files that load only when needed. The existing `planning` skill stays as it is. `planning` plans the code for one piece of work; `project-planning` tracks the whole project across sessions.

| File | Job |
| --- | --- |
| `SKILL.md` | The loop: read the plan store, say what it sees, ask "can the next step start?" |
| `references/stages.md` | Each stage's exit and return conditions |
| `references/store-contract.md` | What the plan store must hold; how to pick up a plan cold |
| `references/break-points.md` | Finding blockers and deciding which questions to ask |
| `references/transcript-intake.md` | Turning meetings into decided / assumed / missing |
| `references/hierarchy.md` | Project, phase, module, task, and sizing work to a level |

## Build order

Each slice ends with a quick dry run and a pause for your review.

1. `SKILL.md` + `stages.md`: tells you a piece's stage and whether it can move on.
2. `store-contract.md`: starts cold from ClickUp or a notepad.
3. `break-points.md`: orders blockers and asks yes/no questions.
4. `transcript-intake.md`: takes in meeting transcripts.
5. `hierarchy.md`: sizes work and shapes the tree.
6. Cursor rule and README entry.

## Needed before slice 1

1. Is "alignment confirmed" its own stage, or part of an earlier stage's exit? The notes describe it both ways.
2. When a piece is ready to build, should this skill hand off to `planning`? The notes don't say.
