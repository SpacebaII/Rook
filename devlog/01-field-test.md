[Rook](../README.md) / [Development journal](README.md) / 01

# Isolating contact, casualty response and blast effects

**Field Test 01 · 0.3**

I wanted to be able to watch an encounter from above, switch to a single soldier and still understand why that soldier moved. That became the product test for Rook, an independent AI enhancement project built inside Arma 3. A squad could win and still fail that test.

A single engagement could expose several failure modes at once. A delayed path request changed a rifleman’s position, which changed line of sight, which changed every subsequent decision. To isolate the first fault I needed fresh units, a repeatable stimulus and a known camera position.

![Whiteboard reconstruction of the loop from observation through isolation and instrumentation to a regular squad retest.](../figures/loop.png)

## Test design · three isolated squads

Field Test 01, build 0.3.0, used a fixed camera and **three independent seven-person squads**. A fresh group started each case so the first group's injuries and ammunition could not affect the next one. The same scenario could be loaded with a baseline package.

| Cue introduced by the scenario | Behavior left to the game and controller | What the recording showed |
| --- | --- | --- |
| A range dummy and a pressure cue applied to three members | Whether anyone moved and where | Rook actors headed toward opposite barriers. The dummy was unarmed. |
| One rifleman received an injury reading of 0.53 | Whether a helper took the task and treatment occurred | The leader used smoke, a medic accepted the task and the reading reached zero about 12 seconds later. |
| A single explosive impact | Posture, pressure and survival | Two baseline actors and five Rook actors were alive at the final sample. |

**Build 0.3 · Casualty response**

![Fixed overhead views compare the same injury cue in separate seven-man squads.](../media/01-casualty.webp)

At 00:03 both damage readouts show 0.53. Watch the medic close on the casualty at right. By 00:15 smoke obscures the treatment and the right-hand readout has reached zero.

[Gameplay · 0:20 · MP4 · 5.1 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/01-casualty.mp4) · Frames [00:03](../media/01-casualty-03.jpg) · [00:15](../media/01-casualty-15.jpg)

The split screen aligns two independent runs. The damage values are annotations derived from the event trace. The clip starts at the casualty cue, 19 seconds into the archived film.

## Damage scaling confounded the survival comparison

The apparent survival advantage was tempting. But the early package also exposed a damage multiplier for qualifying impacts, with a default of 0.55. Between that difference and just one recorded run per condition, the footage could not isolate the contribution of decision-making. I would leave that survival comparison out of a performance claim.

The injury case was easier to interpret. In the Rook trace the first injured sample was at 17.114 seconds and the first zero reading was at 28.856. The equivalent baseline trace ended with the injury still present. That established one observable sequence. It did not establish a treatment success rate or a general evacuation capability.

## Separate the assignment from its execution

The first controller estimated pressure from recent events, limited concurrent movement and issued time-limited assignments. The engine executed locomotion, weapon handling and treatment. I wanted a trace that distinguished accepting the casualty task, reaching the wounded rifleman and changing his injury state. Only the last event established treatment in this test.

I kept the fixed-camera comparison and the ability to inspect an individual. Later tests moved beyond a single end count and started recording the stages between a decision and its result.

**Evidence** · [Six scenario summaries](../evidence/field-test.csv). The separate cinematic demonstration used a staged opening and is excluded from these comparisons.

---

Next · [Footwork, route following and formation interval](02-footwork.md)<br>
[Evidence and definitions](../evidence/README.md)
