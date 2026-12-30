[Rook](../README.md) / [Development journal](README.md) / 13

# Fire control and building entry

**Fire and movement · 3.2**

I watched a soldier leave a tree line, use an isolated tree and then cross to the rest of the group. I liked that movement. The more important criticism was that he had become separated in the first place.

On another small correction, a soldier turned away, ran a few steps and turned back. An assault down a hill had a strong initial exchange, then long silences and a trickle of movement. At the building, people went prone in the driveway. The destination was close. The task was unfinished.

## Recorded 3.2 approach · Altis

| 7.24 s · Eight attackers | 15.34 s · Six attackers |
| --- | --- |
| ![The section advances past rocks above the objective.](../media/13-old-018.jpg) | ![A wider view shows the section spread across the slope.](../media/13-old-039.jpg) |

![Two remaining attackers separated on the slope above the objective.](../media/13-old-113.jpg)

*57.09 s · Two attackers remained. The range readings were 140 and 141 m to the objective. Equal ranges did not establish that the pair were close together.*

This diagnostic capture ended at 70.04 seconds. Four defenders were still alive in the three images above. I excluded the incomplete run from the scored building trials. The driveway account came from my separate playtest.

![Sketch distinguishing arrival outside, a single interior sample, and repeated evidence inside plus order completion.](../figures/entry.png)

## Fire-mode eligibility and temporary aim penalties

The fire-control profile separated role-specific mode selection from aim response. A supported weapon could use a compatible primary fire mode and a role-dependent delay. The shooter still needed ammunition, permission and a valid observation. I kept those checks independent so a quiet rifleman could be diagnosed without first changing dispersion.

**Native** kept the starting aiming skill. **Light**, the in-game default, allowed a temporary reduction while recovering from motion or pressure. Stronger and custom responses could reduce it further. The design capped recovery at the existing baseline and yielded to native suppression. The percentage controls an engine skill parameter. Actual hit probability depends on the shot.

For a quiet soldier, the controller could try a higher view of recently observed ground, then check for fresh personal evidence. A bounded reminder could refer to the same target. The engine retained aiming, recoil, ballistics and trigger execution. A group report by itself could not authorize a shot.

## Directional steps and the building completion predicate

Eligible short upright corrections could request a directional step. Prone movement, an existing speed constraint, longer paths and building entry retained normal routing. An engine transition to prone could still defeat the request. The early [footwork test](02-footwork.md) had shown the motion was possible. My playtest showed why that result could not guarantee a natural transition during contact.

For supported buildings the new task had to see an actor inside before completion. The later observer used a stricter criterion again, requiring repeated independent interior evidence and a corresponding order end. Entering one room leaves the state of the remaining rooms unknown.

## Baseline results and the comparison contract

Two long approaches with defenders fell short in the initial flat checks. The first four Altis hillsides produced three entries. At the stone house, the successor continued moving after a leadership change, but a long quiet period remained. The separate repeated comparison in the next chapter uses its own sample.

That is where I drew the line between a playable **3.2 baseline** and the next candidate. The immediate need was better coordination and follow-through. For the next comparison, the loadouts, starting skill, damage model and default aim response stayed fixed. Otherwise changes in shooting would confound the leadership experiment.

**Evidence** · The packaged 3.2 controls and scenario notes, plus the subsequent [verified-entry protocol](../evidence/README.md#hillside-entry). The public repository documents the project and contains no playable package.

---

Previous · [Crew control and the dismount handoff](12-integration.md)<br>
Next · [Squad leader survival and transfer across terrain](14-candidate.md)<br>
[Evidence and definitions](../evidence/README.md)
