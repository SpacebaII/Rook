[Rook](../README.md) / [Development journal](README.md) / 04

# From cover assignment to a viable firing position

**Shared Cover · 1.2–1.6**

I liked watching a squad split across real cover. I was less convinced when the volume of fire dropped as soon as they got there. The most important question became whether a soldier could still contribute from the position the squad leader had chosen.

**Precursor · 1.1 · 65 m lane**

![Two six-man squads engage across a 65 m test lane. The overlay tracks each squad leader and round count.](../media/04-lane-06.jpg)

At 00:06 the left panel reports a pending leader. The counters continue to describe squad activity. Neither counter establishes whether the muzzle of a particular rifle cleared the parapet.

[Gameplay · 0:16 · MP4 · 4.3 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/04-lane.mp4) · Frames [00:06](../media/04-lane-06.jpg)

This earlier capture shows the limit of a squad-level shot counter. The subsequent cover tests followed each assigned rifleman through arrival and re-engagement.

## Instrumenting the movement order

The Shared Cover preview asked one quiet soldier at a time to move after the squad had already fired. It reserved the destination briefly and allowed the engine to choose the route. The gold marker was the requested position. The actor could stop short, arrive late, leave immediately or end up on the wrong side of the obstruction.

![Of 17 requested moves, 11 reached the post, 7 had low cover on arrival, and 6 of those fired later.](../figures/funnel.png)

Only six of the 17 requested moves reached the last stage. At 65 m, 12 orders yielded five later shooters from screened arrivals. At 175 m it was one from five. At 310 m the preview issued no moves. A soldier could still leave the post before firing. To attribute the shot to that position we would need to sample the shooter’s coordinates again at discharge.

## Directional cover scoring and reservation expiry

I asked to see what the leader considered good cover. The 1.2 lab exposed candidates and scoring so we could question a choice before changing the weights. The next passes compared rocks, trees, low terrain and constructed obstacles. A low obstruction and an opening above it became separate tests. The check also had to know which direction mattered and how recent that information was.

One recurring result was that there genuinely was no acceptable nearby point. The 1.4 experiment introduced a bounded fallback out to 30 m. Inspection and permission to move were separate settings. The fallback ran after the short search failed, limited active distant assignments and released reservations when the leader changed. A dry drill with a synthetic report let us test the search without pretending a squad had independently detected anyone.

**Build 1.6 · Boulder on a hillside**

![An infantryman lies immediately downhill of a boulder with another figure visible uphill.](../media/04-slope.webp)

At 00:05 the boulder partly masks the upper slope. Follow the prone rifleman as the angle changes. This is a live-contact exercise with a scripted starting hold.

[Gameplay · 0:14 · MP4 · 2.1 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/04-slope.mp4) · Frames [00:05](../media/04-slope-05.jpg)

![A rifleman finishes a 2.6 m adjustment at the terrain-dip test site.](../media/04-dip.jpg)

*Separate 1.6 dry drill · The scenario supplied a past sighting and supporting fire. Native pathfinding chose the route. The stopped position passed both the low screen and firing aperture checks.*

## Arrival timing and a 0.46 s grace period

In eight deliberately chosen starts, both versions requested six walks. The earlier arrival logic verified only one opening. In some cases the engine had resumed the normal waypoint just before the last stride finished. Giving that stride up to 0.46 seconds to finish, then checking the actual stopping point, raised verified openings to five. This was an arrival fix in a controlled drill.

The broader 1.5 and 1.6 comparison made the limit visible.

| Outcome within six seconds of losing sight | 1.5 | 1.6 |
| --- | ---: | ---: |
| Recovered a view | 112 / 321 | 125 / 329 |
| Fired | 205 / 321 | 203 / 329 |

The sight and shot events were independently observed. A shot did not require a recorded recovery. Across 66 live encounters per build, **no special short adjustment** passed every eligibility check. The candidate's controlled success could not explain the aggregate difference in those encounters.

One rejected variant increased screened shots at the sandbags from 430 to 522. Sight recovery dropped from 38.4% to 31.7% and wider gaps became more common. It stayed out. Counting more shots beside a barrier was a poor reason to accept the regression.

**Evidence** · [Move stages by range](../evidence/cover.csv) · [Pooled sightline counts](../evidence/sightlines.csv). The last-stride and rejected-variant results came from separate 1.6 development checks.

---

Previous · [Target acquisition and a first-shot regression](03-reset.md)<br>
Next · [Sustained fire and muzzle clearance](05-continuity.md)<br>
[Evidence and definitions](../evidence/README.md)
