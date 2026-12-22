# World & Simulation Bible

**Document type:** Game design foundation  
**Status:** Proposed baseline — open for iteration  
**Version:** 0.2

## 1. The world premise

WetWorld presents selected regions of the RDR2 world as sectors of a managed Western simulation park. The public-facing environment is designed to feel like a living frontier settlement. Its inhabitants appear to have jobs, relationships, habits and local knowledge. Beneath that presentation is an operational layer responsible for routines, maintenance, access control and security.

The visitor does not simply appear in the park. The journey begins on a passenger train, continues through an existing station and ends at a park entrance beyond the platform. This railway arrival establishes the park as a destination within the wider RDR2 world.

The intended reveal is not simply “NPCs stop moving at night.” The player should gradually understand that the park is a coordinated system with operating hours, service procedures, restricted areas and consequences for unauthorized presence.

## 2. Two layers of reality

### 2.1 Public layer — the park
The public layer is the experience presented to the visitor:
- Western towns, settlements, wilderness and interiors;
- hosts with recognizable social and occupational roles;
- daily routines and ambient activity;
- visitor-facing access rules and local events;
- environmental storytelling and local knowledge;
- a railway station and arrival route that feel like a natural part of the park.

The layer should use the existing world wherever possible. The design must account for the fact that RDR2 already runs its own population, ambient events, missions, animal behavior, weather, time and streaming systems.

### 2.2 Operational layer — the facility
The operational layer is revealed after closing:
- host shutdown, servicing or relocation;
- maintenance activity;
- security patrols and restricted access;
- inspection of public buildings and service routes;
- surveillance of streets and wilderness;
- a separate hub for visitor administration;
- hidden service access that connects to the visitor sector without requiring global world manipulation.

The operational layer must be designed as an overlay that coexists with the base game, not as an assumption that the entire world can be replaced or globally controlled.

## 3. Player role

The player is a visitor who has access to the park under defined conditions. The player reaches the park by passenger train and enters through a controlled station-to-park route. During public hours, the player is not expected to know the full operational truth. After closing, the player may become a trespasser if they remain in restricted areas.

The player experience should support:
- arrival and departure by train;
- exploration and observation;
- conversations and low-risk interactions;
- discovery of repeated routines;
- deliberate boundary testing;
- stealth and concealment;
- risk assessment and escape;
- review of consequences in the hub.

The design must define which actions are allowed, discouraged, penalized or treated as critical violations.

## 4. Host categories

The initial concept identifies four broad categories. Their final taxonomy and technical handling remain open.

| Category | Narrative purpose | Expected behavior |
|---|---|---|
| Narrative hosts | Recognizable characters and local stories | More authored routines and interactions |
| Background hosts | Populate streets and public spaces | Reusable ambient routines |
| Service hosts | Represent park operations and local services | Work routines, closing and service behavior |
| Animals and mounts | Support the apparent life of the world | Existing game behavior where possible; special handling only when justified |

A host is a narrative/design classification. It must not be confused with a technical guarantee that a given game ped or animal can be identified and controlled safely.

## 5. Simulation day

The initial concept proposes a repeating operating cycle:

| Phase | Intended experience | Major system concerns |
|---|---|---|
| Morning opening | Park becomes active | Spawn/state reconciliation, access, schedule |
| Public operation | Believable Western simulation | Host routines, ambient world, player interaction |
| Closing warning | The park begins to withdraw from public operation | Schedule, announcements, access and NPC transitions |
| Closed operation | Hidden facility activity and stealth | Security, host lifecycle, restricted areas |
| Morning restoration | Park is prepared for the next visitor period | Recovery, persistence, cleanup and state reconciliation |

Exact clock times and real-time duration are defined provisionally in docs/07. Native game-clock coupling remains unverified.

## 6. The closing reveal

The closing reveal is a signature experience and must be treated as a coordinated sequence rather than a collection of unrelated effects.

Its intended components are:
1. a clear visitor-facing warning;
2. reduction or cessation of selected public activities;
3. a controlled change in host behavior;
4. a shift in environmental lighting and sound;
5. activation of operational/security procedures;
6. a clear indication of newly restricted spaces.

The reveal must tolerate interruptions. If the player is in a mission, cutscene, interior, mounted state or other unusual situation, the system must not blindly execute a destructive global transition.

## 7. Night experience

The night phase is a stealth and observation experience. Security should have readable behavior, credible search logic and consistent escalation. Detection must not feel arbitrary.

The player should be able to infer:
- what attracted attention;
- whether a unit has merely noticed something or confirmed the player;
- which areas are being searched;
- what options remain for hiding or escaping;
- what causes capture;
- what consequences follow.

The design must avoid promising perfect stealth simulation if the underlying game cannot provide sufficiently reliable perception, occlusion or navigation.

## 8. Capture and visit outcomes

Capture is intended as a controlled failure state rather than a normal death state. Its exact presentation, relocation, time handling and penalty calculation require a dedicated system specification.

Possible visit outcomes:
- voluntary departure;
- successful completion of the night objective;
- capture;
- critical violation;
- interruption or recovery after a game/system failure.

Each outcome must lead to a defined and recoverable world state. No outcome should leave the player permanently trapped, duplicate penalties or corrupt the visit record.

## 9. The hub

The hub is the contrast to the Western park. It is the visitor's administrative and preparation space.

Potential functions:
- review of visit history;
- account and penalty summary;
- equipment preparation;
- sector selection;
- sleep or time advancement;
- explanation of park rules;
- access to reports and discovered information.

The hub may be represented by an interior, a transition, a menu or a combination. The final choice depends on what can be implemented reliably in RDR2.

## 10. World sectors and rail access

The park sector must be attached to an existing station with passenger service. The station is the arrival node; it is not automatically the park itself. A separate contiguous sector must provide:
- a clear visitor route from platform to entrance;
- a public-facing park area;
- a separate service/operations area;
- hidden night access;
- host routine anchors;
- security patrol routes;
- safe fallback space;
- a return path to the station.

Initial survey candidates:
1. **Emerald Station / Heartlands** — first survey candidate; open rural setting and potential contiguous footprint.
2. **Riggs Station / Big Valley** — secondary candidate; more isolated scenic arrival.
3. **Wallace Station / Big Valley** — secondary candidate; remote setting but potentially constrained terrain.

These are not selected locations. The shortlist is based on desk research only. Passenger service, platform behavior, land footprint, collision, navmesh, scenario anchors, streaming and mission interference must be inspected in the exact target build.

Other ticketed stations may be reconsidered if these candidates fail. Do not treat every map railway marker as a passenger-ticket station. See docs/10 and docs/12.

## 11. Narrative and intellectual-property direction

The project should establish original corporate identity, terminology, characters, dialogue, signage, audio and visual assets. The concept may use broad genre themes such as artificial inhabitants, simulation parks and hidden maintenance infrastructure, but must not depend on copied protected expression from Westworld.

The working corporate name and all lore names remain provisional until a dedicated narrative and legal review.

## 12. Open design questions

- Is the park one continuous playable region or a collection of selected sectors?
- Does the player choose a sector before every visit?
- Can the player travel between sectors during one cycle?
- Is the hub a persistent physical location or a controlled transition?
- Are hosts always visibly artificial at night, or is that reveal selective?
- Which host routines are authored and which are adapted from ambient RDR2 behavior?
- What is the intended objective during the night: survive, investigate, collect evidence, reach a location or complete optional tasks?
- How should the system behave during missions and scripted story content?
- What state persists between visits and between save/load sessions?
- Is the return journey always normal passenger service, or is a separate hub transfer acceptable when rail service is unavailable?

These questions must be resolved before detailed implementation specifications are frozen.