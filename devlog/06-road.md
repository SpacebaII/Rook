[Rook](../README.md) / [Development journal](README.md) / 06

# Reaction to contact on an exposed road

**Squad Command to Road Trials · 2.2–2.4**

In my 2.2 playtest I placed a dismounted patrol on a road opposite a rifle squad. The squad initiated contact. The patrol dropped prone, returned fire and used its underbarrel grenade launchers. I liked the immediate reaction to contact. Sustained participation after the opening volley was much less convincing.

The patrol drifted toward bushes that gave it concealment but little apparent protection. Two soldiers on the opposing flank found a useful route. Their bounds looked mechanical. They sprinted, knelt, turned and fired almost in unison, ending within a few steps of each other. I wanted to keep the route choice and change the timing and spacing.

These are my playtest impressions. There was no shot trace from that game. My estimate of roughly two minutes exposed and my impression that a building 30–50 m away might have helped were prompts for investigation. The test did not establish that the building was reachable or safe.

**Build 2.2 · Patrol interval before contact**

![Overhead footage shows a squad moving along both sides of a walled road.](../media/06-patrol-04.jpg)

At 00:04 compare the longitudinal gaps on opposite sides. This non-contact patrol establishes the visual reference for spacing.

[Gameplay · 0:14 · MP4 · 3.3 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/06-patrol.mp4) · Frames [00:04](../media/06-patrol-04.jpg)

**Recording scope.** The original encounter survives in my playtest notes. The clips below are separate, staged regression scenarios. Their timings cannot reconstruct that encounter.

## Patrol spacing, supporting fire and re-engagement

| What I wanted to keep | What broke the illusion | Testable requirement |
| --- | --- | --- |
| Immediate response | Little follow-through after the opening | Start the clock at opposing fire and track the first reply separately from later participation. |
| Movement through concealment | Two people appeared locked to the same movement cycle | Track individual displacement and which teammate remained active during a crossing. |
| A squad changing position together | A bush looked reassuring from above | Measure physical screening at the assigned destination and a subsequent nearby shot. |

**Build 2.3 · Contact on the road**

![An overhead view cuts to the near shoulder as a moving soldier passes prone squad members.](../media/06-rail.webp)

At 00:07 follow the men on the near shoulder. At 00:16 the low camera shows a mover crossing in front of a prone rifleman. The guardrail is a landmark. This take does not establish ballistic protection.

[Gameplay · 0:20 · MP4 · 5.4 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/06-rail.mp4) · Frames [00:07](../media/06-rail-07.jpg) · [00:16](../media/06-rail-16.jpg)

**Build 2.4 · Leaving the carriageway**

![An oblique view follows individual soldiers leaving the road during contact.](../media/06-exit-11.jpg)

Compare 00:11 and 00:20. The near-side element opens its interval while people remain on the far side. The trace is needed to establish who fired during each move.

[Gameplay · 0:23 · MP4 · 6.2 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/06-exit.mp4) · Frames [00:11](../media/06-exit-11.jpg) · [00:20](../media/06-exit-20.jpg)

![Sketch of the three observations in the road experiment. A teammate fires while someone moves and the mover fires near the exit.](../figures/road.png)

## Scoring the first 30 seconds after contact

The 2.3 and 2.4 comparison used ten separate encounters per build, five at Hill Road and five at Tree Bend. Each patrol started with eight members. We followed the original roster for the first 30 seconds.

| Observed event | 2.3 | 2.4 |
| --- | ---: | ---: |
| First sustained exits | 56 | 60 |
| A teammate fired during the exit | 37 | 46 |
| Mover fired near the exit within eight seconds | 13 | 22 |
| Both events on that exit | **8** | **16** |
| Assigned moves with a recent screen and later shot | **5 / 48** | **4 / 41** |

I counted a coupled exit when another soldier fired during the move and the mover fired near the exit within eight seconds. That event doubled from eight to sixteen. At the assigned destinations, recent screening followed by a shot remained uncommon. A successful exit could end well away from the assigned post. Temporal overlap also leaves the SL’s intent unresolved.

## Rolling back a pursuit restriction

Disabling automatic pursuit in the ordinary road response slowed the first reply. We dropped that change. Another pilot showed the group's only gunner was repeatedly among the first to move. The leader could briefly defer one movement offer if the gun was loaded, an opening existed and other people could move. In five short Hill Road pilots, the gunner appeared among the first three movers once, down from five times. That was a selection check, separate from the main comparison.

At ten seconds the newer build had fewer deaths, 7 versus 13, but more members still on the road, 25 versus 16. By 30 seconds five remained on the pavement in each condition. I would keep the more connected movement and continue testing hesitation, destination quality and the visible timing of pairs.

**Evidence** · [Road outcomes and assigned moves](../evidence/road.csv) · [How the two denominators work](../evidence/README.md#road-crossings). The original playtest informed the design. The controlled scenarios used different encounters.

---

Previous · [Sustained fire and muzzle clearance](05-continuity.md)<br>
Next · [Terrain sampling and endpoint verification](07-terrain.md)<br>
[Evidence and definitions](../evidence/README.md)
