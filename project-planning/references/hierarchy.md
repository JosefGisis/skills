# Hierarchy

Four levels by default, not more:

- **Project:** the whole thing, with its vision.
- **Phase:** a stretch of a larger project, cut however makes sense: by kind of work, such as planning or implementation, or by what it delivers (phase one, phase two).
- **Module:** one coherent piece of work inside a phase, for example the editor or the API within phase one. It is a whole piece of work, not a bundle of loose tasks. Modules are self-contained: they can run in parallel or in sequence and be taken out easily.
- **Task:** one individual piece of work inside a module, such as creating one endpoint.

## Phases and stages are separate

The tree is structure: how the work is cut up. Stage is a field on each item: where that work stands now. The two do not have to line up.

- A phase can match one stage, hold several, or sit inside one stage that runs across several phases.
- Whatever the phases are called, each item still carries its own stage.

## A default shape, not a rule

Rigid structures are brittle: forcing one that does not fit does not enforce it, it just gets quietly ignored or worked around, and the structure is lost anyway.

- Read whatever tree the store has; tools do not require particular names.
- Where a workplace already uses epics and stories, map onto that vocabulary instead of making everyone conform.
- Small work drops levels as needed.

## Sizing work to a level

The size of the work sets the level it lives at:

- Something tiny is a **task**, for example one new step in an existing flow.
- Something containing multiple tasks is a **module**, for example a whole new flow or a new integration.
- Something with phases is a **project**, for example a new product, a big feature set, or a new portal, running weeks to around half a year.

Do not split work by type. Treat everything as one kind of feature and ask what this particular piece needs: which level, and which stages apply.
