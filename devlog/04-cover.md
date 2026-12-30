[Rook](../README.md) / [Development journal](README.md) / 04

# The distance between an order and cover

**Shared Cover · 1.2–1.6**

I liked watching a squad split across real cover. I was less convinced when the volume of fire dropped as soon as they got there. The most important question became whether a soldier could still contribute from the position the squad leader had chosen.

## The first useful accounting

The Shared Cover preview asked one quiet soldier at a time to move after the squad had already fired. It reserved the destination briefly and allowed the engine to choose the route. The gold marker was the requested position. The actor could stop short, arrive late, leave immediately or end up on the wrong side of the obstruction.

![Of 17 requested moves, 11 reached the post, 7 had low cover on arrival, and 6 of those fired later.](../figures/funnel.png)

The upstream count made the behavior look busier than the downstream count. At 65 m, 12 orders yielded five later shooters from the screened arrivals. At 175 m it was one from five. At 310 m the preview issued no moves. The last stage still left a measurement gap. A soldier could leave the spot and then fire.

## Why a heat map was worth building

I asked to see what the leader considered good cover. The 1.2 lab exposed candidates and scoring so we could question a choice before changing the weights. The next passes compared rocks, trees, low terrain and constructed obstacles. A low obstruction and an opening above it became separate tests. The check also had to know which direction mattered and how recent that information was.

One recurring result was that there genuinely was no acceptable nearby point. The 1.4 experiment introduced a bounded fallback out to 30 m. Inspection and permission to move were separate settings. The fallback ran after the short search failed, limited active distant assignments and released reservations when the leader changed. A dry drill with a synthetic report let us test the search without pretending a squad had independently detected anyone.

## The extra half-second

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

Previous · [When thirteen squads stayed silent](03-reset.md)<br>
Next · [What the sandbags caught](05-continuity.md)<br>
[Evidence and definitions](../evidence/README.md)
