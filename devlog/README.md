[Rook](../README.md) / Development journal

# From a field test to a shared squad model

The project began with a simple observation. Seven characters could be running the same software and still look like seven people playing different games. I wanted the squad to move with a shared purpose while each member retained enough independence to deal with a blocked path, a lost sightline or a new order.

This retrospective follows the December 2026 builds. The labels follow the original test packages. **First Contact** was the name of both an early scenario and a later restart of the controller. The restart used the internal name **V2**, followed by the **V1 Combat** development waves. The chapters follow the work in order, with the editor history collected in one chapter.

## Early prototypes

**[01 · The first test had three squads](01-field-test.md)**<br>
Field Test 01 · 0.3<br>
Separate a scripted cue from the behavior that follows.

**[02 · A short step is a control problem](02-footwork.md)**<br>
Patrol to Motor · 0.4–0.8<br>
Measure endpoints, posture and the cost of overlapping controllers.

**[03 · When thirteen squads stayed silent](03-reset.md)**<br>
Combat 0.9, RC64 and First Contact<br>
Retire a regression and restore ordinary targeting.

## Testing behavior in the field

**[04 · The distance between an order and cover](04-cover.md)**<br>
Shared Cover · 1.2–1.6<br>
Track a request through movement, arrival and return fire.

**[05 · What the sandbags caught](05-continuity.md)**<br>
Initiative to Holding Cover · 1.7–2.1<br>
Measure sustained exchanges and diagnose misleading visibility.

**[06 · A road fight that looked wrong](06-road.md)**<br>
Squad Command to Road Trials · 2.2–2.4<br>
Turn a playtest into a time-sequenced regression test.

**[07 · What 17 cm changed at a tree](07-terrain.md)**<br>
Spatial Intelligence · 2.5–2.6.1<br>
Check the actual endpoint and budget a wider search.

**[08 · The patrol nobody saw](08-perception.md)**<br>
Perception and camouflage · 2.6.1–2.8<br>
Test recognition across terrain without granting hidden knowledge.

## Authoring and squad decisions

**[09 · Put the preview where the feet will go](09-editor.md)**<br>
Field Orders and editor UX · 2.3–2.8.6<br>
Redesign selection, preview, commit and cancellation.

**[10 · The leader who outran the squad](10-leadership.md)**<br>
Squad intelligence · 2.9<br>
Make group progress a constraint on individual decisions.

**[11 · The second exchange](11-individuals.md)**<br>
Movement and individual behavior · 3.0–3.1<br>
Test recovery, local memory and competing medical tasks.

**[12 · Who did the work in the yard?](12-integration.md)**<br>
Vehicle integration · 3.15 and visual experiments<br>
Separate the crew handoff, infantry contribution and visual effects.

## Transfer tests and unfinished work

**[13 · The driveway is outside the house](13-fire.md)**<br>
Fire and movement · 3.2<br>
Define a stronger completion test and bound accuracy changes.

**[14 · The candidate that stayed a candidate](14-candidate.md)**<br>
Squad coordination · 3.2.5 b18<br>
Compare role outcomes and check transfer across four hillsides.

**[15 · A stale destination outlived its order](15-shared-state.md)**<br>
Shared memory prototype · 3.2.6<br>
Trace a handoff fault and distinguish membership from authority.

**[16 · The next test starts without opponents](16-control.md)**<br>
Proposed movement lab<br>
Specify circles, stance changes and interrupted paths before implementation.

## How to read the journal

The first-person sections reconstruct my design feedback and playtests. Evidence sections draw on local build notes, recorded game events and comparison tables. A *fixture* is a deliberately arranged game scenario for one behavior. A *candidate* is a development build still under evaluation. The diagrams are new illustrations made for this retrospective. Maps show relationships unless their captions identify measured positions.

[My role and contributions](../portfolio/role-and-impact.md) · [Test methods and data](../evidence/README.md) · [Visual index](../figures/README.md)
