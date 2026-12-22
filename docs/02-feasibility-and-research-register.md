# Feasibility & Research Register

**Document type:** Technical research control  
**Status:** Initial register — no in-game verification claimed  
**Version:** 0.1

## 1. Purpose

This register prevents the design from treating assumptions as facts. Every major mechanic must be mapped to the behavior of RDR2, the available modding interfaces and the limitations of the target game build.

A feature may be:
- conceptually desirable but technically unknown;
- technically possible but unreliable in real gameplay;
- possible only with a different design;
- dependent on custom assets or external tools;
- unsuitable for the first release.

## 2. Evidence levels

| Level | Meaning | Acceptable evidence |
|---|---|---|
| E0 | Idea only | Design discussion |
| E1 | Plausible | Documentation or credible community research |
| E2 | Technically supported | Relevant native/framework behavior confirmed in reliable references |
| E3 | Reproduced | Repeatable isolated test in the target game build |
| E4 | Integrated | Tested with dependent systems and normal gameplay conditions |

A feature is not “verified in game” at E0, E1 or E2.

## 3. Initial feasibility register

| ID | Topic | Current status | Main uncertainty | Required investigation |
|---|---|---|---|---|
| F-001 | Game clock control | Unverified | Interaction with missions, cutscenes, sleep and save/load | Research time natives and interruption behavior |
| F-002 | Global or regional NPC identification | Unverified | Distinguishing ambient, mission, scripted and mod-created actors | Research entity pools, ownership/tagging and safe filtering |
| F-003 | NPC task interruption | Unverified | Whether clearing tasks breaks ambient or mission behavior | Identify safe scope and restoration strategy |
| F-004 | NPC routine scheduling | Proposed | Reliability of task assignment and location reconciliation | Research task natives, navigation and actor lifecycle |
| F-005 | NPC freeze/sleep state | Unverified | Animation, physics, collision and persistence side effects | Compare task-based, animation-based and selective despawn approaches |
| F-006 | Host servicing/relocation | Unverified | Carrying, vehicle attachment, interior access and animation availability | Research existing animations, entity attachment and fallback staging |
| F-007 | Security perception | Unverified | LOS reliability, FOV, occlusion, lighting and acoustic inputs | Research shape tests, entity visibility and available world data |
| F-008 | Security navigation | Unverified | Pedestrian/vehicle path reliability in selected sectors | Survey navmesh, tasks, obstacles and route alternatives |
| F-009 | Custom drones | Unverified | Model, movement, collision, camera and lighting requirements | Assess entity/vehicle basis and custom asset requirements |
| F-010 | Custom lighting | Unverified | Native light limits, visual quality and performance | Research lighting natives and asset-based alternatives |
| F-011 | Timecycle transition | Unverified | Availability, naming, blending and conflicts with weather/timecycle | Inspect supported modifiers and test behavior |
| F-012 | Interior access | Unverified | Door states, collision, streaming and inaccessible interiors | Build a location/interior compatibility inventory |
| F-013 | Hub/apartment | Proposed | Suitable existing interior versus custom map/interior | Compare teleport staging, interior assets and streaming |
| F-014 | Train/transport transition | Proposed | Physical vehicle sequence versus controlled loading transition | Research entity streaming and transition reliability |
| F-015 | Player capture | Unverified | Forced animation, damage handling, death state and recovery | Research player control, ragdoll, fade and teleport safety |
| F-016 | Penalties and account | Proposed | Persistence, save/load, duplicate events and reset handling | Define authoritative state and persistence options |
| F-017 | Mission compatibility | Unverified | Conflicts with story scripts, cutscenes and mission actors | Define exclusion/suspension rules and test cases |
| F-018 | Performance budget | Unverified | Entity counts, native call frequency, raycast cost and lighting cost | Establish measurement methodology and target hardware |
| F-019 | Framework compatibility | Unverified | Exact ScriptHookRDR2/LML versions and interactions | Maintain version/build matrix and verify each dependency |
| F-020 | Configuration and content data | Proposed | Reload behavior, validation and failure handling | Compare feasible data formats and parser constraints |

## 4. Mandatory research record

Every investigated item should eventually include:
- question and reason for investigation;
- exact game build and mod framework versions;
- authoritative documentation or source reference;
- known limitations and contradictory evidence;
- test setup, if tested;
- observed result;
- confidence level;
- design consequence;
- fallback option;
- related systems affected.

## 5. High-risk assumptions from the initial concept

### 5.1 Freezing every NPC within a radius

A blanket operation may affect ambient actors, mission actors, scripted scenes, animals or entities owned by other systems. The design should prefer explicit host ownership and selective state transitions. If ownership cannot be established reliably, a safer visual or staging-based alternative must be considered.

### 5.2 Exact midnight timing

A precise wall-clock trigger is not sufficient. The system needs a simulation phase controller that can pause, defer, resume or recover when the base game enters a mission, cutscene, loading transition or other protected state.

### 5.3 Security detection mathematics

A formula is only a design model until its inputs can be obtained reliably. FOV, LOS, illumination and noise must each be tied to available game data or an explicitly designed approximation. Detection should use confidence and time accumulation rather than assume perfect sensing.

### 5.4 Vehicle waypoint playback

Recorded coordinates alone do not guarantee safe movement. Terrain, traffic, collisions, dynamic actors, streaming and vehicle physics can invalidate a route. Each route needs recovery behavior and a fallback that does not cause repeated teleporting or visible snapping.

### 5.5 Global world reset

A morning reset must not indiscriminately erase or reposition unrelated game entities. It needs a defined ownership boundary and a recovery policy for player, host, security, vehicle and visit states.

## 6. Research priorities

**Priority 0 — foundational compatibility**
1. Supported RDR2 PC builds and current ScriptHookRDR2 compatibility.
2. LML capabilities and asset-loading boundaries.
3. Script execution model, native call constraints and safe tick behavior.
4. Mission/cutscene detection and safe suspension strategy.

**Priority 1 — core simulation**
5. Clock control and phase transitions.
6. Entity pools, actor identification and ownership.
7. NPC tasks, animation and navigation.
8. Player control, capture and recovery.

**Priority 2 — stealth and world presentation**
9. LOS/perception and acoustic approximation.
10. Lighting/timecycle/audio controls.
11. Interiors, doors, streaming and transitions.
12. Vehicle and custom-entity feasibility.

**Priority 3 — production readiness**
13. Persistence and save/load recovery.
14. Performance profiling.
15. Compatibility with common mods.
16. Packaging, diagnostics and user configuration.

## 7. Current conclusion

No major gameplay system is yet classified as E3 or E4. This is intentional: the project is in documentation and research phase, and no in-game test has been claimed.

The next research pass should establish the exact target game build and the supported capabilities of the candidate modding frameworks before any detailed technical architecture is treated as final.

## 8. Research addendum — 2026-12-22

### Findings recorded

- ScriptHookRDR2 is documented as the native-call interface for custom ASI plugins. The official page lists v1.0.1491.17 (2023-02-09) and supported patches 1.0.1207.58/1491.17 and above. This does not replace testing against the exact installed executable.
- LML documents file replacement and selected data-file merge/manifest capabilities. Its own notes qualify data merging as parser-dependent and YMAP/YTYP support as experimental.
- A separate ScriptHookRDR2 V2 listing exists; it must not be conflated with the official Alexander Blade distribution.
- A native database is a discovery reference, not proof that a native is exposed or safe in the selected runtime.
- The original 75-minute schedule has been recalculated in docs/07. Its arithmetic is coherent under the stated assumptions, but native game-clock control remains unverified.

### Register status changes

| ID | Updated status | Reason / next action |
|---|---|---|
| F-001 Game clock control | Unverified; logical clock preferred | Separate logical schedule from native clock; research interruption and synchronization |
| F-002 NPC identification | High risk / unverified | Define owned, adopted, ambient, mission and unknown actor classes |
| F-003 NPC task interruption | High risk / unverified | Limit first design to WetWorld-owned actors |
| F-005 NPC freeze/sleep | Not accepted as global operation | Replace blanket freeze with owned-host lifecycle |
| F-007 Security perception | Unverified | Treat LOS/light/noise as separate signals; test independently |
| F-008 Security navigation | Unverified | Start with finite routes in one bounded sector |
| F-009 Custom drones | Deferred | Replace in first scope with ground patrol/lookout actors |
| F-010 Custom lighting | Unverified | Begin with reversible presentation changes only |
| F-012 Interior access | Unverified | Prefer existing accessible spaces; create location dossier |
| F-013 Hub/apartment | Proposed alternatives required | Compare existing interior, menu-like hub and controlled transition |
| F-014 Train/transport | Deferred | Prefer a fade/transition over a custom transport dependency |
| F-015 Player capture | High risk / unverified | Define safe-state guards, timeout and recoverable fallback |
| F-016 Persistence | Unverified | Specify versioned visit ledger and idempotent outcomes |
| F-017 Mission compatibility | Critical blocker | Protected-state detection and defer/resume policy required |
| F-019 Framework compatibility | Partially documented; exact matrix unknown | Record exact executable, ScriptHook, SDK, ASI loader and LML versions |

### Updated research order

1. Record the exact target RDR2 executable build and distribution.
2. Obtain and inspect the chosen ScriptHook SDK; establish callback/thread model.
3. Compare official ScriptHook and V2 provenance/API before selecting one.
4. Verify the current LML artifact and test only the intended file formats.
5. Establish safe entity ownership and actor lifecycle.
6. Establish mission/cutscene/loading protection.
7. Validate logical clock independently of the native game clock.
8. Only then specify host, security, capture and persistence behavior.

No in-game test has been performed. E3/E4 remain unassigned.


## 9. Native/runtime and actor research addendum — 2026-12-22

| ID | Updated status | Evidence / design change | Next action |
|---|---|---|---|
| F-002 Entity enumeration | Partially documented; reliability unverified | SDK declares worldGetAllPeds/vehicles/objects; SDK comment restricts calls to native thread. Community report notes intermittent incomplete results in towns. | Verify on exact target build; owned registry is mandatory regardless |
| F-003 NPC task interruption | Native wrappers documented; safety unverified | Community wrapper exposes clear-task calls. Existence does not establish safety for ambient/mission actors. | Restrict destructive task changes to OWNED actors and test restoration |
| F-004 NPC routine scheduling | Plausible; task behavior unverified | Wrapper exposes navmesh, point-route, scenario and wait task families. | Validate one short routine in one sector |
| F-005 NPC freeze/sleep | Global freeze rejected as baseline | Task clearing is not proof of full actor freeze or stable sleep state. | Prefer owned-host routine completion, idle scenario or controlled despawn |
| F-007 Security perception | LOS query names documented; accuracy unverified | ENTITY NativeDB lists entity/coordinate LOS queries. | Test occlusion classes and sample cadence; use repeated observations |
| F-019 Framework compatibility | SDK surface partially documented | Public SDK header mirror declares scheduler, native-call and pool APIs; exact installed SDK still unknown. | Pin exact RDR2 build and compare official SDK package |

### New design constraints

- Native calls and pool enumeration must remain on the supported script/native execution context unless the selected SDK explicitly documents otherwise.
- Do not use global pool enumeration as the authoritative source of owned NPCs.
- Every created host needs a project-owned logical ID and a revalidated transient game handle.
- Never clear tasks on ambient, mission, player or unknown actors.
- Treat LOS as one probabilistic/authored input; do not model it as complete vision/hearing.
- No native has E3 evidence. All findings remain desk research until tested in the exact target build.
