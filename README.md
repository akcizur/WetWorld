# WetWorld

**Red Dead Redemption 2 — Westworld-inspired simulation mod**

WetWorld is a pre-production project for a single-player RDR2 modification built around the contrast between an apparently living Western theme park and the hidden operational system behind it.

> **Current project phase: Documentation, research and feasibility analysis only.**
>
> No gameplay code, plugin implementation, scripts, models, textures, audio assets or game-file modifications are being produced in this phase.

## Project principles

1. Design the intended player experience before selecting implementation details.
2. Validate every important design against the actual behavior and limitations of RDR2.
3. Treat technical feasibility as an ongoing activity, not a final review.
4. Prefer robust alternatives over fragile implementations that only work in ideal conditions.
5. Keep modules coherent: time, NPCs, security, world state, transport, apartment, economy, UI and persistence must agree.
6. Mark facts, proposals and unknowns explicitly.
7. Do not silently convert assumptions from the initial concept into technical requirements.

## Documentation map

- [Project charter](docs/00-project-charter.md)
- [World & simulation bible](docs/01-world-and-simulation-bible.md)
- [Feasibility and research register](docs/02-feasibility-and-research-register.md)
- [Decision log](docs/03-decision-log.md)

## Status vocabulary

- **Verified** — supported by reproducible testing or authoritative technical evidence.
- **Proposed** — a design direction that has not yet been validated.
- **Unverified** — an assumption or technical claim requiring research.
- **Blocked** — cannot proceed until a dependency or uncertainty is resolved.
- **Rejected** — investigated and deliberately not selected.

## Working method

Each system is documented through its purpose, player-facing behavior, lifecycle, states, transitions, dependencies, failure cases, technical constraints, research evidence and acceptance criteria.

A design is not considered implementation-ready merely because its intended behavior is described. Its dependencies and feasibility must also be understood.

## Non-goals of the current phase

- Writing C++, Lua, JavaScript or other implementation code.
- Building or compiling an ASI plugin.
- Creating or editing game assets.
- Claiming that a native, framework feature or engine behavior works without evidence.
- Treating a conceptual simulation or paper test as a successful in-game test.

See the documents in `docs/` for the evolving specification.