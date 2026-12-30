![Rook. AI enhancement for military simulation software. Arma 3 development journal by SpacebaII.](figures/rook.png)

# Rook · An Arma 3 squad AI case study

**[Portfolio brief (PDF)](portfolio/Rook-Case-Study.pdf) · [My role](portfolio/role-and-impact.md) · [16 devlogs](devlog/README.md) · [Design boards](figures/README.md) · [Test data](evidence/README.md)**

I watched a squad win a fight and still considered the test a failure. Its leader had advanced alone, the medic arrived much later, and the opposing group had stopped adapting. The result screen missed everything I wanted to fix.

Rook is my independent project to make AI-controlled squads behave coherently in **Arma 3**, a military simulation game. My design goal is simple to describe. From above, I should be able to understand the group's plan. From one soldier's point of view, I should be able to understand why that person moved, waited or lost sight of someone.

I directed the design, playtested builds, identified failure cases and set acceptance criteria. AI coding assistants supported implementation and analysis. The runtime uses local game logic. [Read how the engineering process worked](portfolio/engineering.md).

## Three decisions that shaped the project

| What we observed | Decision | Read the evidence |
| --- | --- | --- |
| An early controller fired in only **5 of 18** squad observations. Stock Arma and LAMBS each recorded 18. | Rebuild around native targeting. The simpler controller also reached 18 of 18. | [First Contact](devlog/03-reset.md) |
| A patrol was visible to the camera but passed through a valley without recognition. | Separate visibility, attention and identification. Compare ordinary squads with no special watch order. | [Perception and camouflage](devlog/08-perception.md) |
| A newer candidate lost fewer leaders but more automatic riflemen. Its single-house result also failed to transfer consistently. | Keep the tested baseline available and investigate role allocation and command ownership. | [Candidate review](devlog/14-candidate.md) |

## The change you can see

I wanted a formation command to show where the people would actually go. The editor design moved the preview onto the terrain, kept edits reversible and let a live player order take priority. This is a reconstructed design sketch.

[![Six current soldier locations linked to proposed destinations with a marker adjusted away from a tree.](figures/placement.png)](devlog/09-editor.md)

[Explore the editor workflow](devlog/09-editor.md) · [See which feedback changed an iteration](portfolio/role-and-impact.md)

## The result that needs context

In the local comparison, unassigned squads identified someone within 30 seconds in **32 of 144** crossings on 2.7 and **69 of 144** on 2.8. At 400 m only six of 36 passed in the newer build. The result was strongest at intermediate ranges.

[![Identification counts out of 36 crossings at each of four ranges for 2.7 and 2.8.](figures/perception.png)](evidence/crossings.csv)

[Inspect the matched observations](evidence/crossings.csv) · [Read the measurement rules](evidence/README.md#terrain-and-perception)

## Where the work stands

| Stage | Status |
| --- | --- |
| [3.2](devlog/13-fire.md) | Packaged local playtest baseline. |
| [3.2.5](devlog/14-candidate.md) | Development candidate. Role and transfer results were mixed. |
| [3.2.6](devlog/15-shared-state.md) | Experimental shared memory. The final live regression run was interrupted. |
| [Movement control lab](devlog/16-control.md) | Proposed. Isolate movement accuracy and command handoff before adding more decisions. |

The journal reconstructs the December 2026 work from the first packaged field test. This repository contains documentation, original diagrams and selected simulation measurements. The playable mod, implementation source and third-party assets remain separate. The results describe local game behavior. This is an independent portfolio project with no military affiliation or operational validation.

**[Start at Field Test 01](devlog/01-field-test.md)** · [Read the road playtest](devlog/06-road.md) · [Follow the project through the latest prototype](devlog/README.md)
