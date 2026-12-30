[Rook](../README.md) / Evidence

# Measurement guide and public data

The journal is a retrospective of local Arma 3 development. The 14 CSV files here are compact extracts or transcriptions of project results. They omit machine details, absolute map coordinates, private identifiers and raw traces. They support recalculating the reported comparisons. Re-running the game tests requires the original builds, scenarios and loadouts, which remain separate.

**How to read a number.** Seconds refer to simulation time unless a caption specifies video playback. A blank records no qualifying observation in the stated window or an inapplicable field. A zero count is a measured zero. Repeated observations within an encounter and opposing squads in one simulation are dependent. These comparisons are descriptive. No population effect or ranking across every map is claimed.

## First prototypes

| File | Unit of observation | Source and definition |
| --- | --- | --- |
| [field-test.csv](field-test.csv) | One condition and scenario | Field Test 01 actor samples. First wound reading, first zero reading and last alive count. Each scenario used a fresh group of seven. A configurable damage multiplier confounds survival comparisons. |
| [footwork.csv](footwork.csv) | One directional step | Patrol 02 Footwork. Angles are degrees clockwise from north. Travel and final body heading are different measurements. |
| [response.csv](response.csv) | One build and distance | First Contact squad summaries. A squad counted if it fired at least one bullet. Three repetitions with two squads each at 65, 175 and 310 m. |
| [cover.csv](cover.csv) | One distance across three 29-second runs | Shared Cover movement tracker. Read left to right. Each stage is a subset of the previous stage. A subsequent shot does not establish the body was still screened at that instant. |

**Recheck the reset.** Sum the last column of [response.csv](response.csv) by build. The three RC64 rows give 5 + 0 + 0. Each of the other three conditions gives 6 + 6 + 6. The public labels preserve the internal rebuild name Rook V2. Reference A denotes a separate AI modification with its required dependency. The same label identifies that configuration in both comparison tables. Vanilla denotes the native game controller.

## Sight and continuity

- [sightlines.csv](sightlines.csv) transcribes the 1.5 and 1.6 pooled summaries. Each condition ran 66 encounters, including 42 standard and 24 crossing encounters. Divide recovered views and subsequent fire separately by the number of sustained sight losses. Do not add the two numerators. A shot can occur without a sampled view recovery.
- [pressure.csv](pressure.csv) groups 320 encounters by build and local batch number. Each condition has eight batches of eight encounters. The two sides use the same controller. Sum active exchanges and divide by 64. The first bullet starts the clock. Both sides must have survivors and each must fire in seconds 25–30. Half lost means at least one six-person squad lost at least three members in the first ten seconds. The round denominator excludes grenades and smoke. Divide the sum of low-screen rounds by the sum of rounds for the pooled share.

For example, the increase from 9 to 20 active exchanges is 11 / 64, or 17.2 percentage points. The cover variant also recorded fewer rounds behind a low screen as a fraction of total fire than 1.7. [Why both metrics matter](../devlog/05-continuity.md).

## Road crossings

[road.csv](road.csv) transcribes the 2.4 Road Tests comparison against 2.3. Each condition comprised five Hill Road and five Tree Bend fights. The clock starts at the first opposing rifle or machine gun round. Each original eight-person patrol contributes to the first 30 seconds.

| Fields | Denominator and criteria |
| --- | --- |
| exit_30s, other_fired, mover_fired, both | First sustained departure per actor. Two off-road samples and at least 3 m of displacement within ten seconds. A teammate fired during the crossing and the mover fired near the exit within eight seconds for the joint result. |
| sent, close, screened, fired_near, screen_then_shot | All assigned road moves, including interruptions. Close means within 3 m in 15 s. Screened is checked at arrival. A nearby shot has an 18 s window. The joint event requires a recent screen followed by a shot at the point. |
| on_road_10s, lost_10s | Original patrol roster at ten seconds. |

The observed sequence changed from 8 / 56 to 16 / 60 exits. The assignment check changed from 5 / 48 to 4 / 41 requests. Combining these denominators would give a misleading result.

## Terrain and perception

[Request and arrival samples](arrivals.csv) retain all 42 records. There are five tree or rock stations with two approaches and three methods, plus twelve separate slope surveys. **Both** means a low screen and an upper lane. **Open** retains a lane only. **Blind** retains a screen only. **Neither**, **moving** and **skipped** remain distinct. East and north errors are relative to each request. The plotted figure uses the twelve slope rows, with the moving point reported separately.

[Valley trials](valley.csv) preserve the six assigned-watch trials in order. Time begins when the patrol spawns. The first trial ran on a fresh server. The next five replaced the groups between crossings. Personal knowledge is sampled. Directed fire is recorded separately and does not establish a hit. The marksman recording and the discarded artificial-contact test are excluded.

[Ordinary crossings](crossings.csv) pairs 2.7 and 2.8 by range, terrain, site and direction. Four observers faced four moving characters without a mission task or targeting cue from the scenario. Each range tests six grass, eight forest and four low-wall sites in both directions. A valid identification requires one observer to hold a personal record, fresh sighting, correct side and a native knowledge value above 1.3 for that walker. The observation is sampled about twice per second.

**Recheck the primary result.** Count nonblank verified times by build through 30 seconds. The four range counts are 32, 0, 0 and 0 for 2.7, then 34, 15, 14 and 6 for 2.8. In 37 rows only 2.8 identified someone. No row has an identification only in 2.7. The longer 40-second diagnostic in the journal is from a separate column of the original review and is excluded from this public 30-second table.

## First contact roles

[roles.csv](roles.csv) and [groups.csv](groups.csv) summarize the 3.2 and 3.2.5 b18 free-encounter comparison. Each launch held four opposing pairs of eight-person groups. Each pair had its own first-bullet clock. The design rotated side, direction, spawn order and role positions while matching the initial kit and skill across builds.

There were 64 encounter slots per build. Twelve lacked a full 20-second observation in at least one condition. Restricting the comparison to matched eligible slots leaves 52 pairs, 104 squads and 832 characters per build. These are repeated simulation conditions. They are not independent people or a sample of real military performance.

- **SL** means the original leader, **AR** the original automatic rifleman. Each squad had one of each and one medic. The other row contains the remaining five people. A successor never replaces the original actor in the analysis.
- **Leader first** includes ties for the earliest loss within the squad's first 20 seconds. The denominator used in the journal includes squads with no losses. The any-loss column supports a separate conditional calculation.
- **All three alive** means the original leader, automatic rifleman and medic survived the 20-second window together.
- **Bullet counts** use projectile timestamps in the intervals from zero up to ten seconds and ten up to twenty seconds, with the upper boundary excluded each time. Smoke and launchers are excluded. Sum both columns across all four roles. The totals are 7,151 and 6,811. They measure volume only.

## Hillside entry

[hills.csv](hills.csv) contains 32 attempts, split evenly between builds. The single house used four 120-second trials per build. The four hillsides used three repetitions of four sites with a 185-second observation per repeat. These courses have different limits. Keep them separate even where a site recurs.

**Verified entry** requires the correct completion state and independent, repeated evidence of an actor inside. It is a binary test per attempt. An entry says nothing about clearing other rooms.

**Leader distance** uses the median distance remaining among the other living members minus the current leader's remaining distance. Count samples above 25 m when the current leader and at least two other members are present. Divide the sum of ahead samples by the sum of eligible gap samples.

**Concurrent windows** are non-overlapping four-second windows from first contact with suitable endpoint samples while the encounter is active. One actor must gain at least 3 m toward the goal. A different, non-advancing shooter must fire and displace less than 2 m. Both must be present at the endpoints. A short or unfinished window cannot qualify.

For the hillside rows, sum each count before division. Baseline concurrency is 76 / 355 and the candidate is 82 / 234. For the house it is 44 / 94 and 26 / 70. An unweighted mean of percentages would answer a different question.

## Recorded approaches

[approach.csv](approach.csv) contains three retained baseline samples, 70 intermediate samples and 82 build 18 samples. Each row captures the simulation time, surviving headcounts, leader distance to the objective and the largest remaining distance among living attackers. The last column subtracts leader range from that largest range. The most distant member can change. The value measures relative progress toward one point. Actual separation also depends on direction.

The [baseline gallery](../devlog/13-fire.md) uses an incomplete capture. The [candidate gallery](../devlog/14-candidate.md) uses two separate timed image sequences. Each image is held until the next sample at four times simulation speed, rounded to the nearest 40 ms of playback. The final frame holds for 1.2 seconds. There are no synthesized in-between poses. I checked frame indices, times and counts against the matching run record. The chart traces one approach and contributes no additional trials to the transfer table.

## Shared memory

The [incident review](../devlog/15-shared-state.md) describes a local event trace and two follow-up fixtures. The timestamps identify why a stale destination mattered. The final synthetic test recorded 17 passing cases out of 17. The subsequent adaptive-team run was interrupted before a terminal result. It is excluded from success counts.

## Publication boundary

The public evidence includes selected, silent [gameplay excerpts and screenshots](../media/README.md), aggregate measurements and technical diagrams. I excluded unrestricted session logs, personal identifiers, playable packages, implementation files and third-party asset files. The diagrams are retrospective. Proposed tests have no measured result.

[Return to the development journal](../devlog/README.md)
