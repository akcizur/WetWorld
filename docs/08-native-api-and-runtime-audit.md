# Native API & ScriptHook Runtime Audit

**Document type:** Native/API evidence review  
**Status:** Desk research; no runtime validation  
**Version:** 0.2  
**Research date:** 2026-12-22

## 1. What the SDK actually exposes

A publicly available copy of the Script Hook RDR2 SDK header declares:

| SDK symbol | Declared role | Design implication |
|---|---|---|
| scriptRegister(module, main) | Register a script entry point | Runtime is organized around registered script callbacks |
| scriptRegisterAdditionalThread(module, main) | Register an additional script thread | Multiple entry points exist; shared-state and concurrency rules still matter |
| scriptWait(milliseconds) | Yield/wait in the script scheduler | Use the SDK scheduler's intended wait mechanism; avoid blocking sleeps |
| nativeInit(hash), nativePush64(value), nativeCall() | Build and invoke a native call | Validate parameter types and order for every call |
| worldGetAllPeds / Vehicles / Objects | Read handles from internal pools | SDK comment says these calls may only run on the same thread as natives |
| getGameVersion() | Query game version enum | Version checks are part of compatibility handling |
| getGlobalPtr(id) | Access a global variable | SDK comment warns global IDs may differ between patches |
| getScriptHandleBaseAddress(handle) | Resolve handle to internal object pointer | SDK comment warns offsets may differ between patches |

Source: Script Hook SDK header mirror:  
https://github.com/Ked29/rdr2-scripting-environment/blob/main/rdr2%20scripting%20environment/inc/main.h

**Evidence qualification:** This is a public mirror of SDK declarations, not a version-pinned official SDK package. It documents interface shape but does not establish identical behavior in every current game build. Compare it with the exact SDK distributed with the selected ScriptHook binary before implementation.

## 2. Threading and scheduler constraints

The SDK header explicitly indicates:
- use scriptWait to yield a registered script;
- internal entity-pool enumeration must run on the same thread as native calls.

Therefore:
- do not enumerate entities from arbitrary worker threads;
- do not assume native calls are thread-safe;
- do not block the game/script thread with long loops, file operations or waits;
- keep native work bounded per scheduler iteration;
- use worker threads only for operations proven independent of game natives, then marshal results back to the native thread;
- do not access internal object pointers or globals without exact build-specific validation.

A multi-threaded architecture is not automatically safer or faster. The first design should use one authoritative native execution context and a small bounded work queue.

## 3. Entity enumeration risk

A community RDR2 modding/reverse-engineering project reports intermittent zero or incomplete results from worldGetAllPeds in some populated-town scenarios, despite larger buffers. Its author describes this as an observation in that project's test setup.

Source: https://github.com/SIGFAI/garrys-redemption/blob/main/docs/NATIVES.md

This is E1 community evidence, not universal proof that ScriptHook enumeration is broken. It is sufficient to reject the assumption that one global pool scan is a complete, stable source of truth.

Design response:
1. Treat enumeration as a discovery snapshot, not a durable registry.
2. Maintain a WetWorld-owned registry for entities created by the mod.
3. Validate each handle before use and tolerate invalidation.
4. Reconcile only a bounded set of relevant actors around the active sector.
5. Never infer that an entity disappeared solely because one scan omitted it.
6. Avoid destructive bulk operations based on one enumeration result.

## 4. Native reference versus verified behavior

NativeDB is useful for discovering names, hashes, signatures and first-seen game versions. The RDR2 ENTITY namespace lists LOS-related functions including:
- HAS_ENTITY_CLEAR_LOS_TO_ENTITY;
- HAS_ENTITY_CLEAR_LOS_TO_COORD;
- HAS_ENTITY_CLEAR_LOS_TO_ENTITY_IN_FRONT.

Reference: https://www.rdr2mods.com/nativedb/index/entity/

A database entry does not prove physical accuracy in every interior/terrain case, correct trace flags, availability in every ScriptHook build, safety from every script context or acceptable performance under frequent polling.

Each candidate native needs a record of its name, hash, signature, source, first-seen version, wrapper/API availability, call context, tested inputs, observed result and failure cases.

## 5. Candidate native families

This is a research shortlist, not an approved native call list.

| Family | Candidate purpose | Example references | Risk |
|---|---|---|---|
| ENTITY | Handle validity, model, coordinates, heading | GET_ENTITY_COORDS, GET_ENTITY_MODEL, GET_ENTITY_HEADING | Handles can become invalid; coordinates may reflect mount/vehicle context |
| PED | Ped state, scenario state, actor classification | IS_PED_USING_ANY_SCENARIO, IS_PED_DEAD_OR_DYING | State flags do not prove ownership or permission to interrupt |
| TASK | Walk, route, wander, wait, scenario, look-at, flee | TASK_FOLLOW_NAV_MESH_TO_COORD, TASK_GO_STRAIGHT_TO_COORD, TASK_FOLLOW_POINT_ROUTE | Navigation/task completion is not guaranteed |
| SHAPETEST | Ray/shape probes for visibility or obstacles | Exact RDR2 signatures still need confirmation | Async handles, result polling and collision masks require dedicated research |
| TIME | Read or change world clock | Exact candidate names/signatures must be confirmed | Global clock changes may conflict with missions and ambient systems |
| GRAPHICS | Timecycle/presentation changes | Candidate modifier natives from the original concept | Reversibility and scope are unverified |
| AUDIO | Ambient/event/bank control | Candidate audio natives from the original concept | Bank availability, event lifetime and global side effects are unverified |

Do not copy a native name from an older GTA V script or generic RAGE list and assume it is valid for RDR2.

## 6. LOS and perception design

The ENTITY NativeDB includes named LOS queries, making LOS a plausible candidate signal. The security model must still be conservative:
- evaluate a small candidate set after distance/facing prefilters;
- sample at a bounded interval, not every frame for every actor;
- require repeated positive observations before escalating suspicion;
- separate a negative result from an unavailable/invalid query;
- decay suspicion when evidence becomes stale;
- test walls, doors, foliage, glass, height differences and streamed geometry;
- do not claim a native LOS query models human vision, light adaptation or hearing.

A LOS result is one input to authored gameplay logic, not a complete perception system.

## 7. Global memory and raw pointers

The SDK comments about patch-dependent global IDs and object offsets warn against using undocumented internal addresses as a stable architecture.

WetWorld must not make persistent data depend on raw game pointers, hardcoded global IDs, transient entity handles or assumed pool ordering.

Persist logical IDs and project-owned state only. Runtime handles are ephemeral references that must be revalidated before operations.

## 8. Required native validation record

For every native approved later, record:
- exact native name and hash;
- exact signature and parameter semantics;
- source and revision/date;
- minimum/first-seen game version;
- presence in the selected ScriptHook SDK headers;
- allowed calling context/thread;
- expected return values;
- invalid-handle behavior;
- streaming/interior behavior;
- performance sampling;
- side effects and restoration strategy;
- E3 test result in the exact target build.

## 9. Current conclusions

- The SDK provides a scheduler and native-call interface, but its runtime context must be respected.
- Entity pool scans are not accepted as a complete authoritative registry.
- NativeDB entries are research leads, not proof of safe behavior.
- LOS is a plausible perception signal, not a full sensory model.
- Raw pointers and patch-sensitive globals are excluded from persistent architecture.
- The final native allowlist remains blocked on exact SDK/build selection and future in-game tests.

## 10. References

- Script Hook SDK header mirror: https://github.com/Ked29/rdr2-scripting-environment/blob/main/rdr2%20scripting%20environment/inc/main.h
- RDR2 NativeDB ENTITY namespace: https://www.rdr2mods.com/nativedb/index/entity/
- RDR2 NativeDB TASK namespace: https://www.rdr2mods.com/nativedb/index/task/
- ScriptHookRDR2DotNet Tasks wrapper: https://github.com/slipzdev/ScriptHookRDR2DotNet/blob/master/source/scripting_v3/RDR2/Entities/Peds/Tasks.cs
- Community entity enumeration observations: https://github.com/SIGFAI/garrys-redemption/blob/main/docs/NATIVES.md
