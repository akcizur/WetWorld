# ScriptHookRDR2 & Lenny's Mod Loader — Compatibility Notes

**Document type:** Framework and dependency assessment  
**Status:** Preliminary desk research  
**Version:** 0.1  
**Research date:** 2026-12-22

## 1. Why the distinction matters

WetWorld needs two different capability classes:

- **Runtime behavior:** update logic, inspect game state, coordinate actors and react to player actions.
- **Game content:** provide or replace models, textures, metadata, map data, audio and other supported files.

The reviewed sources describe ScriptHookRDR2 as the native-call interface for custom ASI plugins and Lenny's Mod Loader (LML) as a file/content loading and replacement system. They are complementary, not interchangeable.

## 2. ScriptHookRDR2

The official Script Hook RDR2 page states that it:
- allows RDR2 script native functions to be used in custom ASI plugins;
- does not work in Red Dead Online and closes the game if the player enters multiplayer;
- includes an ASI loader and Native Trainer in its distribution;
- lists release v1.0.1491.17 dated 2023-02-09;
- lists supported patches 1.0.1207.58/1491.17 and above;
- provides a developer SDK download.

Source: https://dev-c.com/rdr2/scripthookrdr2/

### Compatibility interpretation

The phrase “and above” is not a substitute for testing the exact installed executable. It does not prove that every later distribution channel, executable branch, launcher state or community fork is compatible.

Record:
- RDR2.exe file and product version;
- platform/store (Steam, Rockstar Games Launcher or Epic);
- ScriptHook distribution name, version and file hashes;
- SDK/header version;
- ASI loader version;
- operating system and runtime dependencies;
- successful Story Mode startup and clean shutdown.

### ScriptHook V2 caution

A separate Nexus listing titled ScriptHookRDR2 V2 describes a distribution intended for a newer game patch (the page describes build 1491.50 and version 2.0). This is not the same artifact as the official Alexander Blade release. Do not mix headers, binaries, compatibility claims or installation instructions between distributions without confirming provenance and API compatibility.

Reference: https://www.nexusmods.com/reddeadredemption2/mods/1472

## 3. Lenny's Mod Loader

The LML page describes:
- replacement of game files, including streaming assets and data files;
- stream and replace loading workflows;
- install.xml manifests for organizing mod content;
- selected data-file merge support where the game's internal parser accepts additions;
- custom ped and map manifest support;
- YMAP/YTYP support described in release notes as experimental;
- logging controls through lml.ini.

The same page explicitly warns that data-file merging does not work for every file.

Source: https://www.rdr2mods.com/downloads/rdr2/tools/76-lennys-mod-loader-rdr/

### Compatibility interpretation

LML is a candidate for distributing compatible content overrides. It is not evidence that WetWorld can:
- create arbitrary runtime actors;
- implement AI or behavior trees;
- run the simulation clock;
- spawn a fully autonomous drone;
- add a functional new vehicle with complete handling and AI;
- create a custom interior with guaranteed streaming and collision;
- add arbitrary gameplay logic.

Each asset and metadata change needs its own format-specific test and conflict assessment.

## 4. Proposed dependency split

| Concern | Candidate owner | Confidence | Notes |
|---|---|---:|---|
| Simulation state machine | WetWorld ASI runtime | Proposed | SDK/tick model validation required |
| Native calls | ScriptHookRDR2 | E2 | Per-native availability and behavior unverified |
| Runtime actor tracking | WetWorld ASI runtime | Proposed | Must handle invalid handles and streaming |
| New/replacement assets | LML | E2 | File-type and load-order specific |
| Data-file additions | LML, only where parser supports them | E2 | Not universal |
| Custom ped/map metadata | LML plus compatible asset tools | E1/E2 | Manifest does not guarantee runtime behavior |
| Configuration and save data | Undecided | E0 | LML is not established as a save-data API |
| Diagnostics/logging | Runtime plus LML logs | Proposed | Separate logs and version stamps recommended |

## 5. Version and compatibility policy

No version is locked. The compatibility matrix must identify:
1. exact RDR2 build;
2. distribution channel;
3. ScriptHook product and version;
4. SDK/header version;
5. ASI loader;
6. LML version;
7. other mandatory dependencies;
8. known conflicting mods;
9. reproducible smoke-test result.

“Latest” is not a valid compatibility value. Every supported combination must be recorded explicitly.

## 6. Conflict and failure policy

- If ScriptHook is absent or incompatible, runtime features fail closed.
- If LML is absent, runtime-only functionality must not pretend custom content loaded.
- If a content override fails, that asset must not be required for basic recovery.
- If another mod replaces the same game file, document the conflict; do not assume overwrite is safe.
- If a game update changes executable compatibility, mark the configuration unsupported until revalidated.
- Never instruct players to use Story Mode modifications in Red Dead Online.

## 7. Research gaps

- Inspect the SDK package and identify its callback/thread model.
- Confirm that the selected ScriptHook distribution exposes required native wrappers.
- Compare official ScriptHook and V2 at binary/API level before choosing one.
- Verify current LML release artifacts and supported file types.
- Identify tools needed to create, validate and package custom peds/maps.
- Define a reproducible clean-install test matrix.

## 8. Sources

- Official ScriptHookRDR2: https://dev-c.com/rdr2/scripthookrdr2/
- Lenny's Mod Loader RDR: https://www.rdr2mods.com/downloads/rdr2/tools/76-lennys-mod-loader-rdr/
- ScriptHookRDR2 V2 listing: https://www.nexusmods.com/reddeadredemption2/mods/1472
- NativeDB project documentation: https://github.com/Native-Database/NativeDB/blob/main/docs/README.md
