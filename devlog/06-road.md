[Rook](../README.md) / [Development journal](README.md) / 06

# A road fight that looked wrong

**Squad Command to Road Trials · 2.2–2.4**

The most useful design review of 2.2 came from an ordinary game. I placed a VDV squad on a road opposite a US Army squad. The American side opened fire. The patrol dropped, returned fire and used its grenade launchers. The opening felt convincing.

Then the patrol drifted toward bushes and stayed on the road. The American squad sent two people around the side. They found a useful route, but they sprinted, knelt, turned and fired in almost perfect synchrony. They landed close enough together that the repetition drew my attention away from the encounter.

These are my playtest impressions. There was no shot trace from that game. My estimate of roughly two minutes exposed and my impression that a building 30–50 m away might have helped were prompts for investigation. The test did not establish that the building was reachable or safe.

## Translating criticism into acceptance criteria

| What I wanted to keep | What broke the illusion | Testable requirement |
| --- | --- | --- |
| Immediate response | Little follow-through after the opening | Start the clock at opposing fire and track the first reply separately from later participation. |
| Movement through concealment | Two people appeared locked to the same movement cycle | Track individual displacement and which teammate remained active during a crossing. |
| A squad changing position together | A bush looked reassuring from above | Measure physical screening at the assigned destination and a subsequent nearby shot. |

![Sketch of the three observations in the road experiment. A teammate fires while someone moves and the mover fires near the exit.](../figures/road.png)

## What actually changed in the replayed scenario

The 2.3 and 2.4 comparison used ten separate encounters per build, five at Hill Road and five at Tree Bend. Each patrol started with eight members. We followed the original roster for the first 30 seconds.

| Observed event | 2.3 | 2.4 |
| --- | ---: | ---: |
| First sustained exits | 56 | 60 |
| A teammate fired during the exit | 37 | 46 |
| Mover fired near the exit within eight seconds | 13 | 22 |
| Both events on that exit | **8** | **16** |
| Assigned moves with a recent screen and later shot | **5 / 48** | **4 / 41** |

The two counts answer different questions. A patrol member could keep fighting after moving to a different place than the one selected by the controller. The first measure would give credit and the last one would fail. Even the stronger sequence could occur by coincidence. It did not prove that the leader coordinated the timing.

## An intervention we rolled back

Disabling automatic pursuit in the ordinary road response slowed the first reply. We dropped that change. Another pilot showed the group's only gunner was repeatedly among the first to move. The leader could briefly defer one movement offer if the gun was loaded, an opening existed and other people could move. In five short Hill Road pilots, the gunner appeared among the first three movers once, down from five times. That was a selection check, separate from the main comparison.

At ten seconds the newer build had fewer deaths, 7 versus 13, but more members still on the road, 25 versus 16. By 30 seconds five remained on the pavement in each condition. I would keep the more connected movement and continue testing hesitation, destination quality and the visible timing of pairs.

**Evidence** · [Road outcomes and assigned moves](../evidence/road.csv) · [How the two denominators work](../evidence/README.md#road-crossings). The original playtest informed the design. The controlled scenarios used different encounters.

---

Previous · [What the sandbags caught](05-continuity.md)<br>
Next · [What 17 cm changed at a tree](07-terrain.md)<br>
[Evidence and definitions](../evidence/README.md)
