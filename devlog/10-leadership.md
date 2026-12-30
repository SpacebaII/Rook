[Rook](../README.md) / [Development journal](README.md) / 10

# The leader who outran the squad

**Squad intelligence · 2.9**

At the airport I gave one group an assault order and left the other without an objective. I liked the initial spread and slow approach. Then the leader went ahead and the medic arrived much later. The defenders returned fire, some reached the hangar, and the group stayed there until it lost.

The attacking side won my playtest. I still considered the leader's separation a failure. On the other side, holding a position made sense initially. What looked wrong was the absence of a convincing reassessment.

## Give the leader a bounded picture

The 2.9 controller combined a short roster, recent sightings, current assignments and actual separation. A nearby event could reduce confidence in a position. It could not reveal a precise opponent through a wall. A successor inherited a less certain picture and had to reassess.

The system used **hysteresis**. A small change had to persist before it could reverse a decision. Significant losses and direct player instructions could interrupt the plan sooner. A separate optional display showed the current assessment without issuing movement orders.

## Exaggerate the failure on purpose

![Leader travel with the rest of the group held back for 26 seconds. Auto dropped from 82 to 24 metres and Direct from 112 to 24 metres.](../figures/leader.png)

The cleanest diagnostic removed the firefight. Hold everyone except the leader for 26 seconds and measure how far the leader goes. The old leader travelled 82 m under Auto and 112 m under Direct. The revised controller travelled 24 m in both cases. On the ordinary open course both builds completed in 46 seconds.

The same change could cost time. One 164 m route with a delayed medic increased from 54 to 73 seconds. The design question became which delays justified waiting. A productive member, a person receiving care and a stranded follower should not all block the group indefinitely.

## Return to the airport

In a controlled VR version at 195 m, an initial request failed. Another defender reached the low barrier and fired from crouch. The first eventually reached a different point. Later somebody reused a position where a teammate had already been lost. That exposed a gap in local memory.

At the actual Altis airport, defenders moved early and fired intermittently. The attacking leader stalled roughly 110 m short. Six defenders and eight attackers remained alive at 106 seconds. That outcome kept the airport in the test set. One plausible reaction did not resolve the broader problem.

## Budget the reasoning

Work was distributed across scheduled visits to each group. Busy scenes admitted fewer secondary checks. A local 160-AI Altis run recorded a median simulation frequency of 28.8 frames per second. Median time between squad visits increased from 1.56 to 1.67 seconds. A server can keep a similar simulation rate while individual decisions get less frequent. Tracking both made the tradeoff visible.

**Evidence** · The 2.9 course, airport and load-test summaries. These are local simulation measurements. They cannot predict client rendering performance or multiplayer behavior.

---

Previous · [Put the preview where the feet will go](09-editor.md)<br>
Next · [The second exchange](11-individuals.md)<br>
[Evidence and definitions](../evidence/README.md)
