![Rook. AI enhancement for military simulation software. An Arma 3 squad behavior study.](figures/rook.png)

# Rook · An Arma 3 squad AI case study

**[Gameplay and screenshots](media/README.md) · [16 devlogs](devlog/README.md) · [Portfolio brief (PDF)](portfolio/Rook-Case-Study.pdf) · [My role](portfolio/role-and-impact.md) · [Test data](evidence/README.md)**

I watched a squad win an assault and fail my playtest. The squad leader had advanced alone, the medic arrived roughly two minutes later, and the defenders had gone static after reaching a hangar. The outcome concealed a failure of command and control.

Rook is my independent squad AI project for **Arma 3**, a military simulation game. I wanted a patrol to move with a recognizable plan while each soldier retained enough independence to negotiate terrain, regain a sightline or respond to a new order.

I directed the behavior design, ran hands-on playtests and defined the acceptance criteria. The implementation uses local SQF logic for perception, task arbitration and movement requests. AI assistance supported development and analysis. [See the engineering workflow](portfolio/engineering.md).

## Watch the failure that changed the cover test

[![A recorded rifleman rises just enough to clear a sandbag barrier, fires, then ducks.](media/05-wall.webp)](devlog/05-continuity.md)

**Same obstacle, two 100 m trials.** In the first, 13 of 15 rounds hit the sandbags. In the retry shown here, a change in stance produced four target contacts. Eight rounds still struck the bags. Getting to cover, seeing past it and clearing it with the muzzle became separate checks.

[Gameplay · 0:22 · MP4 · 5.8 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/05-wall.mp4) · [See both frames and the server retest](devlog/05-continuity.md)

| Follow the playtest | What to look for |
| --- | --- |
| [Patrol under contact](devlog/06-road.md) | Who leaves the road, who keeps firing and who re-engages after the move. |
| [Marksman at 450 m](devlog/08-perception.md) | Five observers already have a report before the change in posture. |
| [Formation editor](devlog/09-editor.md) | A tree line, five proposed endpoints and the difference between previewing and issuing an order. |
| [Carrier and dismounts](devlog/12-integration.md) | The dismounts take the lead. The projectile log changes how I judged their contribution. |
| [Hillside assault](devlog/14-candidate.md) | Match the SL’s position and the rear of the squad to 82 recorded frames. |

## Three decisions that shaped the project

| What we observed | Decision | Read the evidence |
| --- | --- | --- |
| An early controller fired in only **5 of 18** squad observations. Native AI and an independent reference configuration each recorded 18. | Rebuild around native targeting. The simpler controller also reached 18 of 18. | [First Contact](devlog/03-reset.md) |
| A patrol was visible to the camera but passed through a valley without recognition. | Separate visibility, attention and identification. Compare ordinary squads with no special watch order. | [Perception and camouflage](devlog/08-perception.md) |
| A newer candidate lost fewer leaders but more automatic riflemen. Its single-house result also failed to transfer consistently. | Keep the tested baseline available and investigate role allocation and command ownership. | [Candidate review](devlog/14-candidate.md) |

## Detection at 100–400 m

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

The December 2026 journal contains edited gameplay, captured frames, [design boards](figures/README.md) and selected telemetry. Source code, playable builds and raw recordings remain separate. The findings describe local simulation tests. The project is independent, with no military affiliation or operational validation.

**[Start at Field Test 01](devlog/01-field-test.md)** · [Read the road playtest](devlog/06-road.md) · [Follow the project through the latest prototype](devlog/README.md)
