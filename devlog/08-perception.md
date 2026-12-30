[Rook](../README.md) / [Development journal](README.md) / 08

# Detection, identification and concealment

**Perception and camouflage · 2.6.1–2.8**

I assigned an observation sector across a valley. A patrol crossed a road roughly 400 m from a squad equipped with optics. I saw no engagement. When I repeated the experiment as a marksman about 450 m away, the response seemed to coincide with my transition from prone to crouched.

I initially suspected a detection failure in both cases. The recordings forced me to separate four events, a clear sightline, attention to movement, identification and the first directed shot. The first two can occur while the observer still has no confirmed contact.

## 2.6.1 · Posture and contact reports

In the first controlled virtual reality (VR) range, three postures registered within 35 seconds at 100 m. None did at 400 m. On the valley road the selected observer had a clear line to the lead walker, yet the group ended the 50-second crossing still waiting.

| 00:06 · Prone at 450 m | 00:14 · Crouched at 450 m |
| --- | --- |
| ![Prone rifleman. The diagnostic panel reports five observers and 37% visibility.](../media/08-marksman-06.jpg) | ![Crouched rifleman. The same display reports five observers and 82% visibility.](../media/08-marksman-14.jpg) |

At 00:06 the panel already reads 5/5 while the marksman is prone. At 00:14 the visibility sample has risen from 37% to 82%. The observer count is unchanged. [Gameplay · 0:18 · MP4 · 4.6 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/08-marksman.mp4)

In this reproduction all five observers had individual knowledge by the second single shot. Rapid fire came later. Visibility peaked around 89% during the crouch. The percentage represents one obstruction query, so it cannot predict the probability of identification. This changed my diagnosis of the marksman case. Slow engagement can persist after initial detection.

We discarded a trial in which the script directly supplied contact knowledge. It triggered the scenario but bypassed the very behavior we wanted to investigate.

## 2.7 · Acquisition inside an assigned sector

A settled observer assigned to watch an area could briefly follow visible motion there. Daylight, weather, movement, posture and available magnification affected eligibility. The observer had to retain sight. Obstruction or expiry released the request. The game still decided whether it recognized someone.

**Build 2.7 · Assigned observation across the valley**

![A magnified road view pairs distant movement with the watch status and personal-report counter.](../media/08-valley.webp)

At 00:11 the watch reports movement without identity at 413 m. At 00:19 the panel shows 5/5 personal reports and six shots. The camera clock and simulation clock have different origins.

[Gameplay · 0:23 · MP4 · 3.7 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/08-valley.mp4) · Frames [00:11](../media/08-valley-11.jpg) · [00:19](../media/08-valley-19.jpg)

| 00:11 · Movement, identity unknown | 00:19 · Personal reports acquired |
| --- | --- |
| ![413 m, no personal reports, no shots.](../media/08-valley-11.jpg) | ![405 m, five reports and six shots.](../media/08-valley-19.jpg) |

On the selected valley crossing, all four enabled trials recorded a directed shot, between 21.00 and 23.42 seconds after spawn. Both disabled trials stayed quiet. The two conditions shared the same underlying Rook behavior. One trial started on a fresh server and five replaced the groups between crossings.

This small result answered a question about an **assigned watch**. Most players also expect an ordinary, unassigned group to notice movement.

## 2.8 · Unassigned observation across terrain

![Thirty-second identifications by range in 2.7 and 2.8. Counts changed from 32 to 34 at 100 m, 0 to 15 at 200 m, 0 to 14 at 300 m and 0 to 6 at 400 m, each out of 36.](../figures/perception.png)

**Build 2.8 · Wood line and low wall**

At 00:10 tree trunks intermittently obscure individual walkers. At 00:27 a wall screens the lower body while portions of the head and torso remain visible.

[Gameplay · 0:34 · MP4 · 7.3 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/08-contact.mp4) · Frames [00:10](../media/08-contact-10.jpg) · [00:27](../media/08-contact-27.jpg)

| Wood line · intermittent occlusion | Low wall · partial exposure |
| --- | --- |
| ![Infantry crossing gaps between tree trunks.](../media/08-contact-10.jpg) | ![Helmet and shoulders visible above the low concrete wall.](../media/08-contact-27.jpg) |

Each build faced four walking characters with four observers, no mission task, no contact supplied and no assigned watch. The test crossed 18 Altis locations in two directions at four ranges. Sites included grass, woodland and low walls. An identification required one observer to hold a fresh sighting, individual knowledge and the correct side for the **same** walker.

Within 30 seconds, Rook 2.7 recorded **32 of 144** identifications and 2.8 recorded **69 of 144**. The matched table contains 37 gains and zero losses. The same 18 sites recur across ranges and directions, so these observations are correlated.

At 400 m only 6 of 36 passed. By 40 seconds that became 17. Among the 30 misses at the original cutoff, 16 never reached a focused look and 14 had one. In six of those 14, the first look ended as visibility deteriorated. Keeping every observer busy for longer was unlikely to fix that particular failure.

## Concealment relative to the suspected observer

To evaluate hiding, the experiment asked where a possible observer had last been. In the corner test, changing the reported direction from north to east moved the recommended position to the other wall. A shade test held the actor still while the preferred position changed. The display was a recommendation. Actual relocation and later recognition needed their own checks.

**Build 2.8 · Concealment by aspect**

![The same camera looks through vegetation at two positions before cutting to a tall-grass trial.](../media/08-leaves.webp)

Compare 00:04 and 00:11. Moving relative to the bush puts leaves between the camera and the soldier. At 00:19 grass obscures the player view while engine sampling still reports visibility.

[Gameplay · 0:20 · MP4 · 4.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/08-leaves.mp4) · Frames [00:04](../media/08-leaves-04.jpg) · [00:11](../media/08-leaves-11.jpg) · [00:19](../media/08-leaves-19.jpg)

| 00:04 · Foliage behind the actor | 00:11 · Foliage between actor and observer |
| --- | --- |
| ![The head and torso are visible through the gap.](../media/08-leaves-04.jpg) | ![The same camera records leaves blocking all three samples.](../media/08-leaves-11.jpg) |

The grass example remains important. Tall grass filled the camera view while the engine still reported much of the actor visible. A player, a visibility query and the native recognition system can disagree. I want those disagreements to stay inspectable.

**Evidence** · [Six assigned valley trials](../evidence/valley.csv) · [144 matched unassigned crossings](../evidence/crossings.csv). Timing, body visibility and shot direction use different instruments.

---

Previous · [Terrain sampling and endpoint verification](07-terrain.md)<br>
Next · [Formation placement and player command authority](09-editor.md)<br>
[Evidence and definitions](../evidence/README.md)
