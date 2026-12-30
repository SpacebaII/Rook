[Rook](../README.md) / [Development journal](README.md) / 02

# Footwork, route following and formation interval

**Patrol to Motor · 0.4–0.8**

A soldier moving sideways should be able to keep looking in the same direction. A patrol should also be able to adjust its spacing without bringing the whole route to a stop. Those two expectations sound related. They fail at different levels of the system.

## Separating displacement from body heading

Patrol 02 isolated eight directions with the rifle lowered and ready. Each actor started with a known heading. The observer measured displacement, travel direction and final heading independently. A soldier could travel west while continuing to face north.

**Build 0.4 · Eight axes of movement**

![Eight infantrymen step away from marked origins, first at low carry and then at the ready.](../media/02-footwork.webp)

Compare the forward displacement at 00:06 and 00:17. The crosses mark the starting points. The original review runs at 0.67× speed.

[Gameplay · 0:22 · MP4 · 3.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/02-footwork.mp4) · Frames [00:06](../media/02-footwork-06.jpg) · [00:17](../media/02-footwork-17.jpg)

![Endpoint plot of eight directional steps in each posture. Low carry advanced 1.64 m forward versus 0.83 m with a ready rifle.](../figures/steps.png)

All 16 endpoints preserved the starting heading. Forward displacement almost halved when the rifle was ready. Across all directions the measured distances ranged from 0.58 to 1.64 m. In a separate crowded halt, a left step increased the nearest gap from 1.94 to 2.67 m while heading stayed at 8.03 degrees.

That gave us a usable small motion. It left two questions open. Would the engine select the same animation when another command was active? Would the actor turn partway through a step and then turn back before the final sample? Both matter to a player watching at normal speed.

## Commanded interval and measured separation

Patrol 03 used five seven-person squads on changing ground. In a Kavala stop the display showed a desired 5.8 m longitudinal interval. The closest observed pair was about 3.7 m apart during one recorded hold and about 1.8 m in a separate server check. The display described a formation parameter. The player saw the distance between two actual people.

**Build 0.5 · Interval at a junction**

![A street patrol halts with the point man and squad leader near the same curb.](../media/02-patrol-06.jpg)

At 00:06 compare the point man with the medic and the automatic rifleman. A prescribed interval along the route leaves lateral separation unresolved.

[Gameplay · 0:17 · MP4 · 3.7 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/02-patrol.mp4) · Frames [00:06](../media/02-patrol-06.jpg)

I wanted the squad leader (SL) to assign each rifleman a place relative to the route. If the fifth man detoured around a tree, the seventh should still have a usable reference. A chain of exact offsets could propagate that disturbance down the file. A tolerance band around each position would allow the formation to flex without a stream of diagonal corrections.

## Transferring the test to a vehicle column

The 0.6 command preview explored who owned an action. Mobility 0.7 split obstacle handling, ladder access and driving into separate exercises. Two runs put a vehicle column through a 235 m course with a 21 m requested gap. Both ended with reported gaps of 20 and 22 m. A low wooden fence and a concrete wall also produced different responses. The course was controlled and quiet. Dense traffic, interruptions and live combat remained open.

![Overhead view of a vehicle column on a flat test surface.](../media/02-column.jpg)

*Mobility 0.7 · The column exercise tested longitudinal interval on a controlled route. The infantry spacing test used different geometry and acceptance criteria.*

Motor 0.8 then tried a multi-vehicle group under one order. The later infantry work deliberately narrowed its scope again. When two controllers can change the same destination, adding more maneuvers makes it difficult to determine who is responsible for a bad turn.

**What I kept** · Directional movement, role-aware spacing and the idea of testing a single actor before a whole formation. The final-heading check alone was too weak to retire the short-turn problem.

**Evidence** · [All sixteen measured steps](../evidence/footwork.csv). The patrol and vehicle results come from the Patrol 02, Changing Ground and Mobility field notes.

---

Previous · [Isolating contact, casualty response and blast effects](01-field-test.md)<br>
Next · [Target acquisition and a first-shot regression](03-reset.md)<br>
[Evidence and definitions](../evidence/README.md)
