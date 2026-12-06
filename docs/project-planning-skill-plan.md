# Build plan: project-planning skill

Source: "AI Project Planning System: Brainstorm Notes" (Claude Docs, last edited 2026-11-16). This plan covers how to turn those notes into a skill in this repo. It writes no skill content. Anything marked **(inference)** goes beyond what the notes say and needs your confirmation.

## 1. Name and relationship to `planning`

**Recommendation: `project-planning`.**

| Option | For | Against |
| --- | --- | --- |
| `project-planning` | Plain; says the scope is the whole project | Close to `planning`, so the trigger descriptions must separate them clearly |
| `break-points` | Names the core idea, your own term | Means nothing to someone new; undersells stages, store and logs |
| `stage-check` | Names the core question ("can the next step start?") | Sounds like a one-off check, not a planning partner |

How the two skills divide the work:

- **`project-planning`** works across sessions and the whole lifecycle. It reads an external plan store, tracks each piece's stage, finds break points, keeps assumptions and decisions, and handles going back to an earlier stage.
- **`planning`** (unchanged) plans the code for one piece of work, inside one conversation.
- Handoff **(inference)**: once a piece of work passes the requirements exit (and design, if it needs design) and is ready to build, `project-planning` points to `planning` and `implementation` rather than planning the code itself. The notes don't say this. It's the natural seam, but confirm it.

## 2. File layout

```
project-planning/
  SKILL.md                     always loaded; the loop and the cross-cutting rules
  references/
    stages.md                  the stage flow, each stage's exit and return conditions, methods
    break-points.md            finding and ordering break points; which questions to ask, and when
    transcript-intake.md       turning meetings and stakeholder input into decided / assumed / missing
    hierarchy.md               project / phase / module / task, and sizing work to a level
    store-contract.md          what the external plan must hold, pickup modes, assumptions and decision log
.cursor/rules/project-planning.mdc   thin rule pointing at the same files
README.md                            one new line under Skills, plus the install loops
```

There's one skill with reference files, not one skill per stage. A piece of work can straddle stages, and the same loop runs whatever stage it's in.

**Deviation from repo convention:** the existing `.mdc` rules are full copies of their skills. The notes ask for one source of truth, so this rule points at the skill's files instead of copying them. See open question 6.

## 3. Content per file

Each decision from the brainstorm goes in exactly one file. The right-hand column names the brainstorm sections each file draws from.

### SKILL.md (short, always loaded)

| Content | From brainstorm section |
| --- | --- |
| Why the skill exists: no outside oversight, spinning on hard pieces too early, solving things in the wrong order | The problem being solved |
| Cold-start rule: read the store first; nothing lives only in the chat | Tool structure and interface; Source of truth |
| Opening move: say what you think you're looking at and what stage each piece seems to be in | Tool structure and interface; Source of truth (pickup modes) |
| Core question each time: can the next step start? Check the exit condition together. If yes, propose the next slice of the plan. If no, the gap becomes the work | Tool structure and interface |
| The plan is built in slices, each detailed only when it is reached | Nested planning; Tool structure |
| The user triggers a return to an earlier stage. The AI works out the blast radius and proposes changes; the user approves before anything is rewritten | Nested planning and going back |
| "Good enough to act on" is every exit bar. It isn't a shortcut: stop at a stated bar and write down what's open | Principle: good enough to act on |
| Uncertainty rule: ask before a leap that could go the wrong way; say small reversible inferences out loud | Source of truth |
| Voice: one question at a time, short answers; chat and Cursor can show more | Tool structure and interface |
| When to load each reference file | Skill structure |

**Trigger description (draft):**

> Plans and tracks software projects across sessions, using a plan kept outside the chat (ClickUp, Jira, a notepad or any tool that holds a tree). Use when starting a project or feature, handing over meeting transcripts or stakeholder notes, being stuck or spinning on a piece of work, asking whether a piece can move to its next stage, or when a review or bug means an earlier decision needs reopening. Works at project level: stages, break points, assumptions and decisions. Distinct from the planning skill, which plans the code for one piece of work inside a single conversation; hand off to it when a piece is ready to build.

### references/stages.md

| Content | From brainstorm section |
| --- | --- |
| Stages are what has to be true; methods are swappable (meeting, yes/no questions, prototype, recorded assumption) | Core design idea |
| Not every stage applies: ask what the piece touches (what users see, data or integrations, unknowns) | Core design idea |
| Flow: early discovery, requirements, design decision point, design + review check, implementation (DevOps last), quality control, release, post-release tail | Stage flow; Early discovery and requirements |
| Exit and return conditions for each stage | Early discovery and requirements; Design exit; Implementation; Quality control; Release; Post-release tail |
| First break point and the alignment check (completeness vs alignment; recorded assumption if nobody replies) | First break point and the alignment check |
| A return is a diff, not a rewind: only the affected piece reopens; a wrong scope goes back to the top plan | Nested planning and going back |
| Work can straddle stages; each piece carries its own stage; the tension between flexibility and clear lines, stated openly | Work straddles stages |
| Prototypes: the best way to surface requirements; the reviewer is told what to look at; the fallback when prototypes are blocked | Prototypes and assumptions |
| Dropping a project after early discovery needs only a note | Early discovery and requirements |

### references/break-points.md

| Content | From brainstorm section |
| --- | --- |
| Definition: where work can't continue until something is known or decided. The job is to find them early and order them | Break points |
| No fixed question list; the AI judges, using these angles: what blocks the next step, what users see / data / integrations, cost of being wrong, outside dependencies | Finding break points |
| Ask up front only if the answer changes the path or is expensive to undo; park the rest on a stated assumption | Which questions to ask, and when |
| Questions cascade from big to small; tie each one to the step that depends on it; stall only on questions that change the path | Which questions to ask, and when |
| The real up-front questions are scope, integrations and terminology or structure, not budget and deadlines | Requirements and stakeholders |
| Phrase questions as assumptions to confirm, yes or no | Which questions to ask, and when |

### references/transcript-intake.md

| Content | From brainstorm section |
| --- | --- |
| Read a transcript and sort it into decided, assumed but not confirmed, and missing | Requirements and stakeholders |
| The missing list becomes short, numbered yes/no questions; stakeholders need steering back on track | Requirements and stakeholders |
| A large project starts with a vision meeting that has few details | Requirements and stakeholders |
| Unscheduled input (hallway, quick calls) is the user's to attach; the system doesn't chase it | Capturing unscheduled input |

### references/hierarchy.md

| Content | From brainstorm section |
| --- | --- |
| Project, phase, module, task: what each one is | Hierarchy |
| A default shape, not a rule; map onto epics and stories where a workplace already uses them; small projects drop levels | Hierarchy |
| Size sets the level: tiny is a task, several tasks make a module, phases make a project | Scaling by size |
| Today's small / medium / large sizes; don't split work by type, ask what this piece needs | How projects are sized today |
| Nested planning: a coarse top plan with risky or foundational chunks first; each chunk gets its own design and implementation plan when reached | Nested planning and going back |

### references/store-contract.md

| Content | From brainstorm section |
| --- | --- |
| What the store must hold: a tree of items, a stage on each item, a visible assumptions list, a decision log. Tool-neutral; map onto whatever tool is found | Source of truth; Skill structure |
| The contract is loose: plans differ per project, so read whatever structure is there | Source of truth |
| Three pickup modes: recognize and continue; partial structure, so propose gaps and ask before adding; nothing, so start fresh at the first break point | Source of truth |
| Light convention: a consistent stage label, a consistent place for assumptions and decisions | Source of truth; Tool structure |
| Assumptions list fields: the assumption, what depends on it, cost to undo. Visible, no nagging | Prototypes and assumptions |
| Decision log fields: question, answer, who answered, who relayed it, when, what it unblocked. Recommended when others are involved, not required when solo | Decision log; Early discovery and requirements |
| No instruction about when to write back to the store | Tool structure; Skill structure |

## 4. Build order

Build one slice at a time and pause for your review after each. Each slice leaves a skill you can use.

1. **SKILL.md + stages.md.** The smallest useful skill: describe a piece of work and it tells you its stage and whether the next step can start.
2. **store-contract.md.** It can now start cold from a ClickUp list or a notepad.
3. **break-points.md.** It finds and orders blockers and asks the right questions.
4. **transcript-intake.md.** It can take in meetings.
5. **hierarchy.md.** It sizes work and shapes the tree.
6. **Cursor rule + README.** Wire up Cursor and the install docs.

## 5. Testing

Run each scenario as a dry run with the skill loaded, after the slice that enables it. Use a scratch notepad store, not a real ClickUp space.

| Scenario | Expected behaviour | After slice |
| --- | --- | --- |
| "Can the API module move to implementation?" with the design described | Checks the design exit; says yes, or names the gap as the work | 1 |
| QC finds the device grouping is wrong | Reopens design for that chunk only and lists the affected tasks; waits for approval | 1 |
| Empty store, one-line idea | Says it sees nothing; starts fresh at the early discovery exit | 2 |
| Store with tasks but no stages | Says what it sees; proposes stage labels and asks before adding | 2 |
| Full store, "I'm stuck on X" | Finds X's stage and continues from there | 2 |
| New integration feature | Orders break points; asks only the questions that change the path, as yes/no assumptions | 3 |
| Sample kickoff transcript | Decided / assumed / missing lists, then numbered yes/no questions | 4 |
| A one-step change to a flow | Treats it as a task; skips levels and stages that don't apply | 5 |
| Voice-style session | One question at a time, short answers | 1 |
| Trigger check: "plan the code for this endpoint" vs "start planning the new portal" | The first goes to `planning`, the second to `project-planning` | 1, then again at 6 |

## 6. Open questions

| # | Question | Blocks |
| --- | --- | --- |
| 1 | Is "alignment confirmed" its own stage, or part of the early discovery or requirements exit? The notes describe it as a stage, but the later flow leaves it out | Slice 1 |
| 2 | Handoff: should `project-planning` point to `planning` / `implementation` once a piece is ready to build? **(inference)** | Slice 1 |
| 3 | Default stage label format for the store, for example a `stage:` tag or a custom field named Stage | Slice 2 |
| 4 | How to log an answer at the moment it's given (left open in the notes). Ship as a recommendation and revisit with use | Non-blocking (slice 2) |
| 5 | A better name than "module". Keep it as a placeholder until one turns up | Non-blocking (slice 5) |
| 6 | Can a Cursor rule point at the skill's markdown files (for example with `@` file references), or does it need a copy? Verify in Cursor **(inference)** | Slice 6 |
| 7 | Keeping stages flexible without losing clear lines. Stated as a known tension in stages.md, not solved | Non-blocking |
| 8 | Should transcript intake become its own skill later? Only if it turns out to be used on its own | Non-blocking |
