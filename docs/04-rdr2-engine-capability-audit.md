# RDR2 Engine Capability Audit

**Document type:** Technical capability audit  
**Status:** Preliminary desk research — no in-game verification  
**Version:** 0.1  
**Research date:** 2026-12-22  
**Target:** RDR2 PC Story Mode; exact installed build not yet recorded

## 1. Evidence policy

- **E0 — Concept:** design proposal only.
- **E1 — Reference:** credible documentation or community evidence exists.
- **E2 — Interface documented:** relevant native, file or framework capability is documented; safe behavior in the target build is not proven.
- **E3 — Reproduced:** isolated repeatable test in the exact target build.
- **E4 — Integrated:** tested with dependent systems and normal gameplay.

No feature in this audit is E3 or E4. No in-game test is claimed.

## 2. Runtime boundary

RDR2 already owns world time, population, AI, navigation, streaming, weather, missions, physics, audio and save behavior. WetWorld must be a cooperative overlay, not a replacement simulation that assumes ownership of the whole world.

Proposed ownership rules:
1. WetWorld owns its visit/session state.
2. WetWorld owns only entities it creates or can positively identify as its own.
3. Ambient and mission entities remain owned by the base game unless a narrowly scoped interaction is proven safe.
4. Any operation that cannot be reversed or reconciled is high risk.
5. Mission, cutscene, loading and player-death flows take precedence over park choreography.

These are design rules, not confirmed engine guarantees.

## 3. Capability findings

| Capability | Desk-research finding | Evidence | Design consequence |
|---|---|---:|---|
| Native calls from ASI | ScriptHookRDR2 describes access to RDR2 script native functions from custom ASI plugins | E2 | Candidate runtime interface; validate every native and context |
| Runtime tick/thread model | ASI loading is documented; safe callback/thread details are not established by the public landing page | E1 | Do not assume arbitrary threads or asynchronous native calls are safe |
| Asset replacement | LML documents replacement of streaming assets and data files | E2 | Use LML for content overrides, not simulation logic |
| Data-file merge | LML supports selected parser-compatible additions and explicitly says this does not work for every file | E2 | Validate each target file separately |
| Custom ped/map manifests | LML documents custom ped and map manifest support; map support is qualified in its release notes | E1/E2 | Treat custom populations/maps as a separate asset pipeline |
| YMAP/YTYP | LML release notes describe experimental support and simple examples | E1 | Do not make core gameplay depend on large map edits |
| Native database | Community NativeDB catalogs RDR2 native names and namespaces | E1 | Discovery aid only; not proof of runtime availability or safe use |
| Global NPC control | No reviewed source establishes safe global control of ambient and mission actors | E0 | Reject blanket freeze/task-clear/teleport as baseline |
| Reliable actor ownership | Not established by reviewed sources | E0 | Require explicit ownership for created actors; conservative filtering otherwise |
| Mission/cutscene safety | Not established by reviewed sources | E0 | Defer risky operations until protected-state detection is proven |
| Custom drones/vehicles | Asset replacement does not prove movement, physics, camera, collision or AI | E0 | Optional late-stage feature, not a core dependency |
| Custom interiors | File replacement does not prove runtime interior creation, streaming or safe teleportation | E0 | Prefer existing spaces and controlled transitions |
| Persistent mod state | No reviewed source proves a persistence contract for this project | E0 | Specify persistence and crash/load recovery separately |

## 4. Implications for core systems

### 4.1 Time and phase management

Do not make the park schedule depend on blindly forcing the game's global clock. A separate logical simulation clock is the safer candidate.

It should:
- track visit elapsed time;
- derive phase from one authoritative schedule;
- publish phase changes;
- defer transitions during protected game states;
- reconcile after load, interruption or capture.

Mapping logical time onto the RDR2 world clock remains unverified. If reliable global clock control cannot be demonstrated, retain an independent schedule and use presentation cues that do not require global clock ownership.

### 4.2 NPC/host lifecycle

Host is a narrative identity, not a guarantee that a game ped can be controlled. Classify actors as:
- **Owned host:** spawned and tracked by WetWorld.
- **Adopted host:** existing ped selected through strict filters; reversible operations only.
- **Ambient actor:** never assumed controllable.
- **Mission/script actor:** excluded by default.
- **Unknown actor:** excluded by default.

Only owned hosts should be candidates for destructive operations such as despawn or relocation. Adopted hosts need a tested restoration path.

### 4.3 Security perception

Use layered approximation, not claims of human-like perception:
- distance and facing as inexpensive candidate filters;
- line-of-sight query only if proven reliable;
- suspicion accumulation over time;
- explicit decay and loss-of-contact rules;
- alert propagation only among WetWorld security actors.

Lighting, sound and occlusion measurement remain open questions. If reliable physical inputs are unavailable, represent them as authored gameplay rules rather than falsely precise simulation.

### 4.4 Capture and recovery

Capture is a visit-state transition, not an assumption that any animation or teleport can safely be forced at any moment.

Required safeguards:
- never run during mission/cutscene/loading transitions;
- abort if player state cannot safely change;
- provide timeout and fallback outcome;
- make penalties idempotent;
- preserve a recoverable checkpoint before relocation;
- do not repeatedly retry a failed teleport or task.

### 4.5 World reset

Reset only WetWorld-owned state. Never clear all tasks, delete all peds, reset unrelated vehicles or reposition arbitrary entities. Reset must be idempotent: running it twice must not duplicate entities, fines, inventory changes or visit records.

## 5. High-risk assumptions rejected as baseline

Until reproduced, do not require:
- freezing every NPC in a radius;
- clearing tasks on all nearby peds;
- globally pausing or setting the game clock at exact moments;
- arbitrary NPC navigation along custom routes;
- autonomous custom drones;
- teleportation between arbitrary interiors without streaming checks;
- treating an LML asset override as new runtime behavior;
- assuming a native listed in a database is safe or available in every context.

These concepts may be revisited through isolated evidence and scoped alternatives.

## 6. Future proof-of-concept sequence

No proof of concept is authorized in the current documentation-only phase. If implementation is later approved, test the smallest dependencies in this order:

1. Plugin load and clean shutdown on the exact game build.
2. One harmless native call from a supported runtime context.
3. Create, track and remove one mod-owned ped without affecting ambient actors.
4. Assign and safely interrupt one task.
5. Bounded LOS query in clear, obstructed and streamed-world conditions.
6. Defer and resume one phase event.
7. Controlled player recovery in free roam, then mission/cutscene exclusion.
8. Persistence and idempotent cleanup across save/load and forced interruption.

Record game build, framework versions, setup, expected/observed result, logs and reproduction steps.

## 7. Sources

1. Alexander Blade, Script Hook RDR2: https://dev-c.com/rdr2/scripthookrdr2/
2. Lenny's Mod Loader RDR: https://www.rdr2mods.com/downloads/rdr2/tools/76-lennys-mod-loader-rdr/
3. NativeDB API documentation: https://github.com/Native-Database/NativeDB/blob/main/docs/README.md
4. ScriptHookRDR2 V2 separate listing: https://www.nexusmods.com/reddeadredemption2/mods/1472

## 8. Open questions

- What exact RDR2 executable build is the target?
- Which ScriptHook distribution and SDK are the baseline?
- Is a stable per-frame/tick callback documented in that SDK?
- Which native groups are callable in the target build?
- How can mission, cutscene, loading and player-control states be detected safely?
- Which entity identifiers remain valid through streaming/deletion?
- What persistence mechanism is safe and versionable?
- Which candidate sectors have stable navigation, interiors and low mission interference?

**Conclusion:** a plausible modding route exists, but public evidence is insufficient to freeze runtime architecture. Establish the exact build and SDK before approving native-level design.
