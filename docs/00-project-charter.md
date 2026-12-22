# WetWorld — Project Charter

**Document type:** Project foundation  
**Status:** Proposed baseline  
**Version:** 0.1  
**Scope:** Pre-production and documentation

## 1. Purpose

WetWorld is a single-player modification concept for Red Dead Redemption 2. It reframes selected parts of the existing game world as a managed simulation park. During public operating hours, the world presents itself as a believable Western environment. After closing, the player can discover the operational infrastructure, dormant or serviced hosts, and a modern security organization concealed behind the Western presentation.

The project is not intended to recreate the television series Westworld or use its protected characters, dialogue, music, designs or assets. The initial concept uses Westworld as a genre reference and working inspiration. A distinct identity, lore, terminology and original assets must be established before any public release.

## 2. Product vision

Create the impression that the player is exploring a functioning artificial world rather than a conventional game map with scripted NPCs. The illusion should be convincing during the day; the nighttime transition should reveal a different operational layer without making the underlying RDR2 world unstable.

The central experience is built around:
- observing apparently autonomous inhabitants;
- discovering repeatable behavior and subtle inconsistencies;
- witnessing the transition from public park to closed facility;
- navigating a controlled stealth experience;
- understanding that actions have persistent consequences;
- returning to a separate hub where the park's operation is explained and managed.

## 3. Design pillars

### 3.1 Believable surface
During operating hours, the player should primarily perceive a coherent Western world. Modern systems must not intrude without narrative justification.

### 3.2 Revealed machinery
The closing sequence exposes the artificial and operational nature of the park through coordinated changes in NPC behavior, lighting, sound, access and security.

### 3.3 Stealth and vulnerability
At night, the player is an unauthorized presence inside a controlled environment. Detection should create escalating pressure. The intended default consequence is capture and relocation, not a conventional combat encounter.

### 3.4 Persistent consequences
Trespass, damage, interference and other violations should be reflected in a coherent record of the visit, including penalties and changes to access or reputation where appropriate.

### 3.5 Systemic consistency
All systems must share one coherent understanding of time, location, actor identity, player status and simulation phase. No module may independently invent conflicting world state.

### 3.6 Technical honesty
A design proposal is not evidence of feasibility. Engine behavior, native availability, framework compatibility, performance and save/load behavior must be researched and eventually tested in-game.

## 4. Target platform and boundaries

| Area | Current direction | Status |
|---|---|---|
| Base game | Red Dead Redemption 2, PC | Proposed |
| Game mode | Single-player Story Mode / free roam | Proposed |
| Mod distribution/loading | ScriptHookRDR2 and Lenny's Mod Loader are candidates | Unverified per feature |
| Native plugin | ASI/C++ is a candidate, not a final commitment | Unverified |
| Data-driven content | External configuration and scenario data are desired | Proposed |
| Multiplayer | Out of scope | Proposed |
| Console | Out of scope | Proposed |

Exact supported game builds, framework versions and dependencies must be recorded in the compatibility register after research. No version should be treated as guaranteed merely because it appears in the initial concept.

## 5. Player experience outline

1. The player begins in a separate hub or apartment.
2. The player reviews account status, previous visit results and available equipment.
3. The player enters a selected park sector through a defined transition.
4. The player experiences the public-facing Western simulation.
5. The park begins closing and communicates the approaching restriction.
6. The hidden operational phase begins.
7. The player explores, avoids detection and may trigger security escalation.
8. The visit ends through an intentional return, successful survival, capture or another defined outcome.
9. The hub presents consequences and prepares the next visit.

This is a high-level experience outline, not yet a locked sequence. Exact timings, locations, transitions and failure behavior remain open for design.

## 6. Scope boundaries

### Intended systems
- simulation clock and operating schedule;
- park phases and transition choreography;
- host/NPC roles, routines and lifecycle;
- memory, anomalies and routine deviation;
- security actors, patrols and perception;
- stealth, suspicion, investigation and capture;
- park sectors, access points and transport;
- apartment/hub and terminal interactions;
- penalties, account state and visit history;
- diegetic UI, lighting and audio direction;
- persistence, configuration and diagnostics.

### Explicitly not assumed
- that every RDR2 NPC can be safely controlled;
- that arbitrary NPCs can be distinguished from ambient or mission actors;
- that all doors and interiors are script-accessible;
- that custom drones or modern vehicles can be added without asset and physics work;
- that a reliable global NPC freeze is possible;
- that time can be controlled without affecting missions or other game systems;
- that teleportation, streaming and save/load transitions are inherently safe.

## 7. Definition of pre-production completion

The documentation phase is complete only when:
- the complete player journey and core loop are specified;
- all major systems have defined responsibilities and boundaries;
- cross-system state and event relationships are consistent;
- important technical assumptions have evidence or explicit fallback plans;
- major risks and dependencies are documented;
- test scenarios and measurable acceptance criteria exist;
- an implementation sequence can be derived without inventing core design decisions during coding.

## 8. Working conventions

Every significant statement should be classified as:
- **Verified:** supported by authoritative evidence or reproducible in-game testing.
- **Proposed:** selected as a design direction but not yet proven.
- **Unverified:** requires research or testing.
- **Blocked:** dependent on unresolved information.
- **Rejected:** considered and not selected.

The project must preserve the difference between:
1. conceptual design validation;
2. documentation-based technical analysis;
3. offline or mocked simulation;
4. actual in-game testing.

Only the fourth category proves behavior in RDR2.