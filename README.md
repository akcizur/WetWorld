# WetWorld

**Red Dead Redemption 2 — Westworld-inspired simulation mod**

WetWorld is a pre-production project for a single-player RDR2 modification built around the contrast between an apparently living Western theme park and the hidden operational system behind it.

> **Current project phase: Documentation, research and feasibility analysis only.**
>
> No gameplay code, plugin implementation, scripts, models, textures, audio assets or game-file modifications are being produced in this phase.

## Project principles

1. Design the intended player experience before selecting implementation details.
2. Validate every important design against the actual behavior and limitations of RDR2.
3. Treat technical feasibility as an ongoing activity, not a final review.
4. Prefer robust alternatives over fragile implementations that only work in ideal conditions.
5. Keep modules coherent: time, NPCs, security, world state, transport, apartment, economy, UI and persistence must agree.
6. Mark facts, proposals and unknowns explicitly.
7. Do not silently convert assumptions from the initial concept into technical requirements.

## Documentation map

- [Project charter](docs/00-project-charter.md)
- [World & simulation bible](docs/01-world-and-simulation-bible.md)
- [Feasibility and research register](docs/02-feasibility-and-research-register.md)
- [Decision log](docs/03-decision-log.md)
- [RDR2 engine capability audit](docs/04-rdr2-engine-capability-audit.md)
- [ScriptHookRDR2 & LML compatibility](docs/05-scripthook-lml-compatibility.md)
- [Cross-system feasibility matrix](docs/06-system-feasibility-matrix.md)
- [Simulation clock & operating schedule](docs/07-simulation-clock-and-schedule.md)
- [Native API & ScriptHook runtime audit](docs/08-native-api-and-runtime-audit.md)
- [NPC ownership, tasks & navigation](docs/09-npc-ownership-tasks-and-navigation.md)
- [Location & rail access](docs/10-location-and-rail-access.md)
- [Entity spawn, streaming & ownership lifecycle](docs/11-entity-spawn-streaming-lifecycle.md)
- [World sector validation plan](docs/12-world-sector-validation-plan.md)
- [Rail service & visitor arrival flow](docs/13-rail-service-and-arrival-flow.md)

## Status vocabulary

- **Verified** — supported by reproducible testing or authoritative technical evidence.
- **Proposed** — a design direction that has not yet been validated.
- **Unverified** — an assumption or technical claim requiring research.
- **Blocked** — cannot proceed until a dependency or uncertainty is resolved.
- **Rejected** — investigated and deliberately not selected.

## Evidence convention

New research dossiers (docs/10 onward) separate status from evidence class:

- **E0** — official SDK/source or primary project documentation.
- **E1** — community source, repository or reproducible community report.
- **E2** — NativeDB, wrapper or reverse-engineered interface reference.
- **E3** — reproducible in-game test on the exact target build.
- **E4** — tested in an integrated WetWorld prototype.

Older documents retain a historical confidence-oriented E0–E4 convention until a documentation normalization pass. Do not compare their numeric E labels mechanically with the new source-class convention.

## Working method

Each system is documented through its purpose, player-facing behavior, lifecycle, states, transitions, dependencies, failure cases, technical constraints, research evidence and acceptance criteria.

A design is not considered implementation-ready merely because its intended behavior is described. Its dependencies and feasibility must also be understood.

## Non-goals of the current phase

- Writing C++, Lua, JavaScript or other implementation code.
- Building or compiling an ASI plugin.
- Creating or editing game assets.
- Claiming that a native, framework feature or engine behavior works without evidence.
- Treating a conceptual simulation or paper test as a successful in-game test.

See the documents in `docs/` for the evolving specification.

## Current research findings (2026-12-22)

- ScriptHookRDR2 and Lenny's Mod Loader have distinct responsibilities: runtime native access versus game-file/content loading.
- No gameplay feature has E3/E4 in-game verification yet.
- The 75-minute day model has been recalculated; it implies 50 minutes public operation, 6 minutes 15 seconds closing and 18 minutes 45 seconds closed operation.
- A WetWorld-owned logical clock is the preferred design direction; synchronization with RDR2's native clock remains unverified.
- Global NPC shutdown, arbitrary custom interiors, autonomous drones and a destructive world reset are not accepted as baseline assumptions.
- Passenger train arrival is a core requirement. The first design should use normal passenger service to an existing ticketed station; custom train creation and arbitrary stopping are deferred.
- Emerald Station is the first location survey candidate; Riggs Station and Wallace Station are alternatives. Community gameplay footage documents a Riggs-to-Emerald journey, but exact-build passenger-stop reliability remains untested. No park location has been selected.
- NativeDB references document candidate model streaming, ped creation, entity existence, mission-entity and deletion interfaces; reliable spawn/cleanup behavior remains untested.

## Latest technical findings (2026-12-22)

- The public ScriptHook SDK header declares script registration, scriptWait, native invocation and entity-pool enumeration. It restricts pool enumeration to the same thread as native calls.
- Entity-pool enumeration is treated as a snapshot, not an authoritative actor registry; community reports describe intermittent incomplete results in populated towns.
- NativeDB entries and ScriptHookRDR2DotNet wrappers establish research leads and wrapper usage, not guaranteed runtime behavior in the target build.
- NPC routines are scoped to WetWorld-owned actors and short, validated routes. Ambient and mission actors remain excluded from destructive task operations.
- LOS is a candidate perception signal only; it is not equivalent to human vision or complete sensory simulation.
- Actor creation, ownership registration, handle validation and cleanup are specified as one idempotent lifecycle.
- No in-game train, location, navmesh or spawn lifecycle test has been performed.
- Rail arrival is specified around native passenger service; arrival detection, return travel and no-service recovery remain unverified.
