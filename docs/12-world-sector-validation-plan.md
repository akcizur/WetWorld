# World Sector Validation Plan — Rail Arrival, Navigation & Streaming

**Document type:** Test and field-survey plan  
**Status:** Planned; no in-game tests performed  
**Version:** 0.1  
**Research date:** 2026-12-22

## 1. Objective

Select one bounded WetWorld sector that supports the complete visitor journey:

**passenger train arrival → station platform → park entrance → public park → night operations → safe return to station.**

The sector must support the first vertical slice without requiring custom rail infrastructure, global NPC control, arbitrary teleportation or large custom map changes.

## 2. Candidate set

Survey in this order:
1. Emerald Station / Heartlands.
2. Riggs Station / Big Valley.
3. Wallace Station / Big Valley.

The order is a research priority, not a final ranking. Valentine, Rhodes, Annesburg and Saint Denis remain comparison sites if all three primary candidates fail.

## 3. Test environment record

Before surveying, record:
- exact RDR2 executable/product version;
- platform/store and Story Mode chapter/progression;
- save slot and relevant unlocks;
- ScriptHook distribution and version;
- SDK/header version;
- LML version;
- other installed mods;
- screen resolution and graphics settings;
- test date and location coordinates;
- whether the test is clean vanilla, framework-only or full mod stack.

Do not combine observations from different game builds without recording the difference.

## 4. Rail arrival test

For each candidate:
1. Start from at least two other ticketed passenger stations.
2. Buy a normal ticket and ride the existing passenger service.
3. Record whether the train stops at the target platform.
4. Record boarding/exiting prompts and player-control transitions.
5. Record whether the train departs normally after the player exits.
6. Repeat in a different Story Mode session/state if possible.
7. Test return travel.
8. Record interruptions caused by missions, wanted state, chapter progression or temporary service unavailability.

**Pass condition:** the player can arrive and exit through normal passenger service without WetWorld controlling the train or teleporting the player.

**Fail condition:** the chosen station cannot be reached reliably through normal service or the exit flow is not recoverable.

## 5. Platform-to-park traversal test

Mark:
- platform safe-exit polygon;
- station boundary;
- candidate entrance;
- visitor route;
- service route;
- night access route;
- emergency fallback route.

Test:
- walk and jog;
- mounted approach only as optional behavior;
- slopes and collision;
- doors, fences and gates;
- water crossings;
- narrow passages;
- NPC crowd interference;
- train/track safety;
- route readability at day and night.

**Pass condition:** a player can traverse the visitor route on foot without forced teleportation, collision traps or dependence on a horse.

## 6. NPC and navmesh survey

At each candidate, identify:
- scenario anchors already used by the game;
- safe idle/staging points;
- short local navmesh destinations;
- patrol loop candidates;
- blocked routes and fallback positions;
- nearby ambient population and mission actors.

Do not infer navmesh support from visual walkability. A route is only validated after an in-game task reaches its destination repeatedly in the target build.

Suggested first survey:
- 2–3 host anchors within a small radius;
- one short host route between anchors;
- one finite security patrol loop;
- one safe return point.

No cross-map autonomous routes are in scope.

## 7. Streaming and actor lifecycle test

For each candidate sector:
- spawn one owned test actor only after the spawn lifecycle is separately validated;
- leave the sector at increasing distances;
- observe whether the actor is retained, culled, deleted or invalidated;
- return to the sector and reconcile the registry;
- repeat with a mission/cutscene boundary;
- repeat after save/load;
- verify no duplicate actors are created;
- verify cleanup only affects the test actor.

Do not test this by spawning a large population. Start with one disposable actor.

## 8. Mission and ambient interference survey

Observe:
- nearby story mission start points and mission routes;
- random encounters;
- law enforcement activity;
- trains and wagons;
- ambient peds/animals;
- camp and settlement routines;
- scripted scenes and cutscenes.

WetWorld must suspend or defer park transitions in protected game states. The first sector should minimize, not attempt to globally suppress, unrelated world activity.

## 9. Sector acceptance scorecard

Score each category from 0 to 5 only after evidence is recorded.

| Category | Weight | Required evidence |
|---|---:|---|
| Passenger rail reliability | 25% | Repeated normal-service arrivals and exits |
| Contiguous usable park footprint | 20% | Measured terrain and boundary |
| Walkable platform-to-entrance route | 15% | Repeatable traversal |
| NPC scenario/navmesh suitability | 15% | Repeated short task completion |
| Streaming and cleanup safety | 10% | Owned actor lifecycle test |
| Mission/ambient interference | 10% | Observed interference inventory |
| Visual/narrative fit | 5% | Day/night survey screenshots |

A candidate cannot pass if passenger rail reliability, pedestrian access or safe recovery fails, regardless of its total score.

## 10. Evidence package

For each test, save:
- screenshots and short video clips;
- station and sector coordinates;
- route waypoints;
- test matrix and outcomes;
- native logs if applicable;
- game/framework version record;
- failure reproduction steps;
- candidate score with rationale.

A desk-research map screenshot is not an E3 result. An isolated successful train arrival is E3 only for that arrival test, not for the entire WetWorld experience.

## 11. Exit criteria for location selection

Choose a location only when:
- one station has repeatable passenger arrivals and exits;
- a contiguous sector exists within practical walking distance;
- the day visitor path is clear and safe;
- at least one host routine and one security patrol route are repeatable;
- sector streaming does not duplicate or orphan owned actors;
- protected game states can suspend the simulation safely;
- a failed arrival or interrupted visit has a non-destructive recovery path.

If no candidate passes, revise the park footprint and station-to-park concept before considering custom train control.

## 12. Rail arrival specification

See [docs/13-rail-service-and-arrival-flow.md](13-rail-service-and-arrival-flow.md) for the passenger-service baseline, station terminology, arrival trigger candidates, return journey and failure recovery requirements.

## 13. Current status

- Desk research shortlist exists.
- Seven normal passenger stations are documented by public game guides.
- NativeDB references indicate candidate train-control interfaces.
- No station has been inspected in the exact target build.
- No train-control native has been tested.
- No navmesh/scenario anchor has been validated.
- No sector has E3/E4 evidence.

**Conclusion:** location selection remains BLOCKED pending an in-game rail and sector survey. Emerald Station is the first survey candidate; Riggs and Wallace remain alternatives.
