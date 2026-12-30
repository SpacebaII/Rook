[Rook](../README.md) / [Portfolio](role-and-impact.md) / Engineering process

# Connecting a design decision to an observed result

The most expensive debugging mistake in Rook was treating a requested action as a completed one. A squad could be assigned a good position, reach the wrong side of a wall and spend the next ten seconds firing into it. A log of orders would tell a convincing but incomplete story.

![The development loop moves from a player observation to a controlled scene, instrumentation, and a second test in a normal encounter.](../figures/loop.png)

## The system boundary

| Layer | Responsibility | What can go wrong |
| --- | --- | --- |
| Arma 3 simulation | Native recognition, route execution, animations, weapon handling and damage | A valid-looking request can be delayed, superseded or physically impossible. |
| Rook runtime | SQF decision logic, recent observations, assignments and bounded interventions | Stale evidence, conflicting ownership or repeated re-planning can cancel useful work. |
| Eden and single-player Zeus | Authoring, terrain previews, player edits and live task control | A preview can show an invalid position or a task can keep control after cancellation. |
| Scenario instrumentation | Generate controlled conditions, observe actors, log transitions and measure outcomes | The observer may know more than an actor. Feeding that ground truth back would invalidate a perception test. |
| Offline analysis | Python event matching, CSV aggregation and local review tools | Survivor bias, inconsistent time origins and counting repeated samples as independent trials can all exaggerate progress. |

The experimental group memory is described [separately](../devlog/15-shared-state.md). Each layer above existed in some form during development. Their capabilities changed with the build.

## Where to see each subsystem

| Subsystem | Runtime state | Evidence from the simulation |
| --- | --- | --- |
| Movement | Requested endpoint, measured stop and current posture | [Directional step trial](../devlog/02-footwork.md) and [terrain sampling](../devlog/07-terrain.md) |
| Perception | Observed motion, dated personal report, side identification and directed shot | [Valley and marksman HUD](../devlog/08-perception.md) |
| Command and control | Current task, authority to act and expiry of a temporary request | [Draft against issued movement](../devlog/09-editor.md) and [stale route trace](../devlog/15-shared-state.md) |
| Weapon handling | Eye-level visibility, muzzle clearance and projectile impact | [Recorded 100 m wall trials](../devlog/05-continuity.md) |
| Unit cohesion | Distance to the objective, separation and availability of each role | [Timed approach sequence](../devlog/14-candidate.md) and [role outcomes](../evidence/roles.csv) |

## A repeatable workflow

1. **Preserve a baseline.** Keep a packaged core available. Record which build, scenario, roster and options actually ran. When the question is targeting or movement, isolate competing behavior mods.
2. **Turn a complaint into an observable event.** “The leader leaves everyone” becomes distance to the objective relative to the other surviving members. “They fire at nothing” becomes a chain of sight, posture, clearance, shot direction and impact evidence.
3. **Remove ambiguity.** Use the game's VR test terrain, a single actor or a controlled obstruction. Include disabled behavior, a blocked view or an explicit stop as a negative control where appropriate.
4. **Return to a regular encounter.** Reuse the setup across builds, rotate starts or sides where practical, and test terrain beyond the original example. Keep an authored interruption separate from an actor choosing to act independently.
5. **Review both the trace and the scene.** A per-second sample can miss a half-turn. A camera can make a blocked view appear clear. The two checks answer different questions.
6. **Choose a disposition.** Retain a feature, restrict its scope, roll it back or leave it experimental. Record the next observation that could change that decision.

## Function-level regression testing

The development tools could draft changes quickly. We needed a short loop for rejecting incorrect assumptions before a full simulation.

One early pilot separated three problems and evaluated a first pass against 13 local checks. The suggested changes improved assignment selection and repair-interruption handling. Two recovery checks still failed because an absent reference and a deleted game object did not behave like the assumed equality case. The reviewed change checked ownership and handled the object comparison explicitly.

| Focused suite | Passed | Still failing |
| --- | ---: | --- |
| Earlier RC64 behavior | 9 / 13 | Unserved teammate, first interruption, null reference, deleted object |
| Initial AI-assisted patch | 11 / 13 | Null reference, deleted object |
| Reviewed revision | 13 / 13 | None observed in this fixture |
| Reviewed revision with external medical AI | 13 / 13 | None observed in this fixture |

That was a function-level check on a local Arma server. It did not establish that a full scenario would work. The distinction mattered later when a scripted shared-memory check passed and a live team test was still pending.

## Performance review

The 3.1 controller was checked with 20 squads and 160 simulated characters. Each setting had one short active run. The dedicated simulation's median frequency stayed at 28.8 FPS with individual advice disabled and enabled. The median interval between squad visits increased from 1.80 to 1.87 seconds. The interval between leader reports increased from 3.54 to 3.72 seconds.

A stable median simulation rate can hide a change in scheduling latency. These runs justify tracking update intervals and frame timing separately. They leave rendered client performance, long missions and multiplayer replication open.

## Criteria for the next iteration

- A genuine new player order releases the old task. A copied historical route cannot reclaim movement authority.
- A requested action gets its own observation of execution. Entering a room, returning to shelter and firing near a destination each need independent evidence.
- A focused fixture result must survive a less constrained scenario. If it does not, keep the feature experimental and record the discrepancy.
- A design advantage has to be recognizable at normal speed. Review hesitation, repeated turns, synchronous stops and unintended group separation as well as the totals.

[Inspect the evidence tables](../evidence/README.md) · [Read the candidate decision](../devlog/14-candidate.md)
