# NPC Ownership, Tasks & Navigation — Technical Specification

**Document type:** Actor lifecycle and behavior specification  
**Status:** Proposed architecture based on reference research; no in-game verification  
**Version:** 0.2  
**Research date:** 2026-12-22

## 1. Scope

This document defines how WetWorld should reason about NPCs without assuming that RDR2 exposes complete ownership, safe global control or deterministic navigation.

The goal is not to replace the game's AI. It is to create a small, bounded set of recognizable WetWorld actors whose behavior can be scheduled, observed and recovered.

## 2. Actor classes and permissions

| Class | Definition | Allowed interaction |
|---|---|---|
| OWNED | Spawned by WetWorld and registered in its own registry | Full project lifecycle, subject to runtime validity and safe-state guards |
| ADOPTED | Existing actor selected for a limited temporary role | Read-only by default; reversible, explicitly tested task changes only |
| AMBIENT | Ordinary world population | Observe only; do not clear tasks, freeze, relocate or delete |
| MISSION | Actor likely controlled by mission/cutscene/script | Exclude from WetWorld control |
| PLAYER | Player ped or player-controlled mount/vehicle context | Never treat as a host |
| UNKNOWN | Classification cannot be established | Exclude from destructive or persistent operations |

The actor registry must store a logical WetWorld ID, class, current runtime handle, model hash, spawn/registration context, sector, lifecycle state and last validation time. A runtime handle is not a permanent identity.

## 3. Task assignment evidence

Community ScriptHookRDR2DotNet source exposes wrappers that call RDR2 task natives for:
- navigation to a coordinate through TASK_FOLLOW_NAV_MESH_TO_COORD;
- straight-line movement through TASK_GO_STRAIGHT_TO_COORD;
- point-route construction and following through TASK_FLUSH_ROUTE, TASK_EXTEND_ROUTE and TASK_FOLLOW_POINT_ROUTE;
- waiting through TASK_STAND_STILL;
- scenario start;
- looking at entities/coordinates;
- task clearing.

Sources:
- https://github.com/slipzdev/ScriptHookRDR2DotNet/blob/master/source/scripting_v3/RDR2/Entities/Peds/Tasks.cs
- https://www.rdr2mods.com/nativedb/index/task/

This is evidence that community wrappers bind these task families. It does not prove every task works for every ped, location, mount state, animation set or game build.

## 4. Navigation strategy

Prefer this order:

1. **Authored scenario anchor:** use a known scenario/interaction point where the game already supports the behavior.
2. **Short navmesh destination:** move between nearby authored waypoints in a validated sector.
3. **Point route:** use only for simple, visible, prevalidated paths; verify the actor reaches each segment.
4. **Straight-line movement:** only in open, unobstructed areas; never as a universal substitute for pathfinding.
5. **Fallback:** stop the routine, remain in place or return to a nearby safe staging point.

Do not design long cross-map routes for the first version. Navmesh availability, doors, fences, slopes, crowds, combat, mounts and streamed geometry can invalidate a route.

## 5. Routine model

A host routine should be a finite state machine with explicit timeouts:

- IDLE_AT_ANCHOR
- PREPARE_ACTION
- PERFORM_ACTION
- MOVE_TO_NEXT_ANCHOR
- WAIT_FOR_COMPLETION
- RECOVER
- SUSPENDED
- DESPAWN_PENDING (owned actors only)

Every action has an entry guard, start condition, maximum duration, completion condition, interruption condition, fallback anchor, retry limit and diagnostic reason.

A task native returning without an error is not proof that the actor completed the intended behavior. Completion must be observed through position/state checks and a timeout.

## 6. Scenario tasks versus authored movement

Scenario tasks are attractive because RDR2 already contains authored interactions, animations and context rules. However, scenario name, placement, heading, model compatibility, entry/exit behavior and task interruption must be validated.

Recommended design:
- choose a small scenario vocabulary;
- bind each scenario to a specific tested anchor;
- validate model/role compatibility;
- do not start a scenario while the ped is mounted, ragdolled, in combat or otherwise busy;
- include an idle fallback if the scenario cannot start;
- do not repeatedly restart a failing scenario.

Do not assume arbitrary scenario strings or generic animations are available for every actor.

## 7. Task interruption policy

Task clearing is high risk even when a wrapper exists.

- Never clear tasks on AMBIENT, MISSION, PLAYER or UNKNOWN actors.
- For OWNED actors, prefer replacing a task through a normal state transition rather than immediate task clearing.
- Use immediate clearing only when the actor is in a known safe state and exact behavior is tested.
- Record task state before temporary changes where restoration is possible.
- If restoration cannot be guaranteed, do not adopt the actor.
- Avoid using CLEAR_PED_TASKS_IMMEDIATELY as a general sleep-mode primitive.

A sleeping host should be represented by WetWorld's logical lifecycle and a tested visual behavior, not by assuming one task-clear native freezes the actor's entire simulation.

## 8. Sleep Mode and midnight transition

Recommended first-version alternatives, in order of safety:
1. Owned host completes its current authored action and moves to a nearby sleep/staging anchor.
2. Owned host performs a validated idle/sleep scenario.
3. Owned host is safely removed from the active sector and recorded in the WetWorld registry for later respawn.
4. If none are reliable, keep the host physically present but stop scheduling new routines; use presentation/UI to communicate shutdown.

Do not globally freeze the town. Do not remove ambient actors to create an empty park.

## 9. Registry and lifecycle

Proposed owned-host lifecycle:
- REQUESTED
- MODEL_LOADING
- SPAWNING
- ACTIVE
- ROUTINE_RUNNING
- SUSPENDED
- CLEANUP_PENDING
- REMOVED
- ERROR

Requirements:
- validate model availability before spawn;
- confirm successful entity creation;
- assign a project logical ID immediately;
- validate handle before each operation;
- detect unexpected death/deletion/stream-out;
- avoid duplicate spawn when state is uncertain;
- cleanup only entities in the owned registry;
- reconcile the registry after load or session interruption.

The exact native/API mechanism for creation, model loading and deletion is not yet selected.

## 10. Performance and scheduling

A first slice should have a small active population. Avoid one expensive native poll per actor per frame.

Suggested logical update classes (design targets, not measured engine limits):
- critical player/security state: modest fixed interval;
- host routine progression: slower interval;
- ambient observation: only when relevant and bounded;
- entity reconciliation: staggered over time;
- diagnostics: event-driven, not continuous verbose logging.

Final intervals must be determined through profiling in the target game. No numerical actor budget is declared until measured.

## 11. Acceptance criteria for future tests

- Owned host can be spawned, registered, observed and cleaned up without affecting ambient actors.
- A host can execute one short scenario or movement task at a validated anchor.
- Task completion and timeout are detected correctly.
- Host can be interrupted and resumed without duplicate tasks.
- Invalidated handles do not crash runtime or cause operations on a different entity.
- A blocked route reaches a safe fallback.
- Save/load or session interruption does not duplicate owned actors.
- No mission actor is modified in the test matrix.

## 12. Open research questions

- Which ped creation/model-loading natives and flags are supported by the selected SDK?
- How does runtime identify invalid handles and ownership reliably?
- Which scenarios are repeatable in the selected park sector?
- What navmesh coverage exists at candidate locations and interiors?
- Can task completion be observed without undocumented internal state?
- How are owned actors affected by streaming, distance culling and save/load?
- Is despawn/respawn safer than keeping actors active but idle?

**Conclusion:** the strongest initial design is a small, explicitly owned host population using short, authored routines in a single validated sector. Arbitrary ambient NPC control and global midnight shutdown remain excluded.
