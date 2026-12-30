[Rook](../README.md) / [Development journal](README.md) / 09

# Put the preview where the feet will go

**Field Orders and editor UX · 2.3–2.8.6**

I liked the compact, transparent group editor. I disliked having the same controls on screen for every task. Selecting a formation and seeing a neatly arranged set of dots still left me guessing where the game would put the seventh soldier. That was the part I needed the interface to answer.

![Reconstructed formation editor. A compact palette sits beside six numbered current and proposed positions, with one point dragged away from a tree.](../figures/placement.png)

*Retrospective interface sketch. The live implementation used ground markers. This drawing illustrates the interaction and does not reproduce a game screenshot.*

## A broken shortcut exposed an ownership problem

An earlier Rook Combat shortcut intercepted a gesture used to queue waypoints. Separately, a patrol routine could stop the leader to use binoculars during an explicit route. The player experienced both as a squad ignoring orders.

The routing fix gave active route legs priority over optional observation and spacing pauses. In the earlier three-route exercise no group finished before the 106-second cutoff. Two ordinary groups later finished in about 49 and 51 seconds. The deliberate walking group took about 111 seconds. The walking result exceeded the old cutoff and should stay separate.

The input test retained a chain of three native points with the palette closed. This exercised programmatic input handling. Physical modifier timing and every third-party editor combination still need human testing.

## Separate the edit from the order

Field Orders 2.3 introduced the distinction between drafting a task and starting one. An ambush draft had a setup location and a watched area. Selecting the preset alone had no movement side effect. Copying a formation preference left the old group's route, active job and individual assignments behind.

The 2.8.5 editor added a context-sensitive entry point for editable AI infantry and a way to bypass the double-click shortcut. Formation placement in 2.8.6 made the transaction visible.

| Interaction | System contract |
| --- | --- |
| Hover a fixed formation | Pair each numbered current position with a proposed endpoint. |
| Drag a marker | Modify the draft. The group keeps its existing state. |
| Apply | Revalidate collision, water, slope, spacing and directional shielding. Reject a newly blocked endpoint. |
| Cancel | Discard uncommitted formation edits. |
| Shift-drag | Commit the individual adjustment immediately on release. |

Eden is the scenario editor. It can record an undoable placement. Zeus is the live game-master interface. Its soldiers have to walk. The broken lines represent assignments. They cannot forecast the exact path around every object.

## Where authority belongs

My requirement was that a fresh explicit player move must cancel an older autonomous task. This is a lifecycle problem. Every temporary request needs an owner, an expiry condition and a way to release control when another order takes over. A routine that retries a stale destination can undo a perfectly good interface.

The ground editor covered one outdoor infantry group of 2–16 AI. A group already following a Zeus route retained that route. Indoors used a separate flow. The low-clutter target remained a usable default, a preview that answers a spatial question, and deeper adjustment only when requested.

**Evidence** · Move Orders input and travel checks, Field Orders 2.3 ownership notes, and the 2.8.5–2.8.6 editor guides. The [later handoff investigation](15-shared-state.md) shows how an old destination could still resurface.

---

Previous · [The patrol nobody saw](08-perception.md)<br>
Next · [The leader who outran the squad](10-leadership.md)<br>
[Evidence and definitions](../evidence/README.md)
