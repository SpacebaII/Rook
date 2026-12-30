[Rook](../README.md) / [Development journal](README.md) / 14

# Squad leader survival and transfer across terrain

**Squad coordination · 3.2.5 b18**

My concern was that the original leader, medic and automatic rifleman often disappeared before they could influence an ordinary encounter. Losing a leader early can be plausible. I wanted to know whether the controller routinely made that outcome more likely by the way it allocated movement.

I also wanted larger, coherent moves. Watching one person at a time take a few steps down a hill had become a recognizable failure pattern.

## Command logic under evaluation

The baseline was the packaged 3.2 core. The comparison build was **3.2.5 b18**. The candidate kept usable pairs together across routine updates and reconsidered assignments on leadership or availability changes. A leader could shorten an upcoming move, wait briefly for observable progress or defer a request to someone already contributing.

The opening response required a recent contact report. A short reposition had to satisfy terrain, spacing and ownership checks. The fallback was a temporary stance request. No role received extra health, a different starting skill or private information about an opponent.

### How the SL changes intent

The candidate reused an existing roster snapshot. It separated members in the vicinity, detached assignments, late followers, active movers and recent shooters. A soldier providing supporting fire could remain productive while stationary. Counting him as a straggler would pull him off the line each time another element advanced.

I wanted faster reactions without a succession of contradictory orders. The decision routine kept both a proposed mode and the current mode, each with its own timestamp. Routine changes required 1.8 seconds of persistent evidence. Closing up, forming a pair, checking an opening or reacting to contact used 0.84 seconds, subject to a 2.2-second minimum hold on the active mode. Leadership handover and a stale review had separate handling. The execution layer still checked current orders before moving a member.

## Two recorded approaches to the same house

These sequences use successive game screenshots at **4× simulation time**. The strip below each frame shows the original sample time and the surviving members of both sides. The last frame holds briefly. Camera cuts and gaps between samples are part of the record. These captures illustrate individual runs and are separate from the scored series.

**Intermediate build · 70 sampled frames**

![A sequence of 70 timed screenshots follows an intermediate build from the slope to the house.](../media/14-earlier-007.jpg)

At simulation time 70.94 s the two trailing soldiers are roughly 100 m out while the leader is about 55 m out. The order ended at 99.57 s. This diagnostic recording is separate from the scored trials.

[Still sequence · 0:27 · MP4 · 8.1 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/14-spacing.mp4) · Simulation frames [8.55 s](../media/14-earlier-007.jpg) · [70.94 s](../media/14-earlier-047.jpg) · [91.98 s](../media/14-earlier-060.jpg)

**Build 18 · 82 sampled frames**

![82 recorded frames show the opening contact, the split on the slope and the final position outside the house.](../media/14-hill.webp)

At 50.35 s and 96.84 s six attackers and one defender remain. The last sample at 124.66 s shows six attackers and no defenders. The recorder logged no verified entry or task completion.

[Still sequence · 0:32 · MP4 · 9.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/14-hill.mp4) · Simulation frames [0.62 s](../media/14-build-000.jpg) · [11.77 s](../media/14-build-010.jpg) · [50.35 s](../media/14-build-036.jpg) · [96.85 s](../media/14-build-061.jpg) · [124.66 s](../media/14-build-081.jpg)

| 50.35 s · SL 78 m out | 83.88 s · SL still 78 m out |
| --- | --- |
| ![Soldiers spread across the slope above the building.](../media/14-build-036.jpg) | ![The trailing element has reduced its distance to the objective.](../media/14-build-054.jpg) |

![All 82 recorded samples of the build 18 leader and farthest attacker. The difference in objective range fell to 16 m, then grew to 45 m.](../figures/approach.png)

| Build 18 sample | SL range | Farthest attacker | Difference in remaining range | Attackers / defenders alive |
| --- | ---: | ---: | ---: | ---: |
| [50.35 s](../media/14-build-036.jpg) | 78 m | 115 m | 37 m | 6 / 1 |
| [83.88 s](../media/14-build-054.jpg) | 78 m | 94 m | 16 m | 6 / 1 |
| [96.85 s](../media/14-build-061.jpg) | 45 m | 90 m | 45 m | 6 / 1 |
| [124.66 s](../media/14-build-081.jpg) | 4 m | 32 m | 28 m | 6 / 0 |

The same six attackers appear in all four samples. The difference between the SL and the rear of the element contracted, then widened when the SL resumed the advance. These ranges describe progress toward the house. They cannot establish lateral separation or prove that the leader deliberately waited.

![The squad reaches the exterior of a house with a blue door and a low boundary wall.](../media/14-build-081.jpg)

*124.66 s · The SL was 4 m from the objective. The recorder logged neither an interior entry nor an order completion. This is precisely the failure that an objective-radius check can hide.*

[Inspect the time-aligned range samples](../evidence/approach.csv) · [Check the recording protocol](../evidence/README.md#recorded-approaches)

## Experiment A · Key personnel in unassigned squads

Four opposing pairs of eight-person groups shared each launch. The design rotated starting places, sides and creation order. Both sides ran the same build. I wanted to track the original role holder, so promoting a replacement could never erase a loss from the measurement.

Of 1,024 actor positions per condition, 832 had a complete first 20 seconds in both builds. That left **52 encounter pairs, 104 squads and 104 original leaders per build**. The excluded cases did not have a full matched observation window. This can bias the comparison toward earlier contact.

![Losses in the first 20 seconds out of 104 actors per role. Leadership fell from 34 to 26, automatic riflemen rose from 33 to 39, and medics fell from 20 to 18.](../figures/roles.png)

| Question | 3.2 | 3.2.5 b18 |
| --- | ---: | ---: |
| Was the leader among the first squad losses within 20 s? | 15 / 104 | 5 / 104 |
| Were all three key members alive at 20 s? | 51 / 104 | 50 / 104 |
| All individual losses by 20 s | 215 / 832 | 200 / 832 |
| Bullet events in the first 20 s | 7,151 | 6,811 |

The frequency of an early SL loss dropped, but **all three key members survived together in one fewer squad**. The automatic rifleman’s exposure needs a separate review. The reduction in rounds fired also raises a question about missed opportunities. The observed losses shifted between roles. The counts alone cannot identify which assignment caused a loss.

## Experiment B · Transfer from one house to four hillsides

The single-house course used a 155 m approach and a 120-second observation. A separate course ran four hillside sites three times each for 185 seconds. Both used eight attackers, four defenders, fixed equipment and starting skill of 0.57. The observer required repeated interior evidence and a completed task.

![Verified entry improved from zero to two of four on the single house and fell from eight to seven of twelve on the hillside suite.](../figures/hills.png)

The broader suite had a more interesting result than the completion count alone.

| Four-hillside series only | 3.2 | 3.2.5 b18 |
| --- | ---: | ---: |
| Leader more than 25 m ahead of the median teammate | 317 / 1,154 samples (27.5%) | 172 / 837 (20.5%) |
| One member advanced while a different, relatively stationary member fired | 76 / 355 windows (21.4%) | 82 / 234 (35.0%) |

These are pooled observations. A four-second window required at least 3 m of progress toward the objective by one actor and less than 2 m displacement by a different shooter. More observations can come from one long encounter. The different denominators matter.

On the single house both supporting measures went the other way. The leader was ahead more often, and concurrent movement and firing fell from 46.8% to 37.1% of eligible windows. A better completion count can coexist with worse coordination.

## Release decision

Keep 3.2 as the packaged comparison. A separate adaptive-team check also lost track of living members during reassignment. Until the team record agrees with the people actually present, a leader can be cautious for the wrong reason.

**Evidence** · [Role totals](../evidence/roles.csv) · [Squad outcomes](../evidence/groups.csv) · [All 32 building attempts](../evidence/hills.csv) · [Sampling protocol](../evidence/README.md#first-contact-roles).

---

Previous · [Fire control and building entry](13-fire.md)<br>
Next · [Shared squad state and a stale movement order](15-shared-state.md)<br>
[Evidence and definitions](../evidence/README.md)
