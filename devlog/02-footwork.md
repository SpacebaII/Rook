[Rook](../README.md) / [Development journal](README.md) / 02

# A short step is a control problem

**Patrol to Motor · 0.4–0.8**

A soldier moving sideways should be able to keep looking in the same direction. A patrol should also be able to adjust its spacing without bringing the whole route to a stop. Those two expectations sound related. They fail at different levels of the system.

## The smallest useful movement test

Patrol 02 isolated eight directions with the rifle lowered and ready. Each actor started with a known heading. The observer measured displacement, travel direction and final heading independently. A soldier could travel west while continuing to face north.

![Endpoint plot of eight directional steps in each posture. Low carry advanced 1.64 m forward versus 0.83 m with a ready rifle.](../figures/steps.png)

All 16 endpoints preserved the starting heading. Forward displacement almost halved when the rifle was ready. Across all directions the measured distances ranged from 0.58 to 1.64 m. In a separate crowded halt, a left step increased the nearest gap from 1.94 to 2.67 m while heading stayed at 8.03 degrees.

That gave us a usable small motion. It left two questions open. Would the engine select the same animation when another command was active? Would the actor turn partway through a step and then turn back before the final sample? Both matter to a player watching at normal speed.

## The formation label concealed a different issue

Patrol 03 used five seven-person squads on changing ground. In a Kavala stop the display showed a desired 5.8 m longitudinal interval. The closest observed pair was about 3.7 m apart during one recorded hold and about 1.8 m in a separate server check. The display described a formation parameter. The player saw the distance between two actual people.

My preference was a recognizable shape that could bend around a curb or tree. I also wanted the seventh member to know the intended area independently of whether the fifth or sixth person had caught up. That led to a later requirement for individual assignments and tolerance around them. Correcting every small error created visible diagonal steps and pauses.

## Where the experiment widened

The 0.6 command preview explored who owned an action. Mobility 0.7 split obstacle handling, ladder access and driving into separate exercises. Two runs put a vehicle column through a 235 m course with a 21 m requested gap. Both ended with reported gaps of 20 and 22 m. A low wooden fence and a concrete wall also produced different responses. The course was controlled and quiet. Dense traffic, interruptions and live combat remained open.

Motor 0.8 then tried a multi-vehicle group under one order. The later infantry work deliberately narrowed its scope again. When two controllers can change the same destination, adding more maneuvers makes it difficult to determine who is responsible for a bad turn.

**What I kept** · Directional movement, role-aware spacing and the idea of testing a single actor before a whole formation. The final-heading check alone was too weak to retire the short-turn problem.

**Evidence** · [All sixteen measured steps](../evidence/footwork.csv). The patrol and vehicle results come from the Patrol 02, Changing Ground and Mobility field notes.

---

Previous · [The first test had three squads](01-field-test.md)<br>
Next · [When thirteen squads stayed silent](03-reset.md)<br>
[Evidence and definitions](../evidence/README.md)
