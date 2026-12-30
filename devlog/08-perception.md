[Rook](../README.md) / [Development journal](README.md) / 08

# The patrol nobody saw

**Perception and camouflage · 2.6.1–2.8**

I put a group with optics on one side of a valley and walked another squad across a road roughly 400 m away. Nothing happened. Later, playing as a marksman around 450 m away, I could fire from prone for a while. When I crouched, the response seemed immediate.

It was a useful failure report, but it mixed distance, posture, movement, time and previous shots. I wanted better perception without giving the AI a hidden list of opponents.

## 2.6.1 exposed the sequence

In the first controlled virtual reality (VR) range, three postures registered within 35 seconds at 100 m. None did at 400 m. On the valley road the selected observer had a clear line to the lead walker, yet the group ended the 50-second crossing still waiting.

In the separate marksman recording, all five observers had individual knowledge by the second single shot. Rapid fire came later. Crouching increased one visibility reading to about 89%. That percentage describes obstruction along one ray. It cannot be read as an 89% detection chance.

We discarded a trial in which the script directly supplied contact knowledge. It triggered the scenario but bypassed the very behavior we wanted to investigate.

## 2.7 tested a bounded attention cue

A settled observer assigned to watch an area could briefly follow visible motion there. Daylight, weather, movement, posture and available magnification affected eligibility. The observer had to retain sight. Obstruction or expiry released the request. The game still decided whether it recognized someone.

On the selected valley crossing, all four enabled trials recorded a directed shot, between 21.00 and 23.42 seconds after spawn. Both disabled trials stayed quiet. The two conditions shared the same underlying Rook behavior. One trial started on a fresh server and five replaced the groups between crossings.

This small result answered a question about an **assigned watch**. Most players also expect an ordinary, unassigned group to notice movement.

## 2.8 removed the assignment

![Thirty-second identifications by range in 2.7 and 2.8. Counts changed from 32 to 34 at 100 m, 0 to 15 at 200 m, 0 to 14 at 300 m and 0 to 6 at 400 m, each out of 36.](../figures/perception.png)

Each build faced four walking characters with four observers, no mission task, no contact supplied and no assigned watch. The test crossed 18 Altis locations in two directions at four ranges. Sites included grass, woodland and low walls. An identification required one observer to hold a fresh sighting, individual knowledge and the correct side for the **same** walker.

Within 30 seconds, Rook 2.7 recorded **32 of 144** identifications and 2.8 recorded **69 of 144**. The matched table contains 37 gains and zero losses. The same 18 sites recur across ranges and directions, so these observations are correlated.

At 400 m only 6 of 36 passed. By 40 seconds that became 17. Among the 30 misses at the original cutoff, 16 never reached a focused look and 14 had one. In six of those 14, the first look ended as visibility deteriorated. Keeping every observer busy for longer was unlikely to fix that particular failure.

## Using the same idea in reverse

To evaluate hiding, the experiment asked where a possible observer had last been. In the corner test, changing the reported direction from north to east moved the recommended position to the other wall. A shade test held the actor still while the preferred position changed. The display was a recommendation. Actual relocation and later recognition needed their own checks.

The grass example remains important. Tall grass filled the camera view while the engine still reported much of the actor visible. A player, a visibility query and the native recognition system can disagree. I want those disagreements to stay inspectable.

**Evidence** · [Six assigned valley trials](../evidence/valley.csv) · [144 matched unassigned crossings](../evidence/crossings.csv). Timing, body visibility and shot direction use different instruments.

---

Previous · [What 17 cm changed at a tree](07-terrain.md)<br>
Next · [Put the preview where the feet will go](09-editor.md)<br>
[Evidence and definitions](../evidence/README.md)
