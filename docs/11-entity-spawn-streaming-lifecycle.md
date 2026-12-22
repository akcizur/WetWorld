# Entity Spawn, Streaming & Ownership Lifecycle

**Document type:** Runtime lifecycle specification  
**Status:** Candidate native interfaces identified; safety and behavior unverified in-game  
**Version:** 0.1  
**Research date:** 2026-12-22  
**Scope:** WetWorld-owned NPCs first; vehicles and objects deferred

## 1. Purpose

This document defines the minimum safe lifecycle for a WetWorld-created actor. It does not approve a native allowlist or claim that spawning works in the target build.

The lifecycle must prevent:
- invalid model requests;
- unbounded waits for streaming;
- duplicate actor creation;
- use of stale entity handles;
- accidental manipulation of ambient or mission actors;
- persistent orphan entities after a failed visit;
- destructive cleanup based on incomplete entity-pool scans.

## 2. Candidate native references

The RDR2 NativeDB contains the following candidate entries. Hashes/signatures must be checked against the selected ScriptHook SDK and exact game build before implementation.

| Native | Hash | Reference signature / role | Research status |
|---|---|---|---|
| STREAMING::IS_MODEL_IN_CDIMAGE | `0xD6F3B6D7716CFF8E` | `BOOL(Hash model)` | LIKELY — NativeDB entry |
| STREAMING::IS_MODEL_VALID | `0x392C8D8E07B70EFC` | `BOOL(Hash model)` | LIKELY — NativeDB entry |
| STREAMING::REQUEST_MODEL | `0xFA28FE3A6246FC30` | `void(Hash model, BOOL p1)` | LIKELY — NativeDB entry |
| STREAMING::HAS_MODEL_LOADED | `0x1283B8B89DD5D1B6` | `BOOL(Hash model)` | LIKELY — NativeDB entry |
| PED::CREATE_PED | `0xD49F9B0955C367DE` | NativeDB page lists model, XYZ, heading and trailing flags/unknown parameters | LIKELY — signature details partly uncertain |
| ENTITY::DOES_ENTITY_EXIST | `0xD42BD6EB2E0F1677` | `BOOL(Entity entity)` | LIKELY — NativeDB entry |
| ENTITY::SET_ENTITY_AS_MISSION_ENTITY | `0xDC19C288082E586E` | `void(Entity, BOOL, BOOL)` | LIKELY — persistence/ownership-related behavior described |
| PED::DELETE_PED | `0xCC0EF140F99365C5` | `void(Ped* ped)` | LIKELY — pointer semantics shown by NativeDB |
| STREAMING::SET_MODEL_AS_NO_LONGER_NEEDED | `0x4AD96EF928BD4F9A` | `void(Hash model)` | LIKELY — NativeDB entry |

References:
- CREATE_PED: https://www.rdr2mods.com/nativedb/index/ped/create_ped/
- REQUEST_MODEL: https://www.rdr2mods.com/nativedb/index/streaming/request_model/
- HAS_MODEL_LOADED: https://www.rdr2mods.com/nativedb/index/streaming/has_model_loaded/
- IS_MODEL_VALID: https://www.rdr2mods.com/nativedb/index/streaming/is_model_valid/
- IS_MODEL_IN_CDIMAGE: https://www.rdr2mods.com/nativedb/index/streaming/is_model_in_cdimage/
- DOES_ENTITY_EXIST: https://www.rdr2mods.com/nativedb/index/entity/does_entity_exist/
- SET_ENTITY_AS_MISSION_ENTITY: https://noloxoyt.github.io/RRDR2/n/entity/SET_ENTITY_AS_MISSION_ENTITY.html
- DELETE_PED: https://www.rdr2mods.com/nativedb/index/ped/delete_ped/
- SET_MODEL_AS_NO_LONGER_NEEDED: https://www.rdr2mods.com/nativedb/index/streaming/set_model_as_no_longer_needed/

**Important:** NativeDB is a research index, not the selected SDK contract. A documented native can still have undocumented parameter semantics, build-specific behavior or unsafe call contexts.

## 3. Proposed lifecycle state machine

A WetWorld-owned actor follows one explicit lifecycle:

1. **UNREGISTERED** — no spawn request exists.
2. **REQUESTED** — a logical actor record and spawn request are created.
3. **MODEL_VALIDATION** — verify model hash/type and source availability.
4. **MODEL_LOADING** — request streaming and wait asynchronously through bounded scheduler iterations.
5. **SPAWN_READY** — model is loaded and spawn location is considered safe.
6. **SPAWNING** — invoke the selected creation API once.
7. **HANDLE_VALIDATION** — verify returned handle and expected model/position.
8. **REGISTERED** — assign the handle to the stable WetWorld logical actor ID.
9. **ACTIVE** — actor may receive approved WetWorld tasks.
10. **SUSPENDED** — no new tasks; actor remains tracked.
11. **CLEANUP_PENDING** — actor is owned and cleanup guards pass.
12. **REMOVED** — deletion/release has been confirmed or entity no longer exists.
13. **ERROR / UNKNOWN** — result cannot be established; do not retry blindly.

Transitions must be idempotent. A repeated request for the same logical actor must not spawn a second ped when the first request's outcome is uncertain.

## 4. Model streaming protocol

Candidate sequence:

1. Resolve a model identifier to a hash using the selected runtime's documented hash method.
2. Validate that the model exists in the game data and is a valid ped model.
3. Request the model.
4. Return control to the ScriptHook scheduler; do not block the native thread in a long wait loop.
5. Poll the loaded state at a bounded interval.
6. Enforce a timeout and retry budget.
7. If loading fails, cancel the spawn request and release the model request as appropriate.
8. Only proceed when the model is loaded and the spawn location passes validation.
9. After successful creation and actor registration, release the model streaming request when no longer needed by the spawn operation.

The model request is not the same thing as entity ownership. Releasing a model request does not delete the created actor. Likewise, marking an entity as no longer needed is not the same as immediately deleting it.

## 5. Spawn location preconditions

Before creating an actor:
- the target sector is active and streamed;
- the spawn coordinate is within the approved sector boundary;
- collision/ground availability is confirmed using a separately validated method;
- the point is not on a track, platform edge, road lane, water surface, cliff or mission staging area;
- the point is not occupied by the player, a vehicle or another owned actor;
- the actor's model and intended scenario are compatible;
- no protected game state is active;
- the actor count budget is not exceeded.

A valid model does not imply a valid spawn location. A valid coordinate does not imply loaded collision or navigation.

## 6. Creation and ownership registration

After creation:
1. Check that the returned handle is nonzero/valid according to the selected API.
2. Check entity existence.
3. Check that the model matches the requested model.
4. Check that position/sector is within tolerance.
5. Register a stable WetWorld logical ID immediately.
6. Store the transient handle, model hash, spawn request ID, sector, lifecycle state and creation timestamp.
7. Apply mission-entity/persistence flags only if their exact effects and restoration behavior are proven necessary.
8. Start no routine until registration is committed.

The stable identity is the WetWorld logical ID, not the game handle. Handles can become invalid after deletion, streaming or game-side lifecycle changes.

## 7. Registry record

Minimum logical record:

| Field | Purpose |
|---|---|
| actor_id | Stable WetWorld identifier |
| actor_class | OWNED / ADOPTED / AMBIENT / MISSION / PLAYER / UNKNOWN |
| model_hash | Expected model |
| runtime_handle | Ephemeral current handle; never persisted as durable identity |
| spawn_request_id | Idempotency key for spawn attempts |
| sector_id | Approved location boundary |
| lifecycle_state | Current state machine state |
| ownership_reason | Why WetWorld is allowed to manage this actor |
| created_at_session | Session-relative creation time |
| last_validated_at | Last successful existence/model/sector check |
| current_task_id | WetWorld task reference, if any |
| cleanup_state | Pending / completed / unresolved |
| diagnostic_code | Last failure or recovery reason |

Do not persist raw pointers, pool indices, entity addresses or transient handles as long-term identity.

## 8. Handle validation and streaming

Before every operation that changes an entity:
- verify the handle is still valid;
- verify the entity exists;
- verify the entity still matches the expected model/actor record;
- verify it remains within the intended ownership and sector scope;
- verify no protected game state or task conflict exists.

A missing handle must not trigger immediate respawn. First reconcile the logical actor record and determine whether the entity was deleted, streamed out, culled, or merely omitted from an enumeration snapshot.

Entity-pool enumeration is a discovery/reconciliation aid only. The owned registry remains authoritative for WetWorld-created actors.

## 9. Cleanup policy

Cleanup has two distinct operations:

### A. Release model streaming request
Use the model release mechanism after the spawn operation no longer needs the model. This does not imply the actor has been deleted.

### B. Remove owned actor
Only consider explicit deletion when:
- actor class is OWNED;
- logical actor record is authoritative;
- handle is revalidated;
- actor is not in a protected mission/cutscene/player interaction;
- no player or other entity is attached/occupying a critical interaction;
- cleanup is idempotent and recorded.

The NativeDB entry for DELETE_PED uses a Ped pointer parameter. The exact wrapper-level pointer handling must be confirmed in the selected SDK. Do not pass a guessed pointer or use an unverified signature.

For actors that can safely be allowed to leave engine management, a no-longer-needed mechanism may be an alternative, but its eventual deletion timing is not deterministic. It is not a substitute for confirmed cleanup where the project requires immediate removal.

Never call broad area removal or global ped deletion as a cleanup shortcut. Never delete ADOPTED, AMBIENT, MISSION, PLAYER or UNKNOWN actors.

## 10. Mission-entity flag caution

SET_ENTITY_AS_MISSION_ENTITY is described as making an entity persistent so it is not automatically removed by the engine. This is not a complete ownership system and can increase the risk of orphan entities if cleanup fails.

Do not mark every nearby entity as a mission entity. Apply any persistence flag only to a newly created, positively identified WetWorld-owned entity, and only after testing:
- whether it survives distance streaming;
- whether it survives mission/cutscene transitions;
- whether it persists across save/load;
- whether cleanup reliably removes it;
- whether it conflicts with other scripts.

## 11. Failure and recovery table

| Failure | Required response |
|---|---|
| Invalid/unknown model | Cancel before requesting stream |
| Model never loads | Timeout; release request; record failure |
| Sector not streamed | Defer spawn; do not force placement |
| Collision unavailable | Defer until confirmed or choose another authored anchor |
| Spawn returns invalid handle | Mark ERROR; do not create repeated duplicates |
| Model/position mismatch | Attempt one guarded cleanup if ownership is certain; otherwise quarantine record |
| Handle becomes invalid | Mark unresolved; reconcile before respawn |
| Actor unexpectedly dies | Preserve logical record; decide authored recovery policy |
| Cleanup native fails | Retain unresolved record; never fall back to global deletion |
| Script stops mid-spawn | Reconcile pending request on next initialization before issuing another spawn |

## 12. First validation sequence

No in-game tests have been run. Future tests must be isolated and use a disposable save:

1. Verify model validity checks against a known base-game ped.
2. Request and load one model with a bounded scheduler loop.
3. Confirm timeout behavior with an invalid model.
4. Create exactly one ped at a safe open-world coordinate.
5. Validate returned handle, existence, model and coordinates.
6. Register it in a logical owned-actor record.
7. Assign one harmless short task only after spawn validation.
8. Remove only that owned ped and confirm it no longer exists.
9. Repeat while moving out of and back into streaming range.
10. Repeat after interruption, save/load and a mission/cutscene boundary.
11. Confirm no ambient or mission actors are modified.
12. Record game build, ScriptHook distribution, SDK revision, model hash, native signatures, logs and reproduction steps.

## 13. Current conclusion

The reference surface for a basic ped spawn lifecycle exists in NativeDB and community examples. The exact SDK contract, model availability, creation flags, collision readiness, handle lifetime, mission-entity semantics and cleanup behavior remain unverified.

**Status:** LIKELY for the existence of candidate native interfaces; UNKNOWN for reliable lifecycle behavior in the target build; BLOCKED for implementation approval until exact SDK/build selection and E3 validation.
