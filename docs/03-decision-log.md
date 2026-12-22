# Decision Log

**Document type:** Architecture and design decisions  
**Status:** Active  
**Version:** 0.1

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

## Change policy

A decision should be revised only with:
1. the reason for change;
2. evidence or design issue motivating the change;
3. affected documents and systems;
4. migration or compatibility consequences;
5. updated status and date.