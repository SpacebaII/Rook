[Rook](../README.md) / [Development journal](README.md) / 10

# Squad cohesion on the airport approach

**Squad intelligence · 2.9**

I gave one squad an assault task at the airport and left the opposing squad unassigned. I liked the initial dispersion and the defenders’ move from the apron toward the hangar. Then the attacking SL pushed well ahead. The medic arrived roughly two minutes later. The defenders returned fire but never appeared to reassess the position.

The attacking side won my playtest. I still considered the leader's separation a failure. On the other side, holding a position made sense initially. What looked wrong was the absence of a convincing reassessment.

![An infantryman stands in a hangar doorway while other characters are visible across the apron.](../media/10-apron.jpg)

*Terrain reference · This later lighting test shows the contrast between a hangar interior and the exposed apron. No recording of the original airport playtest is included.*

**Earlier 2.3 assault · Reading formation depth**

![A ground camera follows separated infantry moving across open ground toward a road.](../media/10-interval-06.jpg)

At 00:06 follow the near soldier and look for the soldiers moving closer to the road. The change of viewpoint at 00:16 makes depth harder to judge. This earlier exercise illustrates the spatial problem addressed in 2.9.

[Gameplay · 0:22 · MP4 · 5.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/10-interval.mp4) · Frames [00:06](../media/10-interval-06.jpg) · [00:16](../media/10-interval-16.jpg)

The 2.9 result below comes from instrumented trials. This earlier footage illustrates the camera problem. A ground view can make one distant teammate look close enough to support the SL.

## Squad assessment and intent arbitration

The 2.9 controller combined a short roster, recent sightings, current assignments and actual separation. A nearby event could reduce confidence in a position. It could not reveal a precise opponent through a wall. A successor inherited a less certain picture and had to reassess.

The system used **hysteresis**. A small change had to persist before it could reverse a decision. Significant losses and direct player instructions could interrupt the plan sooner. A separate optional display showed the current assessment without issuing movement orders.

The SQF controller separated the squad assessment from the movement request. The first pass returned a proposed state, action, reason and condition for review. A second pass resolved that proposal against the active order and recent history. The movement layer renewed only the next leg. It also checked physical separation so a soldier advancing on a parallel street could not count as close support merely by being nearer the objective.

## Isolating leader overextension

![Leader travel with the rest of the group held back for 26 seconds. Auto dropped from 82 to 24 metres and Direct from 112 to 24 metres.](../figures/leader.png)

The cleanest diagnostic removed the firefight. Hold everyone except the leader for 26 seconds and measure how far the leader goes. The old leader travelled 82 m under Auto and 112 m under Direct. The revised controller travelled 24 m in both cases. On the ordinary open course both builds completed in 46 seconds.

The same change could cost time. One 164 m route with a delayed medic increased from 54 to 73 seconds. The design question became which delays justified waiting. A productive member, a person receiving care and a stranded follower should not all block the group indefinitely.

## Transfer from the range to the airfield

In a controlled VR version at 195 m, an initial request failed. Another defender reached the low barrier and fired from crouch. The first eventually reached a different point. Later somebody reused a position where a teammate had already been lost. That exposed a gap in local memory.

At the actual Altis airport, defenders moved early and fired intermittently. The attacking leader stalled roughly 110 m short. Six defenders and eight attackers remained alive at 106 seconds. That outcome kept the airport in the test set. One plausible reaction did not resolve the broader problem.

## Scheduler latency at 160 AI

Work was distributed across scheduled visits to each group. Busy scenes admitted fewer secondary checks. A local 160-AI Altis run recorded a median simulation frequency of 28.8 frames per second. Median time between squad visits increased from 1.56 to 1.67 seconds. A server can keep a similar simulation rate while individual decisions get less frequent. Tracking both made the tradeoff visible.

**Evidence** · The 2.9 course, airport and load-test summaries. These are local simulation measurements. They cannot predict client rendering performance or multiplayer behavior.

---

Previous · [Formation placement and player command authority](09-editor.md)<br>
Next · [Individual fire recovery and casualty awareness](11-individuals.md)<br>
[Evidence and definitions](../evidence/README.md)
