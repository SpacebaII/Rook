[Rook](../README.md) / [Development journal](README.md) / 03

# When thirteen squads stayed silent

**Combat 0.9, RC64 and First Contact**

Combat 0.9 and the early Orders builds added useful tools for observing contact, assigning roles and preparing groups in the editor. The Shared Cover build, RC64, offered a more elaborate response to the terrain. Then an open-lane exercise exposed a much simpler problem.

**Only five of eighteen squads fired at all.** Every one of those five was in the shortest lane.

![Matrix of squads firing at 65, 175 and 310 metres. RC64 recorded 5, 0 and 0 of 6. Each comparison recorded 6 of 6 at all three ranges.](../figures/reset.png)

## What I wanted to preserve

I liked being able to inspect a soldier's current decision. The labels became distracting when a new thought appeared every second. They also raised a legitimate engineering concern. Was the system changing its mind often enough to interrupt the previous action?

Hiding the label would have removed the symptom from view. It would have told us nothing about how often competing requests reached the engine. The practical test was to reduce the controller's responsibilities and look for a change in visible behavior.

## The reset

The First Contact rebuild retained native target selection and weapon execution. A lighter controller could coordinate around observed contact. The comparison arena ran stock Arma 3, LAMBS Danger with CBA, RC64 and the rebuild in separate sessions. Each condition had three distances, three runs per distance and two six-person squads in each run.

The recorded outcome was deliberately narrow. Did the group produce **at least one bullet**? The rebuild recorded 18 of 18, matching both other comparisons. At 175 and 310 m the older build had recorded zero of six squads in each lane.

## What that result bought us

The comparison restored a basic capability in the tested environment. It could not identify a single offending function in RC64. Multiple pieces changed together. Opposing squads shared each run, so this was a screening test with dependent observations.

It also changed what counted as progress. There was no reason to claim a targeting advantage when stock behavior already passed every lane. The interesting work now started **after** the first shot. Could one soldier move, could another continue contributing, and would the group remain responsive to a new player order?

That is why the rebuild reintroduced cover movement as a separate opt-in experiment. It kept a known comparison available when the next problem appeared.

**Evidence** · [First Contact results by range](../evidence/response.csv). LAMBS is an independently run comparison. The displayed names identify the tested configurations.

---

Previous · [A short step is a control problem](02-footwork.md)<br>
Next · [The distance between an order and cover](04-cover.md)<br>
[Evidence and definitions](../evidence/README.md)
