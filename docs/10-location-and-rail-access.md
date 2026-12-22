# Location & Rail Access — Sector Selection Dossier

**Document type:** Location research and transport architecture  
**Status:** Preliminary shortlist; no in-game survey or runtime test  
**Version:** 0.2  
**Research date:** 2026-12-22  
**Scope:** RDR2 PC Story Mode, existing rail network preferred

## 1. Executive decision

WetWorld's park must be reachable by passenger train. Rail access is a core world-design requirement, not an optional cinematic feature.

The first location search is therefore constrained to an existing passenger-service station and a contiguous, walkable park sector close enough to make arrival feel intentional. The current desk-research shortlist is:

1. **Emerald Station / Heartlands — primary candidate for survey**
2. **Riggs Station / Big Valley — secondary candidate**
3. **Wallace Station / Big Valley — secondary candidate**

No location is selected yet. None has E3 in-game validation. The shortlist is based on map context and rail-service references, not verified navmesh, collision, station stopping behavior or mission-conflict testing.

## 2. Passenger service versus mapped rail stops

Public guides and community gameplay material identify multiple passenger-service stations, but source lists are not perfectly consistent. An interactive map lists eleven train-station markers and describes ticket purchase at a clerk; this is a map inventory, not proof that all eleven markers receive normal passenger trains. A community train guide distinguishes ordinary passenger stops from freight sidings, abandoned platforms and locations where trains do not normally stop. Gameplay footage documents a passenger journey from Riggs Station to Emerald Station.

The seven stations retained as the initial passenger-service research set are Valentine, Emerald Station, Rhodes, Saint Denis, Annesburg, Riggs Station and Wallace Station. Treat this as a candidate list, not a guaranteed service graph or timetable.

Other map markers include Flatneck, Van Horn, Armadillo and Benedict Point. Their inclusion on a map must not be interpreted as proof of ordinary passenger service.

**Design rule:** the first build must use a station where a normal passenger train is repeatedly observed to stop in the exact target Story Mode build. A station name, ticket clerk, marker or single video is insufficient by itself.

Sources:
- RDR2 Interactive Map train station markers: https://rdr2interactivemap.com/train-station/
- Community guide to train service versus sidings/stops: https://www.reddit.com/r/reddeadmysteries/comments/1qb6ntr/a_comprehensive_guide_to_trains_a_spiderdream/
- Gameplay footage documenting Riggs-to-Emerald travel: https://www.youtube.com/watch?v=o5Ad7FW2nc
- PowerPyx station guide: https://www.powerpyx.com/red-dead-redemption-2-post-office-train-station-locations/
- Community coordinate catalogue (survey aid only): https://github.com/Dimmies/redm-locations/blob/master/locations

## 3. Candidate comparison

| Candidate | Rail access | Potential strengths | Main concerns | Current status |
|---|---|---|---|---|
| Emerald Station | Listed passenger station | Open Heartlands setting; central geography; plausible space for a park beyond the station footprint; strong contrast between pastoral daytime and hidden industrial operations | Nearby Emerald Ranch population and activities; need to inspect land ownership/visual boundary, terrain, roads, mission proximity and actual buildable footprint | **Primary survey candidate** |
| Riggs Station | Listed passenger station | More isolated station; Big Valley landscape; strong scenic arrival and a clear separation from dense town routines | Local terrain and river/bridge geometry may constrain contiguous park space; verify approach path, station platform and slopes | **Secondary** |
| Wallace Station | Listed passenger station | Remote, quiet, mountainous atmosphere; good potential for secluded facility fiction | Mountainous terrain and narrow usable areas may constrain park layout, NPC routes and vehicle/service access | **Secondary** |
| Valentine | Listed passenger station | Clear town-to-park visitor journey; recognizable station and rail service | Dense ambient population, town traffic, mission activity and limited contiguous park footprint | Not preferred for first sector |
| Rhodes | Listed passenger station | Strong regional identity and relatively open surrounding countryside | Town and plantation activity; mission/story interference; need a clean park boundary | Not preferred for first sector |
| Annesburg | Listed passenger station | Existing industrial/mining visual language supports the hidden facility reveal | Dense built environment, steep terrain, industrial ambient activity and mission interference | Narrative alternative, technically higher risk |
| Saint Denis | Listed passenger station | Strongest urban station arrival and passenger infrastructure | High population density, complex city geometry, traffic, mission activity and poor fit for a bounded low-risk first sector | Reject for first vertical slice |

This is a qualitative desk-research matrix. It is not a measured ranking.

## 4. Recommended arrival experience

The preferred player journey is:

1. The player begins the visit at a defined origin/hub.
2. The player boards an existing passenger train using the game's normal interaction where possible.
3. The train travels through the existing rail network.
4. The player arrives at the selected station as a passenger.
5. The player exits onto the existing platform.
6. A short authored welcome sequence directs the player from the platform to the park entrance.
7. The station remains the public arrival/departure boundary for the visit.

This approach preserves the native train, tracks, timetable and station environment as much as possible. It avoids making the first release depend on a custom train route, custom track, arbitrary stopping point or a fully scripted passenger system.

The return journey should use the same station and normal rail service if possible. If a normal return service is unavailable due to story progression or a temporary game state, the visit must have a recoverable fallback rather than strand the player.

## 5. Train-control research boundary

RDR2 NativeDB references include:
- `VEHICLE::_CREATE_MISSION_TRAIN` — documented signature includes a train configuration hash, position, direction and flags; the reference notes that an AI-controlled train can be created with a conductor and speed set.
- `VEHICLE::SET_TRAIN_SPEED`
- `VEHICLE::SET_TRAIN_CRUISE_SPEED`
- `VEHICLE::SET_TRAIN_OFFSET_FROM_STATION`

References:
- https://noloxoyt.github.io/RRDR2/n/vehicle/_CREATE_MISSION_TRAIN.html
- https://noloxoyt.github.io/RRDR2/vehicle.html
- https://www.rdr2mods.com/nativedb/index/_namespace79/set_train_cruise_speed-r6241/

These references establish candidate interfaces only. They do **not** establish:
- that a newly created mission train will follow the intended passenger route;
- that it can safely join the live railway network;
- that it can stop at an arbitrary coordinate or platform;
- that station offsets are stable across stations/builds;
- that existing ambient trains can be commandeered without side effects;
- that passengers can board/exit reliably through a custom scripted flow;
- that the train survives mission, save/load, streaming and cleanup transitions.

**Baseline decision:** do not create or commandeer a train in the first design. Prefer normal passenger service to an existing station. Treat custom train creation/control as a later optional experiment.

## 6. Station and park boundary

The station is the arrival node, not automatically the entire park.

The sector survey must identify:
- platform and safe player exit area;
- a short, readable pedestrian route from station to entrance;
- a park perimeter with natural visual boundaries;
- a visitor-facing public zone;
- a separate service/operations zone;
- a hidden night-access route that does not require arbitrary teleportation;
- at least one staging anchor for hosts;
- at least one patrol loop for security;
- safe fallback space if an NPC task or player transition fails;
- enough separation from unrelated ambient and mission activity.

Do not assume the park can be created by replacing the station or placing large map assets. The first sector should use existing terrain and a modest set of authored changes only after LML map/content capabilities are independently validated.

## 7. Location survey checklist

Each candidate must be inspected in the exact target game build and documented with screenshots, coordinates and repeatable observations.

### Rail and station
- [ ] Passenger service is available in the chosen Story Mode chapter/state.
- [ ] Train actually stops at the platform during normal service.
- [ ] Player can board and exit without custom teleportation.
- [ ] Platform collision, doors and player control are stable.
- [ ] Arrival/departure timing is predictable enough for the experience.
- [ ] Return service is available or a fallback is defined.
- [ ] No required custom train manipulation is hidden in the design.

### Terrain and access
- [ ] Contiguous usable area exists beyond the platform.
- [ ] Walkable routes connect station, entrance and main park spaces.
- [ ] Slopes, cliffs, water, fences and bridges do not break routine paths.
- [ ] Player can reach the park without horse/vehicle dependence.
- [ ] Service access is possible without crossing visitor choreography.

### NPC and simulation
- [ ] Scenario anchors exist or can be authored with validated tasks.
- [ ] Short navmesh routes complete reliably.
- [ ] Host spawn points do not overlap the platform or active train path.
- [ ] Security patrol can remain inside a bounded sector.
- [ ] Ambient population does not overwhelm the intended scene.
- [ ] Mission/cutscene interference is understood and has a suspension policy.

### Streaming and recovery
- [ ] Sector remains loaded during the arrival-to-park walk.
- [ ] Leaving/re-entering the sector does not duplicate owned actors.
- [ ] The player can recover from a failed arrival sequence.
- [ ] No reset operation affects unrelated world entities.

## 8. Required location evidence

For every candidate, record:
- map name and region;
- station name and passenger-service evidence;
- approximate survey boundary;
- screenshot set and exact coordinates;
- terrain/route notes;
- candidate scenario anchors;
- mission and ambient activity observations;
- stream-in/stream-out behavior;
- train arrival/departure observations;
- test build, chapter and mod setup;
- unresolved questions and confidence.

Do not use community coordinates as final spawn coordinates without in-game validation. Coordinate catalogues can be stale, approximate or based on a different runtime/map convention.

## 9. Evidence and status convention

For this and subsequent research dossiers, status and evidence are separate:

- **VERIFIED** — repeatable in-game evidence exists for the exact target build.
- **LIKELY** — credible reference evidence supports the capability, but target-build behavior is not reproduced.
- **UNKNOWN** — insufficient evidence.
- **BLOCKED** — a dependent question prevents a safe decision.

Evidence classes:
- **E0** — official SDK/source or primary project documentation.
- **E1** — community source, repository or reproducible community report.
- **E2** — NativeDB, wrapper or reverse-engineered interface reference.
- **E3** — reproducible in-game test on the exact target build.
- **E4** — tested in an integrated WetWorld prototype.

Older documents contain an earlier numeric confidence convention. Their E labels should not be compared mechanically with this source-class scheme until the documentation is harmonized. No current location or train feature has E3/E4 evidence.

## 10. Current conclusion and next gate

Emerald Station is the first location to survey, not a final selection. Riggs and Wallace remain comparison candidates.

The location decision is blocked until:
1. the exact RDR2 build and Story Mode progression target are recorded;
2. all three candidate stations are inspected in-game;
3. a contiguous park sector is measured beyond the station;
4. normal passenger train arrival and exit are observed;
5. the route from platform to park is shown to be reliable;
6. NPC scenario/navmesh anchors and mission conflicts are surveyed.

**No code, map edits or custom train implementation are authorized by this document.**
