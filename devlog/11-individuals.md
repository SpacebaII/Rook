[Rook](../README.md) / [Development journal](README.md) / 11

# Individual fire recovery and casualty awareness

**Movement and individual behavior · 3.0–3.1**

When I switched into some soldiers' views, all I could see was grass. That explained part of the silence. Other soldiers appeared to be watching an opponent for a long time without acting. I liked the initial volume of fire and the occasional dangerous, accurate burst. I wanted the next exchange to make sense without a global accuracy boost.

**Earlier 2.1 drill · Recovery after losing the firing aperture**

![A rifleman changes stance behind a sandbag wall beside a tree.](../media/05-recheck.webp)

At 00:07 a burst clears the sandbags. This earlier 99 m drill illustrates the posture transition later evaluated in 3.1. It predates the six-actor test.

[Gameplay · 0:13 · MP4 · 3.5 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/05-recheck.mp4) · Frames [00:07](../media/05-recheck-07.jpg)

**Evidence boundary.** This is the motion I wanted to preserve. The 3.0 and 3.1 evaluations below use separate event logs. No video of those exact trials was available.

## 3.0 · Lateral error and stance retries

A route follower computed lateral error relative to its assigned side of the axis of advance. With default flexibility, offsets inside a 1.25 m tolerance band required no correction. A constrained route narrowed the band to 0.40 m. Outside that band the controller limited each correction to a fraction of the forward leg, capped at 5 m. That reduced the incentive to turn squarely across the route for a minor spacing error.

For a stationary soldier who lost sight while ducking, the fire-recovery routine could request one kneel against a point he had personally seen during that burst. Repeated posture interruptions introduced a 0.5, 1.4 and then 2.4 second retry delay. The trigger, current target and movement authority stayed with their existing owners.

## 3.1 · Local memory, fatigue and mutual support

An optional move by one person could briefly delay a neighbor. Direct exposure could override that delay. Readiness depended on injury, fatigue, pressure and nearby company. A witness could temporarily avoid a place where a teammate had fallen. A secondhand report arrived later, carried less weight and described a rough area. Receiving that report revealed no attacker.

A witnessed casualty could generate one local report. During the 6.5-second relay window an available witness had to be within 30 m. The receiver retained a lower-weight, approximate observation and could not relay it again. This limited propagation through the squad and preserved the difference between witnessing a casualty and hearing about it.

![Illustrated low-cover cycle from shelter to rechecking, firing and returning. Three of six completed it spontaneously in the recorded test.](../figures/cycle.png)

## Separate spontaneous recovery from a forced interruption

In the low-cover test with no imposed posture changes, three of six tracked actors completed the shelter–fire–return cycle. One fired and stayed down afterward. Two went prone before their first shot. That last pair exposed a circular dependency. A rule that remembers a previously successful shot cannot help someone establish the first one.

A separate controlled interruption let the riflemen shoot once, imposed a single obstruction behind sandbags and handed control back. All six recovered sight, five fired again within 3.5 seconds and three repeated the whole sequence twice. Damage was disabled in both checks. In the interruption test the other group did not fire back.

At a concrete wall four of five tracked soldiers moved to an opening and fired once opposition could respond. None showed a dependable sideways return. This remained an execution problem even when the opening was correctly chosen.

## A covered move and a medical task conflict

On Open Ridge at 200 m, a medic moved 7.3 m while the leader stayed and fired four rounds. By 16.6 seconds the medic was contributing again. That is the kind of sequence I wanted to see more often.

A separate airport run ended with the engine assigning support and treatment actions. After 32 seconds of waiting, Rook ended the assault. The pair remained in care more than 130 m from the objective. The controller had not initiated the medical action. Cancelling the plan did not cancel the engine state.

I limited the first-aid scope to an available teammate requesting routine care during a lull. When a compatible external medical system was active, its AI retained treatment authority. Carrying, dragging, revival and evacuation remained outside this build.

![In-game observer view filled by tall grass and yellow stems.](../media/08-leaves-19.jpg)

*Earlier 2.8 visibility check · The grass that filled my view and the engine’s visibility sample could disagree. That made a silent rifleman difficult to diagnose by camera alone.*

**Evidence** · The 3.1 low-cover, concrete-wall, Open Ridge and airport checks. The controlled interruption and the free exchange have different eligibility conditions and should be reported separately.

---

Previous · [Squad cohesion on the airport approach](10-leadership.md)<br>
Next · [Crew control and the dismount handoff](12-integration.md)<br>
[Evidence and definitions](../evidence/README.md)
