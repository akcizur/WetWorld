# WetWorld — Cross-System Feasibility Matrix

**Document type:** System architecture and risk matrix  
**Status:** Proposed architecture with unresolved feasibility  
**Version:** 0.2  
**Research date:** 2026-12-22

## 1. Purpose

This matrix connects the player experience to engine dependencies, failure modes and fallback designs. It prevents a system from being considered feasible in isolation when it depends on an unproven capability elsewhere.

Status values:
- **E0 / Unknown:** no supporting evidence.
- **E1 / Plausible:** credible references or prior modding examples exist.
- **E2 / Interface documented:** relevant interface or file capability is documented.
- **E3 / Reproduced:** isolated in-game test passed.
- **E4 / Integrated:** dependent systems and normal gameplay tested.

No row is E3 or E4. This document retains the historical confidence-oriented E labels; docs/10 onward use the source-class convention documented in docs/02.

## 2. System matrix

| System | Player-facing requirement | Main dependency | Evidence | Primary risk | Safer fallback |
|---|---|---|---:|---|---|
| TimeLoopManager | Coherent day/closing/night cycle | Logical clock, phase scheduler, optional game-clock mapping | E0 | Global clock manipulation conflicts with base game | Mod-owned logical clock; world clock remains authoritative |
| HostAIManager | Hosts appear to follow routines and shut down | Ped selection, task assignment, navigation, actor lifecycle | E0 | Ambient/mission actor corruption | Small mod-owned host population; authored routine zones |
| Host memory/anomalies | Repeated behavior and recognizable deviations | Stable host identity and persistent visit data | E0 | Identity changes after despawn/load | Memory attached to WetWorld host IDs, not transient ped handles |
| SecurityManager | Search, detect, escalate and capture | Security ownership, LOS, navigation, player state | E0 | Unreliable perception and navigation | Authored detection zones, simple distance/facing rules, finite patrol routes |
| InfrastructureManager | Entrances, service areas and rail arrival | Existing station, passenger service, platform access, walkable sector, streaming and collision | E1/E2 references; runtime UNKNOWN | Passenger-service assumptions or sector geometry fail in target save/build | Use another ticketed station; redesign footprint before considering custom rail control |
| HubApartmentManager | Hub, terminal, equipment and visit results | Safe transition, UI, persistence, inventory rules | E0 | Custom interior and save-state complexity | Menu-like hub or existing accessible interior |
| DiegeticUIManager | Clock, warnings, notices and feedback | UI drawing/input and phase state | E1 | Input conflicts and readability | Minimal HUD prompts; no custom world props required |
| Lighting/audio layer | Reveal the hidden facility at night | Timecycle, light/audio natives, banks and asset overrides | E0/E1 | Unsupported or globally intrusive effects | Few reversible visual cues; authored audio after validation |
| Economy/penalties | Consistent account and fines | Persistent state, event identity, recovery | E0 | Duplicate charges or corrupted records | Append-only visit ledger with idempotent outcome IDs |
| Persistence | Remember visits and host state | File API, schema versioning, save/load lifecycle | E0 | Corruption and partial writes | Versioned mod-owned data with recovery design |
| Custom drones | Visible autonomous surveillance | Model, movement, collision, camera, light and AI | E0 | High content and runtime complexity | Ground patrols, lookout actors or static props |
| Custom vehicles | Modern security transport | Vehicle asset, handling, spawn and pathing | E0 | Vehicle systems and art-direction mismatch | Reuse existing wagons/vehicles with narrative dressing |
| Morning reset | Restore park and close visit | Ownership tracking, cleanup, persistence reconciliation | E0 | Destructive global cleanup | Reset only tracked WetWorld entities; leave base world untouched |

## 3. Dependency path

The critical path is:

1. **Target environment** — exact game build, platform and modding runtime.
2. **Runtime proof** — plugin loading, supported callback context and harmless native invocation.
3. **Ownership model** — safe creation/tracking/removal of WetWorld-owned entities.
4. **Logical session clock** — deterministic phase state independent of global clock assumptions.
5. **One host routine** — bounded actor lifecycle and restoration.
6. **One security patrol** — finite route and simple, explainable detection.
7. **Recovery path** — capture/exit and idempotent session close.
8. **Persistence** — only after session lifecycle is stable.
9. **Content expansion** — sectors, custom peds, lighting, vehicles and optional drones.

This is a future dependency plan, not authorization to begin coding.

## 4. Cross-system invariants

### 4.1 One authoritative visit state

A visit has exactly one lifecycle state at a time:
- NOT_STARTED
- PREPARING
- ACTIVE_PUBLIC
- CLOSING
- ACTIVE_CLOSED
- ENDING
- RECOVERY_REQUIRED
- COMPLETED
- ABORTED

These are proposed identifiers. Legal transitions and guards require a later state-machine specification.

### 4.2 One authoritative simulation phase

TimeLoopManager owns the phase decision. Other systems subscribe to phase changes; they do not independently infer phase from wall-clock time or local timers.

### 4.3 Entity ownership

Every entity created by WetWorld needs a stable logical ID and ownership record. A transient game handle is not a durable identity. Unknown or mission-owned entities are excluded from destructive operations.

### 4.4 Idempotent outcomes

A visit result, penalty, cleanup or reset must be safe to process more than once. Every final outcome needs a unique visit identifier and one authoritative commit point.

### 4.5 Protected game states

Mission, cutscene, loading, death, ragdoll, menu and player-control transitions are protected conditions. Until safe detection is proven, defer risky operations rather than guess.

## 5. Failure-mode requirements

| Failure | Required behavior |
|---|---|
| ScriptHook unavailable | Disable runtime features; do not partially start simulation |
| LML unavailable | Continue only if configuration does not require custom content |
| Actor handle invalidated | Mark actor unresolved; never reuse stale handle |
| Host route blocked | Stop/replan once, then return to safe staging or abandon routine |
| Security cannot reach target | Search last known location or return to patrol; do not teleport visibly |
| LOS query inconclusive | Do not confirm detection from one uncertain sample |
| Phase transition interrupted | Persist pending transition and resume only after safe state |
| Capture fails | Cancel capture, preserve player control and resolve visit as interrupted |
| Save/load mismatch | Reconcile from versioned visit record; avoid duplicate fines/entities |
| Cleanup partially fails | Retry only tracked owned entities; record unresolved cleanup |
| Train service unavailable | Suspend or abort arrival before the player is stranded; do not commandeer an ambient train as an automatic fallback |
| Platform-to-park route blocked | Select another authored route or reject the sector; do not force teleportation |
| Model stream timeout | Cancel the spawn request and preserve an unresolved diagnostic record |
| Spawn outcome uncertain | Reconcile by logical spawn request before any retry |

## 6. Initial playable scope recommendation

The first playable scope should avoid the most expensive assumptions:
- one bounded park sector attached to an existing passenger station;
- arrival and departure through normal passenger rail service;
- one visit lifecycle;
- a small, mod-owned host population;
- one or two deterministic host routines;
- one simple security patrol;
- distance/facing/LOS detection only if each signal is proven;
- a logical clock with few phase transitions;
- a simple recovery/exit flow;
- minimal HUD feedback;
- no custom drones, modern cars, large custom map, custom train routing or global NPC reset.

The goal is to validate the core illusion and night loop before adding spectacle.

## 7. Deferred features

Keep these optional until the core loop has E3 evidence:
- autonomous drones;
- modern security vehicles;
- full-world NPC shutdown;
- fully custom apartment/interior;
- complex acoustic propagation;
- physically accurate light-based detection;
- multi-sector continuous travel;
- custom mission-train creation, arbitrary train stopping or custom rail infrastructure;
- persistent personality simulation for arbitrary ambient NPCs.

**Clarification:** train arrival itself is not deferred. It is a required part of the first visitor journey. What is deferred is custom train control.

## 8. Open decisions

- Which single rail-served sector passes the location acceptance gate?
- Should the first version use only mod-owned hosts?
- What minimum night objective makes the loop meaningful?
- Which persistent data is essential, and what can be reconstructed?
- Is a physical hub necessary, or can a menu/transition deliver the same experience?
- Which features are mandatory for the first public build versus later expansion?
