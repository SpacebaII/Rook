[Rook](../README.md) / Portfolio

# Product direction, simulation design and technical QA

**Independent project · SpacebaII · Arma 3 · December 2026**

I set the design direction for Rook, an AI behavior project for military simulation software. My goal was to make a computer-controlled squad look coordinated when viewed from above and understandable when viewed through the eyes of one member. I used my own playtests to identify failures, define the next experiment and decide which changes deserved another round of testing.

The project runs in Arma 3. It is an independent game mod. The findings apply to the tested simulation. The project has no claim of military adoption, training certification or validation against real personnel.

## How my feedback changed the product

These are retrospective summaries of my playtest notes. Some requests became tested features. Others remain acceptance criteria.

| Iteration | What I liked | What I rejected or questioned | Engineering response |
| --- | --- | --- | --- |
| [V1 combat](../devlog/03-reset.md) | Decision labels made the controller legible. | Rapid state changes appeared to interrupt each other. | Keep observability, stabilize discretionary transitions and test whether the engine actually responds. |
| [2.2 road encounter](../devlog/06-road.md) | The initial reaction and the eventual route through concealment looked credible. | Two actors moved in lockstep and nearly occupied the same point. The patrol remained exposed. | Measure per-actor departures, concurrent participation and verified cover after arrival. Synchronization remains a visual review item. |
| [Formation editor](../devlog/09-editor.md) | Compact, transparent controls kept the world visible. | Static formation icons gave me no useful prediction of actual placement. Reusing one menu for every task added friction. | Introduce terrain-aware endpoint previews, staged edits and explicit commit or cancellation. |
| [Airport encounter](../devlog/10-leadership.md) | The attackers initially spread out and defenders found some shelter. | The leader outran the group. Defenders became passive after the first exchange. | Stress-test cohesion with deliberately delayed followers. Reassess contribution and uncertainty over time. |
| [3.1 and later field tests](../devlog/11-individuals.md) | I saw convincing movement between trees and plausible concealment when a helicopter passed. | Short moves still produced half-turns. Aiming without firing sometimes persisted after the opening. | Separate body heading, displacement, visibility, weapon clearance and projectile events. Retain unresolved cases. |
| [3.2 building approach](../devlog/13-fire.md) | The first exchange looked energetic. | The squad trickled downhill and stopped in a driveway. | Require independently observed entry. Score transfer to different sites and look for coordinated progress during the approach. |

## Selected project contributions

- **Defined and directed** the behavior requirements, iteration priorities and acceptance tests for a squad AI extension spanning perception, terrain evaluation, group coordination and editor controls.
- **Designed a perception evaluation** around unassigned squads at 100–400 m across grass, woodland and low walls. Recorded 30-second identification increased from 32 to 69 of 144 matched crossings in the local 2.7 versus 2.8 comparison. [Trial table](../evidence/crossings.csv)
- **Translated observed movement failures into measurable constraints** on leader separation and individual execution. In a controlled 26-second hold, Direct-mode leader travel fell from 112 m to 24 m. A delayed-medic route also took longer. [Cohesion test](../devlog/10-leadership.md)
- **Specified a terrain-aware formation editing workflow** for Eden and Zeus with preview, per-member adjustment, validation, cancellation and player override. [Interaction design](../devlog/09-editor.md)
- **Directed regression and transfer testing** of a candidate controller across 104 fully observed squads per build and two building suites. Identified a tradeoff between leader survival, automatic rifleman losses and objective completion. [Release assessment](../devlog/14-candidate.md)

## Implementation and attribution

I owned the problem definition, priorities, hands-on gameplay feedback and decisions about scope. I used AI coding assistants, including Codex, Claude and DeepSeek, to help develop and review implementation, test fixtures and analysis. The devlogs were assembled with AI assistance from the project records and my feedback.

The engineering work involved SQF scripting, Arma configuration, HEMTT packaging, Python telemetry analysis and local browser-based review tools. The runtime behavior used game-side rules, state and observations. Development assistants did not make live squad decisions.

[How the test process worked](engineering.md) · [Read the full journal](../devlog/README.md)
