[Rook](../README.md) / [Development journal](README.md) / 01

# The first test had three squads

**Field Test 01 · 0.3**

I wanted to be able to watch an encounter from above, switch to a single soldier and still understand why that soldier moved. That became the product test for Rook, an independent AI enhancement project built inside Arma 3. A squad could win and still fail that test.

The first question was how to see the behavior at all. A long scenario made a good demonstration. It made a poor diagnostic tool. Once one person fell behind, every later decision happened in a different situation.

![Whiteboard reconstruction of the loop from observation through isolation and instrumentation to a regular squad retest.](../figures/loop.png)

## Three different questions in one scene

Field Test 01, build 0.3.0, used a fixed camera and **three independent seven-person squads**. A fresh group started each case so the first group's injuries and ammunition could not affect the next one. The same scenario could be loaded with a baseline package.

| Cue introduced by the scenario | Behavior left to the game and controller | What the recording showed |
| --- | --- | --- |
| A range dummy and a pressure cue applied to three members | Whether anyone moved and where | Rook actors headed toward opposite barriers. The dummy was unarmed. |
| One rifleman received an injury reading of 0.53 | Whether a helper took the task and treatment occurred | The leader used smoke, a medic accepted the task and the reading reached zero about 12 seconds later. |
| A single explosive impact | Posture, pressure and survival | Two baseline actors and five Rook actors were alive at the final sample. |

## The most persuasive number was the least useful one

The apparent survival advantage was tempting. But the early package also exposed a damage multiplier for qualifying impacts, with a default of 0.55. Between that difference and just one recorded run per condition, the footage could not isolate the contribution of decision-making. I would leave that survival comparison out of a performance claim.

The injury case was easier to interpret. In the Rook trace the first injured sample was at 17.114 seconds and the first zero reading was at 28.856. The equivalent baseline trace ended with the injury still present. That established one observable sequence. It did not establish a treatment success rate or a general evacuation capability.

## How this changed development

The early controller estimated pressure from recent events, restricted simultaneous movement and made temporary assignments. The simulation retained responsibility for the actual movement, firing and treatment. That boundary became central to debugging. If the controller requested an action, the next question was whether the engine executed it.

I kept the fixed-camera comparison and the ability to inspect an individual. Later tests moved beyond a single end count and started recording the stages between a decision and its result.

**Evidence** · [Six scenario summaries](../evidence/field-test.csv). The separate cinematic demonstration used a staged opening and is excluded from these comparisons.

---

Next · [A short step is a control problem](02-footwork.md)<br>
[Evidence and definitions](../evidence/README.md)
