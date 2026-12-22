# Rail Service & Visitor Arrival Flow

**Document type:** Player journey and transport specification  
**Status:** Proposed baseline; route behavior requires in-game verification  
**Version:** 0.1  
**Research date:** 2026-12-22  
**Scope:** Existing passenger railway in RDR2 Story Mode

## 1. Design requirement

The player must physically arrive at the park by train. The train journey is part of the fiction and the visitor experience, not a decorative cutscene or an optional fast-travel shortcut.

The baseline journey is:

**Hub / origin → existing passenger train → park station → platform exit → welcome route → park entrance.**

The return journey should use the railway when practical. If service is unavailable or the player visit ends in capture, a separately designed recovery path may return the player to the hub. Recovery must not be presented as a normal passenger arrival.

## 2. What the research currently supports

Public guides and community gameplay material identify several stations and passenger routes. An RDR2 interactive map lists eleven train-station markers, but explicitly describes a ticket clerk at stations as the means to ride between stations. The existence of a marker does not prove that passenger trains stop there.

A community train guide distinguishes ordinary passenger stops from freight sidings, abandoned platforms and locations where trains do not normally stop. Gameplay footage also documents a train journey from Riggs Station to Emerald Station. These sources support Emerald as a credible candidate, but they do not establish service reliability across all chapters, game builds or mission states.

Useful references:
- RDR2 Interactive Map — train station markers and ticket-stop description: https://rdr2interactivemap.com/train-station/
- Community guide to train service versus sidings/stops: https://www.reddit.com/r/reddeadmysteries/comments/1qb6ntr/a_comprehensive_guide_to_trains_a_spiderdream/
- Gameplay footage documenting Riggs-to-Emerald travel: https://www.youtube.com/watch?v=o5Ad7FW2nc
- Piggyback guide sample — train and stagecoach transportation overview: https://www.piggyback.com/en/wp-content/uploads/sites/7/2020/04/RDR2_UE_SAMPLEPAGES_181019_CO.pdf

Evidence class: E1 for community guide/gameplay references; no E3 target-build test.

## 3. Station terminology

Use these terms precisely:

- **Station marker:** a location identified as a railway station on a map.
- **Physical platform:** a platform or boarding structure visible in the world.
- **Passenger stop:** a station where ordinary passenger trains are observed to stop in the tested game state.
- **Ticket service:** a station interaction that permits the player to buy a ticket.
- **Freight/siding stop:** rail infrastructure used by freight, industrial or scripted traffic; not assumed to be a passenger stop.
- **WetWorld arrival station:** the station selected and tested as the visitor's park destination.

A station may be visually suitable but fail the passenger-service requirement. A ticket clerk or map marker alone is not enough; the actual train must stop and permit safe player exit.

## 4. Candidate route architecture

### Preferred model: native passenger service

1. Player begins in a hub or at an ordinary origin station.
2. Player boards the existing passenger service using normal game interactions.
3. The game controls train movement and route behavior.
4. WetWorld detects or otherwise coordinates the visit arrival only after a validated arrival condition.
5. The player exits at the tested park station.
6. A welcome prompt or host directs the player along a short pedestrian route.
7. The player enters the park through a defined gate.

WetWorld should not take control of the locomotive, alter its route, force a stop or attach custom passenger logic in the baseline.

### Origin station

The origin does not need to be the same station as the park. It should be a station that is convenient from the hub and supports ordinary passenger service. The exact origin remains open until the hub location and tested route are selected.

### Return

The first choice is normal passenger service from the park station back toward the hub region. If the route is not available at the time the visit ends, WetWorld may use a clearly separated recovery transition. Do not silently teleport the player while presenting it as a train journey.

## 5. Candidate station implications

| Station | Research implication | Current decision |
|---|---|---|
| Emerald Station | A community gameplay recording documents arrival from Riggs; location is near Emerald Ranch and Heartlands | First survey candidate |
| Riggs Station | Documented as a passenger journey origin/destination in community gameplay | Secondary candidate |
| Wallace Station | Listed in passenger-station guides; remote location | Secondary candidate |
| Valentine | Major town station; potential origin/hub connection | Consider as origin, not default park sector |
| Rhodes | Passenger station in the southern rail loop | Alternate origin/candidate |
| Saint Denis | Major urban station and rail node | Potential origin; high complexity as park sector |
| Annesburg | Passenger station in the northeast | Alternate candidate/origin |
| Flatneck, Van Horn, Armadillo, Benedict Point | Map markers exist, but marker alone does not establish ordinary passenger stop behavior | Do not assume service without direct test |

This table is a research prioritization, not a verified timetable or guaranteed route graph.

## 6. Arrival trigger design

The arrival system must avoid relying on a single fragile condition such as player proximity to station coordinates.

Candidate signals to investigate:
- player is inside a train carriage or passenger context;
- train entity is stopped within the station's validated arrival zone;
- player exits the train within the station platform boundary;
- player enters the designated park arrival corridor.

A robust arrival decision should combine at least two independently validated signals. The exact native/API route is not selected in this document.

If the player arrives by a different method, the visit should not automatically be recorded as a normal rail arrival unless the design explicitly allows a non-rail visit.

## 7. Passenger safety and interaction

The arrival flow must not:
- force the player off a moving train;
- teleport the player from an arbitrary track coordinate;
- spawn hosts on the platform or train path;
- block the normal train departure;
- commandeer or delete an ambient passenger train;
- alter the station's normal interactions without a proven need.

The platform is a transit zone, not a host staging area. WetWorld actors should spawn or begin routines outside the platform safety envelope.

## 8. Failure and recovery cases

| Condition | Required behavior |
|---|---|
| No passenger service is available | Do not start the rail visit; explain or defer the visit |
| Train passes without stopping | Do not force exit; record arrival failure |
| Train stops but player cannot exit | Allow normal game control; do not forcibly detach player |
| Player exits outside the park station | Treat as non-arrival or route to a safe manual recovery decision |
| Player leaves station before welcome flow | Keep the visit state recoverable; do not trap the player |
| Mission/cutscene interrupts journey | Suspend arrival logic and reconcile after protected state ends |
| Train departs while player is on platform | Continue on foot; do not attempt to stop or reverse the train |
| Return service unavailable | Use explicit recovery flow, not a fake train animation |
| Script reloads during train journey | Reconcile player/train/station state before starting or closing a visit |

## 9. Required in-game test matrix

For every candidate:
1. Record game build, chapter, save state and installed mods.
2. Test at least two origin stations.
3. Observe whether a normal passenger train stops at the candidate.
4. Confirm player exit is possible through normal controls.
5. Repeat across multiple in-game time windows.
6. Repeat after a mission or wanted-state interruption has ended.
7. Test return travel.
8. Record train direction, consist, platform side, arrival and departure behavior.
9. Record whether the station's ticket service is present and functional.
10. Capture video and coordinates for every pass/fail.

Do not infer a guaranteed timetable from one successful arrival.

## 10. Implementation gate

The rail-arrival feature is ready for implementation specification only after:
- a candidate station has repeated passenger stops in the exact target build;
- player boarding and exit work normally;
- at least one usable origin-to-destination route is confirmed;
- a pedestrian route connects platform to park entrance;
- mission/cutscene interruptions have a safe policy;
- return and no-service recovery are specified;
- no custom train control is required for the baseline.

## 11. Current conclusion

Normal passenger service is the preferred transport mechanism. Emerald Station remains the first survey candidate because a community gameplay recording documents a Riggs-to-Emerald passenger journey. This is useful evidence, not proof of reliable service in every Story Mode state.

**Status:** LIKELY that a native passenger route can support an Emerald arrival; UNKNOWN for reliability in the exact WetWorld target build; BLOCKED for final route selection until E3 field tests are complete.

No train native has been approved for implementation. No custom train, arbitrary stop or forced disembark behavior is part of the baseline.
