[Rook](../README.md) / [Development journal](README.md) / 14

# The candidate that stayed a candidate

**Squad coordination · 3.2.5 b18**

My concern was that the original leader, medic and automatic rifleman often disappeared before they could influence an ordinary encounter. Losing a leader early can be plausible. I wanted to know whether the controller routinely made that outcome more likely by the way it allocated movement.

I also wanted larger, coherent moves. Watching one person at a time take a few steps down a hill had become a recognizable failure pattern.

## The candidate

The baseline was the packaged 3.2 core. The comparison build was **3.2.5 b18**. The candidate kept usable pairs together across routine updates and reconsidered assignments on leadership or availability changes. A leader could shorten an upcoming move, wait briefly for observable progress or defer a request to someone already contributing.

The opening response required a recent contact report. A short reposition had to satisfy terrain, spacing and ownership checks. The fallback was a temporary stance request. No role received extra health, a different starting skill or private information about an opponent.

## Experiment A · Unassigned groups

Four opposing pairs of eight-person groups shared each launch. The design rotated starting places, sides and creation order. Both sides ran the same build. I wanted to track the original role holder, so promoting a replacement could never erase a loss from the measurement.

Of 1,024 actor positions per condition, 832 had a complete first 20 seconds in both builds. That left **52 encounter pairs, 104 squads and 104 original leaders per build**. The excluded cases did not have a full matched observation window. This can bias the comparison toward earlier contact.

![Losses in the first 20 seconds out of 104 actors per role. Leadership fell from 34 to 26, automatic riflemen rose from 33 to 39, and medics fell from 20 to 18.](../figures/roles.png)

| Question | 3.2 | 3.2.5 b18 |
| --- | ---: | ---: |
| Was the leader among the first squad losses within 20 s? | 15 / 104 | 5 / 104 |
| Were all three key members alive at 20 s? | 51 / 104 | 50 / 104 |
| All individual losses by 20 s | 215 / 832 | 200 / 832 |
| Bullet events in the first 20 s | 7,151 | 6,811 |

The leader result is promising. The three-role result is the better answer to my original question. **All three survived together in one fewer squad.** The automatic rifleman deserves a separate exposure review. The lower projectile count is also a reason to check whether a more cautious group is giving up opportunities.

## Experiment B · The house and the hills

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

Previous · [The driveway is outside the house](13-fire.md)<br>
Next · [A stale destination outlived its order](15-shared-state.md)<br>
[Evidence and definitions](../evidence/README.md)
