[Rook](../README.md) / [Development journal](README.md) / 09

# Formation placement and player command authority

**Field Orders and editor UX · 2.3–2.8.6**

I liked the compact, transparent group editor. I disliked having the same controls on screen for every task. Selecting a formation and seeing a neatly arranged set of dots still left me guessing where the game would put the seventh soldier. That was the part I needed the interface to answer.

![Original Zeus playtest photo showing five selected units extending from a stand of trees onto open ground.](../media/09-treeline.jpg)

*Original playtest photograph · Three markers hug the tree line while the two on the right extend into open ground. The placement problem is visible before anyone opens a menu.*

I wanted to spot this before committing an order. A formation icon can describe a shape, but I need to see which individual would end up beyond the last tree.

## Input routing and waypoint queues

![Early live group menu showing a fire control panel above a general list of orders.](../media/09-palette.jpg)

*Earlier group palette · I liked having commands close to the selection. The same screen mixed a specific fire task with movement, reconnaissance and defensive orders, so I still had to interpret which controls applied.*

An earlier Rook Combat shortcut intercepted a gesture used to queue waypoints. Separately, a patrol routine could stop the leader to use binoculars during an explicit route. The player experienced both as a squad ignoring orders.

The routing fix gave active route legs priority over optional observation and spacing pauses. In the earlier three-route exercise no group finished before the 106-second cutoff. Two ordinary groups later finished in about 49 and 51 seconds. The deliberate walking group took about 111 seconds. The walking result exceeded the old cutoff and should stay separate.

The input test retained a chain of three native points with the palette closed. This exercised programmatic input handling. Physical modifier timing and every third-party editor combination still need human testing.

## Draft, validate and commit

Field Orders 2.3 introduced the distinction between drafting a task and starting one. An ambush draft had a setup location and a watched area. Selecting the preset alone had no movement side effect. Copying a formation preference left the old group's route, active job and individual assignments behind.

**Build 2.3 · Draft and commit a firing line**

![A formation editor shows numbered current positions and gold destinations along a barrier.](../media/09-draft.webp)

At 00:14 five gold markers define the draft. At 00:19 the committed group is closing on the wall. This early workflow preceded the general formation editor.

[Gameplay · 0:21 · MP4 · 4.7 MB](https://raw.githubusercontent.com/SpacebaII/Rook/main/media/09-draft.mp4) · Frames [00:14](../media/09-draft-14.jpg) · [00:19](../media/09-draft-19.jpg)

| 00:14 · Draft facing and assigned posts | 00:19 · Movement after commit |
| --- | --- |
| ![Gold markers show proposed positions at the barrier.](../media/09-draft-14.jpg) | ![The five soldiers are closing on the new line.](../media/09-draft-19.jpg) |

| Task area and activation | Building assignment |
| --- | --- |
| ![A circular sector marker and settings appear for an area task.](../media/09-area.jpg) | ![A separate editor view shows a building with placement controls.](../media/09-eden.jpg) |

The 2.8.5 editor added a context-sensitive entry point for editable AI infantry and a way to bypass the double-click shortcut. Formation placement in 2.8.6 made the transaction visible.

![Reconstructed formation editor. A compact palette sits beside six numbered current and proposed positions, with one point dragged away from a tree.](../figures/placement.png)

*Retrospective design board · The drawing describes the later 2.8.6 interaction. The game recording above shows 2.3.*

| Interaction | System contract |
| --- | --- |
| Hover a fixed formation | Pair each numbered current position with a proposed endpoint. |
| Drag a marker | Modify the draft. The group keeps its existing state. |
| Apply | Revalidate collision, water, slope, spacing and directional shielding. Reject a newly blocked endpoint. |
| Cancel | Discard uncommitted formation edits. |
| Shift-drag | Commit the individual adjustment immediately on release. |

Hovering a tile freezes one assignment set for that preview. The drawing code projects line segments onto the local terrain so they follow a crest. Recomputing the entire formation on every frame would let markers jump while a user was dragging them. Commit performs a fresh validation because a valid slot can become obstructed between hover and release.

Eden is the scenario editor. It can record an undoable placement. Zeus is the live game-master interface. Its soldiers have to walk. The broken lines represent assignments. They cannot forecast the exact path around every object.

## Player override and cancellation

My requirement was that a fresh explicit player move must cancel an older autonomous task. This is a lifecycle problem. Every temporary request needs an owner, an expiry condition and a way to release control when another order takes over. A routine that retries a stale destination can undo a perfectly good interface.

The ground editor covered one outdoor infantry group of 2–16 AI. A group already following a Zeus route retained that route. Indoors used a separate flow. The low-clutter target remained a usable default, a preview that answers a spatial question, and deeper adjustment only when requested.

**Evidence** · Move Orders input and travel checks, Field Orders 2.3 ownership notes, and the 2.8.5–2.8.6 editor guides. The [later handoff investigation](15-shared-state.md) shows how an old destination could still resurface.

---

Previous · [Detection, identification and concealment](08-perception.md)<br>
Next · [Squad cohesion on the airport approach](10-leadership.md)<br>
[Evidence and definitions](../evidence/README.md)
