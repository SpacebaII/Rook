[Rook](../README.md) / [Development journal](README.md) / 07

# Terrain sampling and endpoint verification

**Spatial Intelligence · 2.5–2.6.1**

I disliked seeing an entire squad go prone because of fire in the distance. A section on an exposed crest and an infantryman in dead ground can hear the same engagement. I wanted the simulation to distinguish a pressure event from an actual line of exposure before changing stance or interrupting a move.

**Build 2.5 · Terrain and cover probes**

![Diagnostic points appear around a wall, sandbags and five selected infantry.](../media/07-grid-12.jpg)

At 00:12 the same reported bearing produces blue samples at the tall wall and green samples near the sandbags. The display shows sampled terrain conditions. No movement order follows from opening it.

[Gameplay · 0:16 · MP4 · 2.7 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/07-grid.mp4) · Frames [00:12](../media/07-grid-12.jpg)

![An in-game toggle replaces a sparse survey with a finer cover grid around the same wall and sandbags.](../media/07-grid.webp)

## Sampling visibility, geometry and defilade in Zeus

The 2.5 prototype split the spatial overlay into questions. Selecting a soldier gave the viewer an origin. A group used its leader. The viewer stopped sampling when closed.

| View | What it measured | Where it could mislead |
| --- | --- | --- |
| Land | Local shape such as a dip, ridge or uneven slope | Shape alone says little about exposure from a specific direction. |
| View | Optical obstruction from the eye toward points at 1.60 m | An open ray does not mean the observer noticed a person. |
| Solid and Low | Terrain or physical geometry at 1.60 m and 0.43 m | The engine's geometry check cannot guarantee resistance to every projectile. |
| Cover | Low screening and an opening toward a recent known report | A nearby good sample can disagree with the actor's actual position. |

The cover view used a 9 by 9 grid at 1.5 m spacing. Other views sampled a 15 m radius at 3 m spacing. With no recent report, the cover view waited. This was a diagnostic display for an observer. It could be sparse during movement and did not issue orders.

The inspection routine expands from the center of the grid, admits up to two cells per frame after checking the available budget and uses a fixed reported point. It never follows an unseen actor to keep the display up to date. That lets me inspect the SL’s last report without turning the diagnostic overlay into a tracking system.

## A 17 cm displacement invalidated both samples

At the second tree station, approach A, the checked destination passed both geometric tests. The soldier settled **0.17 m away** and lost both. The result is easy to miss if acceptance is defined as getting within a metre.

![Endpoint scatter chart of twelve surveyed slope starts. Ten retained both checks, one lost its low screen and one was still moving beyond the plot.](../figures/arrivals.png)

The slope series used separately surveyed starts. Ten of twelve retained both checks. One ended with only the upper opening and one was still moving. In the ten original tree and rock approaches, the planner declined seven. A rejected start belongs in the record. Removing it would make the planner look more reliable than it was.

## Extending the search under a fixed query budget

I wanted the squad to consider a distant building or tree line when nothing close made sense. The wider 2.6.1 pass also included terrain depressions. It ran as a fallback, shared the existing probe budget and yielded when the group was busy.

In 28 paired Altis surveys it found candidates in five previously empty searches. Four previously unsuccessful selections produced a choice. Three were 43–44 m out and one was 63 m away. Median elapsed survey time increased from 17.5 to 33 ms including scheduler waits. Client frame rate requires a separate measurement. Nobody walked to those four points in the survey.

**Decision** · Keep selection, route feasibility, actual arrival and the final visibility check separate. A wider search can improve the first stage even when the last three remain uncertain.

**Evidence** · [All 42 recorded arrival rows, including declined starts](../evidence/arrivals.csv). Distances are relative to each request. The wider search was a separate stationary survey.

---

Previous · [Reaction to contact on an exposed road](06-road.md)<br>
Next · [Detection, identification and concealment](08-perception.md)<br>
[Evidence and definitions](../evidence/README.md)
