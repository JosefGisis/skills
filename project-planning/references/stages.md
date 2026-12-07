# Stages

A stage defines what has to be true, not how it gets satisfied. The method is swappable to fit the environment: a meeting, targeted yes-or-no questions, a prototype, or a recorded assumption. A stage is done when its exit condition is met by a real answer or by an explicit, recorded assumption.

Prototypes are the best way to surface real requirements; use one wherever it is allowed. A rough prototype is reviewable when the reviewer is told what to look at and which questions it is meant to answer. Where prototypes are blocked, resolve assumptions one at a time, with a tiny sketch if it helps.

## Which stages apply

Ask what the piece touches:

- Does it change what users see? Then it likely needs design, even if small.
- Does it change data or integrations?
- Does it have unknowns? Then it needs discovery.

A backend refactor may never need design; a small front-end change might. Skip stages that do not apply.

## The flow

1. Early discovery
2. Requirements
3. Design decision point → design and its review check, or straight to implementation
4. Implementation
5. Quality control
6. Release
7. Post-release tail

Stages are clearly defined, but a stage does not have to be 100 percent finished before work moves on, and work can move back to an earlier stage. Moving on means the exit condition is met, not that everything is known.

## Alignment check

Part of the exit for early discovery, requirements, design, and any other stage where someone else wants the thing: confirm with them that this is still what they want.

Alignment is separate from completeness. Completeness can be judged alone, from notes. Alignment needs a signal from outside: is what I understood what they meant? You can pass the first and fail the second.

- **Methods:** a prototype where allowed, a one-page summary they can reply yes to, or a few yes-or-no assumption questions.
- **No response:** record an assumption that work proceeded without confirmation, with the date and who was asked.
- **Building for yourself:** the check does not apply, but a quick self check-in is worth doing: is this still what I set out to build?

## Early discovery

Idea level: is this worth pursuing, and what is it? For an extension to an existing flow it is nearly instant. The first check happens when leaving the kickoff meeting.

**Exit:** the idea is clear enough that you would keep going.

- What it is and who it is for, in a sentence or two
- The core problem it solves
- Rough scope, including what is clearly out for a first version
- The riskiest assumptions, written down
- No path-altering question left open
- Alignment checked

Dropping the project here is fine and needs no machinery: a note saying why, or just delete it.

## Requirements

The detailed pass: what exactly must it do?

**Exit:** good enough to act on, whether that means designing or building, knowing it will be refined along the way. Not 100 percent and not every button.

- The main things the work must do are named
- Any question that would change direction is answered or recorded as an assumption
- Alignment checked

When other people are involved, recording who said what is recommended. In solo work there is no one to attribute to.

**Return:** a later stage shows a requirement was wrong → reopen that requirement.

## Design decision point

Does this piece need design? If yes, go to design. If no, go to implementation.

## Design

**Exit:** detailed enough to build from.

- Roughly 90 to 95 percent; the leftover gaps are written down so they get filled in during implementation
- Anything that would force a rethink of the requirements has been checked
- The review check passes: the design is judged good before implementation starts
- Alignment checked

Design and the built result never match exactly. Close enough to reach the next stage is the standard.

**Return:** design shows the scope or a requirement was wrong → back to that stage, or to the top plan.

## Implementation

Not one shot: it includes check-ins, bug fixes, and testing a front end along the way. Getting it running (DevOps) belongs to implementation. Where it falls in the order is decided in each project's plan.

**Exit:** the piece does what the design and requirements say, and it is running somewhere quality control can try it.

- Gaps left over from design are filled in, or knowingly deferred and written down
- Decisions that differ from the design are recorded, so design and build do not quietly drift apart
- Known bugs and rough edges are listed, not hidden; it does not have to be bug-free, only good enough for quality control to take over

**Return:** something the design did not anticipate → reopen design for that chunk only. The scope was wrong → back to the top plan.

## Quality control

A different pass from implementation's check-ins. Implementation asks "does this work as I built it?" Quality control asks "does this work for the person who will use it?"

**Exit:** the work has been exercised the way a real user would use it, not only the way it was built.

- Whatever turned up is fixed, or written down as a known issue shipped on purpose
- Nothing that would embarrass the builder or block users is left open

The checks scale with the work: a few minutes of clicking through for a small change, a real pass over every flow for a new portal. Having someone other than the builder take at least a quick look is recommended, since builders tend to test the paths they already know work.

**Return:** a simple bug → implementation. The design was wrong → design for that chunk. A requirement was wrong → further back.

## Release

Opening the door and turning on the lights: getting the work into the hands of the people it is for. Not the same as DevOps, which is planned as part of implementation.

Before releasing, know whether it can be undone. An easy rollback needs less ceremony than one that is not.

**Exit:** the work is live and reachable by its intended users.

- Whoever needs to know about it has been told, and anything they need to use it is in place
- There is a way to find out if something is wrong, so users are not the accidental alarm

Release scales with the work: a quiet deploy and a note to whoever asked, up to a rollout plan, user communication, and a staged launch.

**Return:** something serious right after release → roll back or fix forward, depending on how bad it is. A design or requirement problem reopens that chunk. Quick fixes go to the tail.

## Post-release tail

Less a stage to work through than a window to watch, with a clear point where the project is allowed to close. A small change may have no tail at all.

Tail or new work is a judgment call. A useful test: does the item need its own requirements and design? If so, it is new work and starts its own unit, so the original project can close. A small correction to what was built stays in the tail.

**Exit:** the first wave of reports has settled.

- Issues that came in are fixed or have moved into their own units
- Nothing from the original scope is still open
- The project is closed on purpose, not left to fade out

**Return:** a design or requirement problem reopens that chunk. If it is big enough, it becomes its own unit instead.

## Work straddles stages

Stages stay defined, but work is allowed to straddle them. Discovery and design flip back and forth, and implementation can send work back to design.

- The handoff question is "do I have enough to start the next stage?", not "is everything known?"
- If one feature is new or fuzzy, that slice drops back to discovery while the rest continues. The design can be shown to stakeholders in the meantime.
- Moving back and forth is cheap as long as the stages are specified and everyone knows what moving between them means.

The tension between this flexibility and having no clear lines at all is not solved. The working answer: stay flexible, but always know which stage a piece is in and what moving it means.
