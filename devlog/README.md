[Rook](../README.md) / Development journal

# From a field test to a shared squad model

I started with a question about fire and movement. Could I tell, at normal playback speed, who was covering, who was moving and why the squad had stopped? The answer changed how I tested movement, perception, command authority and the handoff between infantry and vehicles.

This retrospective follows the December 2026 builds. The labels follow the original test packages. **First Contact** was the name of both an early scenario and a later restart of the controller. The restart used the internal name **V2**, followed by the **V1 Combat** development waves. The chapters follow the work in order, with the editor history collected in one chapter.

**[Gameplay archive](../media/README.md) · [Measured results](../evidence/README.md) · [Technical portfolio](../portfolio/role-and-impact.md)**

The clips show the original simulation. Player feedback is retrospective. Where a trial survives only in telemetry, I identify the nearest visual reference by its own build. Time in a video starts at the beginning of that excerpt unless a visible simulation clock is specified.

## Early prototypes

**[01 · Isolating contact, casualty response and blast effects](01-field-test.md)**<br>
Field Test 01 · 0.3<br>
Separate a scripted cue from the behavior that follows.

**[02 · Footwork, route following and formation interval](02-footwork.md)**<br>
Patrol to Motor · 0.4–0.8<br>
Measure endpoints, posture and the cost of overlapping controllers.

**[03 · Target acquisition and a first-shot regression](03-reset.md)**<br>
Combat 0.9, RC64 and First Contact<br>
Retire a regression and restore ordinary targeting.

## Testing behavior in the field

**[04 · From cover assignment to a viable firing position](04-cover.md)**<br>
Shared Cover · 1.2–1.6<br>
Track a request through movement, arrival and return fire.

**[05 · Sustained fire and muzzle clearance](05-continuity.md)**<br>
Initiative to Holding Cover · 1.7–2.1<br>
Measure sustained exchanges and diagnose misleading visibility.

**[06 · Reaction to contact on an exposed road](06-road.md)**<br>
Squad Command to Road Trials · 2.2–2.4<br>
Turn a playtest into a time-sequenced regression test.

**[07 · Terrain sampling and endpoint verification](07-terrain.md)**<br>
Spatial Intelligence · 2.5–2.6.1<br>
Check the actual endpoint and budget a wider search.

**[08 · Detection, identification and concealment](08-perception.md)**<br>
Perception and camouflage · 2.6.1–2.8<br>
Test recognition across terrain without granting hidden knowledge.

## Authoring and squad decisions

**[09 · Formation placement and player command authority](09-editor.md)**<br>
Field Orders and editor UX · 2.3–2.8.6<br>
Redesign selection, preview, commit and cancellation.

**[10 · Squad cohesion on the airport approach](10-leadership.md)**<br>
Squad intelligence · 2.9<br>
Make group progress a constraint on individual decisions.

**[11 · Individual fire recovery and casualty awareness](11-individuals.md)**<br>
Movement and individual behavior · 3.0–3.1<br>
Test recovery, local memory and competing medical tasks.

**[12 · Crew control and the dismount handoff](12-integration.md)**<br>
Vehicle integration · 3.15 and visual experiments<br>
Separate the crew handoff, infantry contribution and visual effects.

## Transfer tests and unfinished work

**[13 · Fire control and building entry](13-fire.md)**<br>
Fire and movement · 3.2<br>
Define a stronger completion test and bound accuracy changes.

**[14 · Squad leader survival and transfer across terrain](14-candidate.md)**<br>
Squad coordination · 3.2.5 b18<br>
Compare role outcomes and check transfer across four hillsides.

**[15 · Shared squad state and a stale movement order](15-shared-state.md)**<br>
Shared memory prototype · 3.2.6<br>
Trace a handoff fault and distinguish membership from authority.

**[16 · Movement control test plan](16-control.md)**<br>
Proposed movement lab<br>
Specify circles, stance changes and interrupted paths before implementation.

## How to read the journal

The first-person sections reconstruct my design feedback and playtests. Evidence sections draw on local build notes, recorded game events and comparison tables. A *fixture* is a deliberately arranged game scenario for one behavior. A *candidate* is a development build still under evaluation. The design boards are retrospective illustrations. Gameplay images and test plots are captioned separately. Maps show relationships unless their captions identify measured positions.

[My role and contributions](../portfolio/role-and-impact.md) · [Test methods and data](../evidence/README.md) · [Visual index](../figures/README.md)
