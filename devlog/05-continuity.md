[Rook](../README.md) / [Development journal](README.md) / 05

# Sustained fire and muzzle clearance

**Initiative to Holding Cover · 1.7–2.1**

I wanted firefights to last as long as the situation justified. Two squads meeting in the open could plausibly lose people quickly. Give them broken ground and partial shelter, and I expected more opportunities to leave sight, recover and rejoin the exchange. Simply extending every fight would have made those situations feel the same.

## Measuring intensity without rewarding noise

The 1.7 prototype let a member reuse a recent opening within limits set by the leader. The 1.8 pressure experiment connected recent danger, available shelter and willingness to move. To evaluate it, the observer started a clock at the first bullet. At 30 seconds, an encounter counted as active only if both groups had survivors and each had fired during seconds 25–30.

![Active at 30 seconds out of 64 encounters per controller. Arma 3 had 14, Reference A 34, Rook 1.7 had 9, and the two 1.8 builds had 17 and 20.](../figures/pressure.png)

The cover variant moved from 9 to 20 active exchanges compared with 1.7. Yet its share of rounds with a low screen fell from 10.05% to 8.59%. In 46 of 64 encounters at least one six-person squad had lost half its members by ten seconds. Reference A kept more exchanges active in this particular test.

Those were separate 90-second encounters on a fixed set of sites. Both sides used the same controller. There was no matched random seed. We retained the pressure model as an experiment and kept the figures for early losses and screening beside the activity count.

**Build 1.8 · Pressure and participation**

![A compound overlook shows six squad members alongside their individual actions and pressure readings.](../media/05-pressure-02.jpg)

At 00:02 the roster shows six alive, one moving and one having fired in the last second. Accumulated ammunition expenditure says little about current participation.

[Gameplay · 0:08 · MP4 · 2.2 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/05-pressure.mp4) · Frames [00:02](../media/05-pressure-02.jpg)

## Line of sight and line of fire diverged

Groundwork 1.9 started distinguishing a pass through the goal from a settled position. The 2.0 field trials tracked the initial projectile path independently of the eye-level visibility check.

**Build 2.0 · Muzzle clearance at 100 m**

![Two trials at the same sandbags show the prone baseline and a crouched retry with projectile counters.](../media/05-wall.webp)

At 00:04 the rifle is firing into the obstruction. A fresh actor starts the second trial at 00:11. At 00:17 the HUD shows a clear view and two target contacts so far.

[Gameplay · 0:22 · MP4 · 5.8 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/05-wall.mp4) · Frames [00:04](../media/05-wall-04.jpg) · [00:17](../media/05-wall-17.jpg)

| 00:04 · Prone, obstructed | 00:17 · Crouched retry |
| --- | --- |
| ![Muzzle flash below the crest of the sandbags.](../media/05-wall-04.jpg) | ![The weapon is now above the barrier.](../media/05-wall-17.jpg) |

![Whiteboard showing a low firing position hitting sandbags and a temporary higher position with an open lane.](../figures/shelter.png)

In one recorded take, **13 of 15 rounds hit the sandbags**. The target recorded zero contacts. At the same station a fresh actor with a retry available changed height briefly, recorded four target contacts and then sank back down. Eight of 16 rounds still struck the bags. The four server retries at the original stations recorded no shots in their post-kneel scoring windows.

This is why I wanted to switch to an individual soldier's view. The overhead camera could see an opponent perfectly. The soldier could be looking at grass or the near face of a barrier.

## Expiring evidence of a clear muzzle path

The controller could remember which height had produced an apparently clear departure for a recent round. Movement, danger, lost contact or a change of owner could expire that evidence. The next intervention had to address a specific obstruction.

We also tested nudging a soldier toward an alternative after the first target disappeared. At four shared sites, six of six visits switched successfully both with and without the cue. Median time from the decision to a directed shot was 1.30 seconds without it and 1.44 with it. We had little reason to take over that choice by default.

For a later example of the recheck, see the [2.1 brush-gap recording in the individual behavior review](11-individuals.md).

**Evidence** · [The 40 pressure-test batches](../evidence/pressure.csv). The client wall sequence and alternative-target checks came from separate Field Trials and Holding Cover observations.

---

Previous · [From cover assignment to a viable firing position](04-cover.md)<br>
Next · [Reaction to contact on an exposed road](06-road.md)<br>
[Evidence and definitions](../evidence/README.md)
