[Rook](../README.md) / [Development journal](README.md) / 15

# Shared squad state and a stale movement order

**Shared memory prototype · 3.2.6**

The appeal of a shared squad picture was that the leader could reason about several people at once. I wanted the leader to know who was occupied, who was closing the gap and whose information had gone stale. A shared view also creates a risk. If one component mistakes a past command for a live instruction, every decision built on that assumption can be wrong.

## A bounded blackboard at squad level

The 3.2.6 experiment used a **blackboard architecture**. A group-local record summarized observations from existing updates. Eligible groups were capped at 16 actors. The history retained up to eight snapshots and discarded old report notes after 18 seconds. A leader change under the same order could preserve recent context, while progress had to be recalculated relative to the new leader.

![Whiteboard of local observations flowing to a bounded group record and leader review, with a separate player-order invalidation path.](../figures/board.png)

The design separated observing, advising and commanding. An observer-only mode could collect the same assessment without using it to modify a plan. The board stored evidence about pressure without turning it into an exact enemy position. A new task invalidated the old movement context.

The board reused the existing leader update and stored summaries of recent observations. At the point of use, a reader checked task identity and the current command owner. A report could modify an assessment. It could never transfer authority over a subordinate’s route.

## Incident review · A living member disappeared from the team

One failing VR case looked like a personnel problem. The soldier was still alive. When instructed to rejoin, the engine could expose a copy of the leader's destination. The controller had to tell three things apart.

1. Membership in the current team.
2. The route the engine was currently reporting.
3. Permission for Rook to replace that route.

| Simulation clock | Recorded transition |
| ---: | --- |
| 41.403 s | The actor returned to the group. |
| 43.704 s | The observer recognized the copied destination. |
| 53.480 s | Membership was lost while that destination persisted, 12.077 seconds after rejoining. |

A later reproduction exposed a second ordering issue. The leader advanced at 57.205 seconds. At 57.454 seconds the previous destination surfaced on the follower. A comparison against the leader's current point alone would reject it.

The prototype correction recognizes a narrowly matched previous route for membership only. It checks group, order, leader and destination. A changed command retires the observation. Matching a previous destination cannot authorize a new move. This matters because a player may have given a different command in the intervening time.

**Why a camera could miss this.** The engine’s follow action could return the leader’s previous movement destination after the subordinate had rejoined. The copy remained visible for longer than the original grace period. Removing the member from the roster and taking over his route would both be wrong. The revised check kept the member accounted for while leaving external movement authority intact.

**Recording status.** The incident survives as a timestamped trace. The [earlier formation recording](09-editor.md) shows the player-facing action that a valid override must preserve. The [last recorded hillside sequence](14-candidate.md) predates this prototype. Neither recording demonstrates a successful 3.2.6 fix.

## Regression coverage and outstanding verification

In two four-lane scripted handoff runs, both uninterrupted groups reached the objective each time. The other two lanes yielded to a new waypoint and a direct destination. Those were scripted local checks. They do not measure a human's input latency or certify every Zeus action.

A separate four-hillside attempt verified two entries. In the single-house attempt, seven attackers remained and the median actor was still 125.63 m from the goal at the final sample. Activity and progress had diverged again.

The final synthetic check passed 17 cases. The full adaptive-team rerun stopped before completion. **The last change is unverified in that live scenario.** Nothing from this branch replaced the packaged baseline.

**Engineering decision** · A shared model is useful only if it accurately represents ownership. The next experiment removes opponents entirely to isolate control and movement.

**Evidence** · The handoff trace, the delayed-follow reproduction, the local scripted order tests and the interrupted final run. See the [verification boundary](../evidence/README.md#shared-memory).

---

Previous · [Squad leader survival and transfer across terrain](14-candidate.md)<br>
Next · [Movement control test plan](16-control.md)<br>
[Evidence and definitions](../evidence/README.md)
