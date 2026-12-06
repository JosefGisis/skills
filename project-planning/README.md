# project-planning

Plans and tracks a whole software project across sessions. The plan lives outside the chat, in ClickUp, Jira, a notepad, or anything that can hold a tree. Every invocation starts by reading it.

It works at project level. For planning the code of a single task, use the `planning` skill.

## How it works

1. Reads the plan store and says what it thinks it is looking at.
2. Asks the core question for the piece you are on: can the next step start?
3. If yes, it proposes the next slice of the plan. If not, the gap becomes the work: a question, a prototype, or a recorded assumption.
4. When something goes wrong later, you tell it. It works out what the issue touches, proposes what reopens, and changes nothing until you approve.

Every exit bar is "good enough to act on", not perfect.

## Files

| File | Loaded | Covers |
| --- | --- | --- |
| `SKILL.md` | Always | The loop above, how to start from a plan in any state, the uncertainty rule, and voice style |
| `references/stages.md` | When checking a stage | The stages, each one's exit and return conditions, and the alignment check |
| `references/store-contract.md` | When reading an unfamiliar store or changing its structure | What the plan store holds, and the light convention for stages, assumptions, and decisions |
| `references/break-points.md` | When planning a piece or asking questions | Finding and ordering blockers; which questions to ask and how |
| `references/transcript-intake.md` | When given a transcript or notes | Sorting into decided, assumed, and missing, then writing questions |
| `references/hierarchy.md` | When sizing or shaping the plan | Project, phase, module, task, and which level work belongs at |

## Use it for

- Starting a project or feature
- Handing over a meeting transcript
- Being stuck or spinning on a piece of work
- Checking whether a piece can move on
- Reopening a decision after a review, bug, or stakeholder comment
