[Rook](../README.md) / [Development journal](README.md) / 16

# Movement control test plan

**Proposed movement lab**

**Status · Design brief only.** No implementation or test results are claimed here.

My last request was deliberately basic. Could we make a group walk a circle, crouch together on a cue, then run a zigzag without losing control of its route? I wanted a repeatable way to separate a wrong decision from a movement the engine could not execute.

![Eight infantrymen in a controlled low-carry step exercise on flat ground.](../media/16-raw.jpg)

*Historical control · The original Patrol 02 recording placed eight soldiers on a test grid. The proposed trajectory tests have no gameplay capture yet.*

[Review the eight-direction exercise](02-footwork.md) · [Gameplay · 0:22 · MP4 · 3.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/02-footwork.mp4)

![Proposed drills for walking a circle, changing stance on cue and running a zigzag. These are reference paths only.](../figures/control.png)

## Path error, heading error and command authority

A planner can choose a reasonable destination and still create a bad-looking turn. The next experiment should record the requested trajectory, the observed trajectory and the identity of the component currently allowed to move the actor. A route error and an ownership error need different fixes.

## Proposed run sequence

| Stage | Hold constant | Change | Record |
| --- | --- | --- | --- |
| One actor, flat ground | Starting heading, equipment and speed | Travel direction and radius | Heading error, radial error and distance travelled |
| One actor, changing state | Route and cue location | Standing, crouching and speed transitions | Time to observed stance, overshoot and unintended stops |
| A small group | Reference track and start order | Member count and spacing | Nearest-neighbor distance, separation and phase drift |
| Interruptions | Same path and actors | Stop, replace destination, change leader | Time to release, stale commands and route reacquisition |
| Transfer | Reuse the same acceptance definitions | Road, mild slope and narrow obstacle | Error distribution by surface, route failures and recovery time |

## Acceptance metrics

**Position.** Plot actual samples over the intended track. For the circle, measure the absolute difference between observed radius and the requested radius. Report the median and 95th percentile. A single final coordinate can hide an entire bad lap.

**Facing.** Compare the body direction to the requested facing throughout the turn. Keep travel direction separate. A sideways step should not be penalized merely for moving in a different direction than the actor faces.

**Authority.** Insert a fresh player order at several points during the maneuver. Require zero stale route reissues after the handoff. A soldier who has correctly yielded control should leave the old performance calculation.

**Perception of motion.** Review one overhead view and one actor-level view at normal speed. Include a typical attempt and a failure. A low average positional error cannot excuse a visible half-turn on every correction.

The first runs should establish the unmodified engine's error envelope. Choose and freeze tolerances before evaluating the candidate on different terrain. Keep an opt-out path if a transition cannot be controlled reliably. Cloud training, character personalities and extra traversal mechanics remain outside this experiment.

The design goal has stayed consistent since [the original directional test](02-footwork.md). Give the squad planner motion primitives whose limits we can describe, then decide which decisions the planner can responsibly make.

---

Previous · [Shared squad state and a stale movement order](15-shared-state.md)<br>
Return to the [case study](../README.md)<br>
[Evidence and definitions](../evidence/README.md)
