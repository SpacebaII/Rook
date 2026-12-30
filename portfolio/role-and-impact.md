[Rook](../README.md) / Portfolio

# Product direction, simulation design and technical QA

**Independent military simulation project · Arma 3 · December 2026**

I set the design direction for Rook, an AI behavior project for military simulation software. My goal was to make a computer-controlled squad look coordinated when viewed from above and understandable when viewed through the eyes of one member. I used my own playtests to identify failures, define the next experiment and decide which changes deserved another round of testing.

This is an independent game modification. The results describe specific simulated encounters. Military adoption, training certification and validation against real personnel are outside the scope of the work.

## Three examples to review

- [Fire-control diagnostics](../devlog/05-continuity.md) paired projectile impact counters with a soldier-level view. The first test exposed a blocked muzzle path even when the rifleman appeared well positioned from above.
- [Formation editing](../devlog/09-editor.md) turned my tree-line placement criticism into a reversible preview, a validation pass and an explicit transfer of movement authority.
- [Command and control](../devlog/14-candidate.md) matched a single approach to 82 timed screenshots, then checked the feature against separate trials across multiple sites.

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

I owned product direction, playtest evaluation, scope and acceptance decisions. Implementation, test automation, telemetry analysis and preparation of this retrospective were AI-assisted. I used scenario outcomes and direct inspection of individual behavior to decide what to retain or investigate further.

The implementation combined SQF scripting, game configuration, add-on packaging, Python event analysis and local review tooling. The runtime uses game-side state and decision rules. Inference services are outside the game loop.

[How the test process worked](engineering.md) · [Read the full journal](../devlog/README.md)
