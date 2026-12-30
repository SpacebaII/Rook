[Rook](../README.md) / [Development journal](README.md) / 03

# Target acquisition and a first-shot regression

**Combat 0.9, RC64 and First Contact**

Combat 0.9 and the early Orders builds added useful tools for observing contact, assigning roles and preparing groups in the editor. The Shared Cover build, RC64, offered a more elaborate response to the terrain. Then an open-lane exercise exposed a much simpler problem.

**Only five of eighteen squads fired at all.** Every one of those five was in the shortest lane.

![Matrix of squads firing at 65, 175 and 310 metres. RC64 recorded 5, 0 and 0 of 6. Each comparison recorded 6 of 6 at all three ranges.](../figures/reset.png)

## Distinguishing state changes from command churn

I liked the ability to see what each soldier was doing. When the labels changed almost every second, it became difficult to follow a single movement order or tell whether a rifleman was still engaging.

The test kept the labels and reduced how many subsystems could issue competing actions. The acceptance criterion was visible participation by each squad.

**RC64 · Command-state instrumentation**

![A wide-lane exercise shows movement and cover labels over an infantry squad in the live editor.](../media/03-command.webp)

At 00:04 identify the separate movement and cover states. This 238 m exercise documents the debugging interface. The scored first-shot comparison used three other ranges.

[Gameplay · 0:11 · MP4 · 2.3 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/03-command.mp4) · Frames [00:04](../media/03-command-04.jpg)

The labels are useful when they identify the action owner. Rapid changes made me question whether one request could supersede another before the animation or path request completed. An on-screen state change alone cannot establish that a command was sent.

## Restoring native target acquisition

The First Contact rebuild handed target selection and weapon execution back to the engine. Rook coordinated movement against reported contact. I compared four isolated configurations, the native controller, a separate reference add-on, RC64 and the rebuilt controller. Each ran at three distances with three runs per distance and two six-man squads per run.

The recorded outcome was deliberately narrow. Did the group produce **at least one bullet**? The rebuild recorded 18 of 18, matching both other comparisons. At 175 and 310 m the older build had recorded zero of six squads in each lane.

## Regression gate for subsequent builds

The comparison restored a basic capability in the tested environment. It could not identify a single offending function in RC64. Multiple pieces changed together. Opposing squads shared each run, so this was a screening test with dependent observations.

It also changed what counted as progress. There was no reason to claim a targeting advantage when stock behavior already passed every lane. The interesting work now started **after** the first shot. Could one soldier move, could another continue contributing, and would the group remain responsive to a new player order?

That is why the rebuild reintroduced cover movement as a separate opt-in experiment. It kept a known comparison available when the next problem appeared.

**Evidence** · [First-shot results by range](../evidence/response.csv). Reference A is the same external comparison configuration used in the later continuity study.

---

Previous · [Footwork, route following and formation interval](02-footwork.md)<br>
Next · [From cover assignment to a viable firing position](04-cover.md)<br>
[Evidence and definitions](../evidence/README.md)
