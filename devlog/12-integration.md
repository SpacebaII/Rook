[Rook](../README.md) / [Development journal](README.md) / 12

# Who did the work in the yard?

**Vehicle integration · 3.15 and visual experiments**

By this point I wanted a convincing combined scene. I wanted the vehicle to look and feel different from a group of passengers, and I wanted to see the passengers become a coherent squad when they stepped out. I also wanted to know whether the infantry were contributing anything once a vehicle arrived.

The development label was **3.15**. The package version was **3.1.5**.

![Whiteboard mockup of a carrier with driver, gunner and optional commander roles. Six cargo occupants become tracked infantry on dismount.](../figures/crew.png)

## Keep the crew model small

I limited the active crew model to driver, gunner and an occupied commander seat where present. Cargo did not need a separate crew decision process for every passenger. The expensive transition was the handoff back to infantry control. A person immediately behind the carrier could be temporarily slowed, and the restriction needed to clear as the gap reopened or a different order arrived.

In one controlled interruption a soldier was put in that slow zone and then given a different destination 160 m away. He passed within 0.13 m of it. The check established that the temporary speed restriction released in this case. Other dismount routes still need testing.

## Read the yard recording carefully

| Playback time | What was visible | Why it mattered |
| --- | --- | --- |
| 0:18 | The group began to spread out after dismounting. | The first few metres still looked crowded. |
| 0:29 | Two soldiers slowed separately behind the vehicle, then resumed their pace. | This was better evidence of release than a recorded speed request. |
| 0:38 | Six infantry took over the approach as the carrier stopped. | By the end their remaining distances ranged from 36 to 72 m. |
| 0:47 | The vehicle was still contributing. | Four infantry fired, but the simulation attributed every one of the five defender losses to the vehicle gunner. |

One defender remained when the cut ended. A convincing-looking vehicle sequence could conceal weak infantry participation. The next evaluation should include a case in which the vehicle cannot see the other group. In an earlier take someone died close to the carrier during a blast. The event record did not establish the cause, so the subsequent run cannot be called proof of prevention.

## The visual branch

I wanted smoke and flame to linger in proportion to an event's size, and lighting that would hold up from daylight through dusk. These experiments were separated from the 3.1.5 infantry package so a lighting change could be evaluated independently.

- **Environment.** The optional Altis profile covered 13 sun angles and three cloud conditions, giving 39 land-lighting entries. Configuration checks could establish that the values loaded. Their appearance and frame cost needed separate inspection.
- **Effects.** Vehicle destruction and projectile effects used separate events. The wreck experiment used a footprint and mass estimate to size a flare. The longest individual flame particle in that design lasted up to 2.66 seconds. Damage remained engine-owned.
- **Review.** Dusk made a small plume easier to see. The same detail nearly vanished at midday. One combined capture showed a sharp edge under a bright core. Because the game and add-on both contributed, I would not assign that artifact to either layer without an isolation test.

My favorite later playtest moment was seeing infantry disappear into trees as a helicopter passed overhead. It looked as if they understood the terrain. A single observation could not establish which routine produced it. I wanted to preserve the visual result while improving the underlying coordination.

**Evidence** · 3.15 yard playback notes and cancellation checks, followed by separate Altis lighting, impact and vehicle-effects reviews. The diagrams are reconstructed. No third-party assets are distributed here.

---

Previous · [The second exchange](11-individuals.md)<br>
Next · [The driveway is outside the house](13-fire.md)<br>
[Evidence and definitions](../evidence/README.md)
