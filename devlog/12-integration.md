[Rook](../README.md) / [Development journal](README.md) / 12

# Crew control and the dismount handoff

**Vehicle integration · 3.15 and visual experiments**

I wanted to see a mounted squad dismount, establish interval and continue the approach while the vehicle crew retained its own task. My first concern was bunching at the ramp. The harder question was how much the dismounted section contributed once the carrier had a clear field of fire.

The development label was **3.15**. The package version was **3.1.5**.

**Build 3.15 · Initial dismount spacing**

At 00:04 compare the trailing infantryman with the rear track. At 00:09 dust obscures the scene. The recording cannot identify the cause of the nearby casualty.

[Gameplay · 0:11 · MP4 · 3.0 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/12-first.mp4) · Frames [00:04](../media/12-first-04.jpg) · [00:09](../media/12-first-09.jpg)

| Initial run · 00:04 | Initial run · 00:09 |
| --- | --- |
| ![Infantryman close behind a tracked carrier.](../media/12-first-04.jpg) | ![A blast obscures the road behind the carrier.](../media/12-first-09.jpg) |

![Whiteboard mockup of a carrier with driver, gunner and optional commander roles. Six cargo occupants become tracked infantry on dismount.](../figures/crew.png)

## Crew roles and movement constraints

I limited the active crew model to driver, gunner and an occupied commander seat where present. Cargo did not need a separate crew decision process for every passenger. The expensive transition was the handoff back to infantry control. A person immediately behind the carrier could be temporarily slowed, and the restriction needed to clear as the gap reopened or a different order arrived.

In one controlled interruption a soldier was put in that slow zone and then given a different destination 160 m away. He passed within 0.13 m of it. The check established that the temporary speed restriction released in this case. Other dismount routes still need testing.

## Handoff to the dismounted element

**Build 3.15 · Mounted-to-dismounted handoff**

![A tracked carrier unloads infantry, advances along a road and halts near a compound.](../media/12-escort.webp)

This edited run begins at dismount and cuts between ground, overhead and turret views. The camera skips some travel and waiting. Times below are relative to this 45-second excerpt.

[Gameplay · 0:45 · MP4 · 11.9 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/12-escort.mp4) · Frames [00:08](../media/12-escort-08.jpg) · [00:19](../media/12-escort-19.jpg) · [00:28](../media/12-escort-28.jpg) · [00:39](../media/12-escort-39.jpg)

| 00:08 · Dismount interval | 00:28 · Handoff |
| --- | --- |
| ![Overhead view of the carrier and dismounted infantry.](../media/12-escort-08.jpg) | ![Six dismounts continue past the vehicle stop.](../media/12-escort-28.jpg) |

| Playback time | What was visible | Why it mattered |
| --- | --- | --- |
| 0:08 | The group began to spread out after dismounting. | The first few metres still looked crowded. |
| 0:19 | Two soldiers slowed separately behind the vehicle, then resumed their pace. | This was better evidence of release than a recorded speed request. |
| 0:28 | Six infantry took over the approach as the carrier stopped. | By the end their remaining distances ranged from 36 to 72 m. |
| 0:39 | The vehicle was still contributing. | Four infantry fired, but the simulation attributed every one of the five defender losses to the vehicle gunner. |

One defender remained at the end of the reviewed encounter. The vehicle crew accounted for all five recorded defender losses. Four infantrymen discharged weapons, but the casualty total on its own would have overstated infantry effectiveness. My next test would mask the vehicle’s line of sight and measure the dismounts independently.

## Lighting and effects on a separate branch

I wanted smoke and flame to linger in proportion to an event's size, and lighting that would hold up from daylight through dusk. These experiments were separated from the 3.1.5 infantry package so a lighting change could be evaluated independently.

- **Environment.** The optional Altis profile covered 13 sun angles and three cloud conditions, giving 39 land-lighting entries. Configuration checks could establish that the values loaded. Their appearance and frame cost needed separate inspection.
- **Effects.** Vehicle destruction and projectile effects used separate events. The wreck experiment used a footprint and mass estimate to size a flare. The longest individual flame particle in that design lasted up to 2.66 seconds. Damage remained engine-owned.
- **Review.** Dusk made a small plume easier to see. The same detail nearly vanished at midday. One combined capture showed a sharp edge under a bright core. Because the game and add-on both contributed, I would not assign that artifact to either layer without an isolation test.

| Hangar · twilight lighting | Range · muzzle flash at dusk |
| --- | --- |
| ![An infantryman in silhouette at the threshold of a hangar.](../media/12-twilight.jpg) | ![A muzzle flash lights the edge of a concrete wall.](../media/12-flash.jpg) |

| Vehicle effects · initial plume | Same test · smoke expansion |
| --- | --- |
| ![A plume rises from the vehicle on an isolated test surface.](../media/12-track.jpg) | ![The smoke column expands above the hull.](../media/12-column.jpg) |

These are independent rendering tests. I kept the lighting and plume work separate from the mounted exercise so the visual review could not be mistaken for a change in damage or targeting.

My favorite later playtest moment was seeing infantry disappear into trees as a helicopter passed overhead. It looked as if they understood the terrain. A single observation could not establish which routine produced it. I wanted to preserve the visual result while improving the underlying coordination.

**Evidence** · The 3.15 approach and earlier dismount recordings, speed restriction cancellation test, separate lighting and vehicle effect screenshots, and squad and crew event logs. The crew board is a retrospective illustration.

---

Previous · [Individual fire recovery and casualty awareness](11-individuals.md)<br>
Next · [Fire control and building entry](13-fire.md)<br>
[Evidence and definitions](../evidence/README.md)
