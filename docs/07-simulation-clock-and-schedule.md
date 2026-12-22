# Simulation Clock & Operating Schedule

**Document type:** Timing and state-transition specification  
**Status:** Proposed model; engine-clock coupling unverified  
**Version:** 0.1  
**Research date:** 2026-12-22

## 1. Purpose

This document resolves the arithmetic of the original 75-minute cycle and separates the park's logical schedule from RDR2's native world clock.

The schedule below is a design model only. It does not claim that RDR2's global clock can be safely paused, accelerated or set by a mod.

## 2. Arithmetic of a 75-minute cycle

Assumption: one complete in-world day (24 game hours) maps to 75 real minutes.

- 24 game hours = 1,440 game minutes.
- 75 real minutes = 4,500 real seconds.
- 1 game hour = 3.125 real minutes.
- 1 game minute = 3.125 real seconds.
- The game-time scale would be 19.2 game minutes per real minute.

If the cycle begins at 06:00:

| Park phase | Game-time interval | Game duration | Real duration at proposed scale |
|---|---|---:|---:|
| Public operation | 06:00–22:00 | 16 h | 50 min |
| Closing window | 22:00–00:00 | 2 h | 6 min 15 s |
| Closed operation | 00:00–06:00 | 6 h | 18 min 45 s |
| **Full cycle** | **06:00–06:00** | **24 h** | **75 min** |

The earlier idea of a 75-minute cycle is mathematically coherent only if these intervals are intended. It must not be mixed with a separate 22:00 warning plus a full 00:00 transition unless the closing window is explicitly treated as its own phase.

## 3. Recommended logical clock

The first architecture should use a WetWorld-owned logical clock as the authoritative source for park phases.

Conceptual fields:
- visit start timestamp / elapsed duration;
- configured cycle duration;
- current logical time-of-day;
- current phase;
- pause reason;
- pending transition;
- schedule version.

RDR2's native clock may be observed or cosmetically synchronized only after compatibility tests. It must not silently become the authoritative source for the simulation schedule.

## 4. Pause and interruption policy

The logical clock needs explicit policy for:
- mission start or active mission;
- cutscene;
- loading screen or map transition;
- player death or respawn;
- pause menu;
- player control disabled;
- capture or visit termination;
- save/load restoration.

Proposed default: pause phase progression during protected states and resume from the same logical elapsed time. The exact protected-state detectors remain unverified. If a reliable detector is unavailable, the system must prefer a manual/deferred transition over forcing the world into an unsafe state.

## 5. Phase model

Proposed phases:
1. PREPARATION — visitor is in the hub and the next visit is initialized.
2. PUBLIC_OPEN — public-facing park experience.
3. CLOSING — warning and staged withdrawal of selected services.
4. CLOSED — stealth and operational layer.
5. RESTORATION — close visit, reconcile owned entities and produce result.
6. SUSPENDED — temporary hold caused by a protected game state or recovery.

A phase transition is a transaction:
- validate the current visit state;
- check transition guards;
- record the pending transition;
- notify dependent systems;
- apply only reversible operations;
- commit the new phase;
- record diagnostics.

If any step fails, the system should remain in or return to a recoverable state. Dependent modules must not each run their own independent midnight timer.

## 6. Clock mapping options

| Option | Description | Advantages | Risks | Current decision |
|---|---|---|---|---|
| A. Native game clock authoritative | Drive all park behavior from RDR2 time | Natural integration with existing world | Unknown control, mission and save interactions | Not selected |
| B. WetWorld logical clock authoritative | Keep schedule independent; optionally display its time | Deterministic and easier to pause/recover | Visual mismatch with sun/world ambience | Preferred for design |
| C. Hybrid synchronized clock | Logical clock authoritative; attempt bounded visual synchronization | Better presentation if reliable | More integration and edge cases | Deferred pending tests |

## 7. Transition choreography

The midnight reveal should not be one destructive global operation. It should be a sequence of small, independently recoverable steps:
1. announce closing;
2. stop or redirect only WetWorld-owned visitor activities;
3. close selected WetWorld-controlled access points;
4. transition owned hosts through their own lifecycle;
5. activate security actors;
6. apply reversible presentation changes;
7. mark the closed phase active.

Every step needs a timeout, retry limit and fallback. If an owned host cannot transition, it may remain in place or be hidden through a later authored solution; it must not justify clearing unrelated NPC tasks.

## 8. Required timing tests (future implementation phase)

No tests are being run in the current documentation-only phase. Later validation must measure:
- logical elapsed time against real elapsed time;
- drift over a full 75-minute cycle;
- behavior when paused for mission/cutscene/loading;
- resume behavior after save/load;
- phase transitions while mounted, indoors and in combat;
- duplicate transition prevention;
- recovery after forced termination.

## 9. Open decisions

- Is the 75-minute real duration still the desired target?
- Does the public day begin at exactly 06:00 logical time?
- Should closing last 6 minutes 15 seconds or be a shorter authored event?
- Should the night objective consume the full 18 minutes 45 seconds?
- Does the player remain in the park across the full cycle, or can a visit end early?
- Should the displayed wristwatch show logical park time or native RDR2 time?

**Current recommendation:** retain the 75-minute model as a provisional schedule, use a WetWorld-owned logical clock as the design authority, and postpone native clock synchronization until it is independently proven safe.
