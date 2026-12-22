# Decision Log

**Document type:** Architecture and design decisions  
**Status:** Active  
**Version:** 0.3

This log records decisions that affect multiple documents or constrain future implementation. Proposed decisions may be revised when research provides better evidence.

## DEC-001 — Documentation-first development

- **Status:** Accepted
- **Decision:** The current phase produces design documentation, research records, feasibility analysis, diagrams and test plans only.
- **Consequences:** No implementation code or game assets are produced in this phase. Technical claims remain classified by evidence level.

## DEC-002 — RDR2 single-player as target experience

- **Status:** Accepted as current scope
- **Decision:** The initial target is the PC single-player experience of Red Dead Redemption 2.
- **Consequences:** Multiplayer synchronization and RedM are out of scope unless the project scope is explicitly changed.

## DEC-003 — Technical feasibility is continuous

- **Status:** Accepted
- **Decision:** Every major system must be checked against actual RDR2 behavior and available modding interfaces throughout design.
- **Consequences:** A proposed mechanic may be redesigned or replaced when evidence shows that the original approach is unsafe, unreliable or impractical.

## DEC-004 — No unsupported global manipulation assumptions

- **Status:** Accepted
- **Decision:** The project will not assume that all NPCs, animals, missions, doors, interiors or world systems can be globally controlled.
- **Consequences:** Actor ownership, safe filtering, exclusion rules and recovery behavior must be designed before broad world operations.

## DEC-005 — Modular design with shared world-state definitions

- **Status:** Proposed
- **Decision:** Time, hosts, security, infrastructure, hub/economy and presentation are separate design domains but must use shared definitions for simulation phase, player status, location/sector and visit lifecycle.
- **Consequences:** Module boundaries and state ownership must be specified before implementation architecture is finalized.

## DEC-006 — Capture is the intended default failure outcome

- **Status:** Proposed
- **Decision:** Security escalation should normally resolve in capture and visit consequences rather than killing the player.
- **Consequences:** The design must account for player death, mission restrictions, capture interruption and recovery as separate cases.

## DEC-007 — Original identity and assets

- **Status:** Accepted as project direction
- **Decision:** The released project should use original names, lore, dialogue, models, textures, music and audio rather than copying protected Westworld expression.
- **Consequences:** The current working name and fictional corporation are provisional and require a later identity/IP review.

## DEC-008 — Separate runtime and content-loading responsibilities

- **Status:** Accepted as documentation architecture
- **Decision:** Treat ScriptHookRDR2 as the candidate runtime/native interface and LML as the candidate content/file-loading layer. Do not assume one replaces the other.
- **Evidence:** Official ScriptHook description and LML capability documentation, recorded in docs/04 and docs/05.
- **Consequences:** Runtime behavior, content overrides and their compatibility tests must be specified separately.

## DEC-009 — Logical simulation clock as preferred design

- **Status:** Proposed
- **Decision:** Use a WetWorld-owned logical clock as the authoritative source of park phases; treat native RDR2 clock synchronization as optional and unverified.
- **Reason:** The 75-minute schedule can be calculated independently, while safe global game-clock control and mission interactions remain unproven.
- **Consequences:** All systems consume one phase state; they must not implement independent midnight timers. See docs/07.

## DEC-010 — No global NPC shutdown in baseline

- **Status:** Accepted
- **Decision:** Do not base the first playable scope on freezing, clearing tasks from or relocating all ambient NPCs.
- **Reason:** Actor ownership and safe global control have not been established.
- **Consequences:** Prefer a small population of explicitly WetWorld-owned hosts. See docs/04 and docs/06.

## DEC-011 — Native execution context is authoritative

- **Status:** Accepted as design constraint
- **Decision:** Route game-native calls and entity-pool enumeration through the selected ScriptHook-supported script/native context. Do not assume arbitrary worker-thread safety.
- **Evidence:** Public SDK header mirror documents script registration, scriptWait, native invocation and same-thread restriction for entity-pool enumeration.
- **Consequences:** Keep native work bounded and use worker threads only for proven non-native tasks.

## DEC-012 — Owned actor registry is mandatory

- **Status:** Accepted
- **Decision:** WetWorld-owned logical IDs and registry state are authoritative for mod-created actors; global entity scans are discovery snapshots only.
- **Reason:** SDK pool APIs are documented, but community observations report intermittent incomplete town results.
- **Consequences:** Revalidate handles and never perform destructive operations from a single global scan.

## DEC-013 — First host routines must be short and authored

- **Status:** Accepted
- **Decision:** Start with a small number of WetWorld-owned hosts using short scenario anchors or validated local navigation routes.
- **Reason:** Task wrappers exist, but task reliability, route completion and actor restoration have not been tested in the target build.
- **Consequences:** Cross-map autonomous routines and ambient-NPC takeover are excluded from first playable scope.

## DEC-014 — Passenger train arrival is a core requirement

- **Status:** Accepted
- **Decision:** The park visitor journey must include arrival by passenger train at an existing RDR2 station.
- **Reason:** Train arrival is part of the intended world fantasy and the player-facing entry sequence.
- **Consequences:** Location selection must be rail-first. The first implementation design should use normal passenger service and a station with documented ticketed service. Custom train creation, arbitrary track stops and ambient train commandeering are not baseline requirements. See docs/10 and docs/12.

## DEC-015 — Station is the arrival node; park is a separate sector

- **Status:** Accepted as design constraint
- **Decision:** The station/platform is the arrival boundary. The park must occupy a contiguous, walkable sector beyond it, connected by an authored visitor route.
- **Reason:** A station marker alone does not establish a viable park footprint, NPC routine space or night operations area.
- **Consequences:** Survey platform-to-entrance traversal, service access, perimeter, navmesh, streaming and mission interference before selecting a location.

## DEC-016 — Emerald Station is first survey candidate, not final location

- **Status:** Proposed
- **Decision:** Survey Emerald Station first, then compare Riggs Station and Wallace Station.
- **Reason:** Desk research suggests Emerald Station offers a promising Heartlands context; no candidate has been measured or tested in-game.
- **Consequences:** No final location decision or map editing until the acceptance criteria in docs/12 are passed.

## DEC-017 — Actor spawn and cleanup are one lifecycle

- **Status:** Accepted as design constraint
- **Decision:** Model validation, streaming, creation, ownership registration, handle revalidation and cleanup must be specified as one idempotent actor lifecycle.
- **Reason:** NativeDB references document candidate interfaces but do not prove reliable runtime behavior, handle persistence or cleanup semantics.
- **Consequences:** No blind respawn, global deletion or cleanup based on one pool scan. First validation uses one disposable owned actor. See docs/11.


## DEC-018 — Native passenger service is the baseline arrival mechanism

- **Status:** Accepted as design direction; route reliability unverified
- **Decision:** Use existing passenger train service for the visitor's arrival wherever possible. Do not make custom train creation, locomotive control, arbitrary stopping or forced disembarkation a baseline dependency.
- **Evidence:** Public station maps, community train-service analysis and gameplay footage document candidate routes, including Riggs-to-Emerald travel. These sources do not replace exact-build in-game validation.
- **Consequences:** Validate the actual passenger stop, boarding/exit, route, return journey and mission interruption behavior before selecting the park station. See docs/13.
