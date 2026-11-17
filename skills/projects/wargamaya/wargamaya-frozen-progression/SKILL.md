---
name: wargamaya-frozen-progression
description: Apply Wargamaya's frozen-progression rules - inactive single-player businesses visibly operate as a read-only visual simulation while saved progression stays frozen, with no inactive, idle, offline or paused income (PRG-002 to PRG-009, NPC-007, ENV-008). Use when designing, prototyping or reviewing Wargamaya character switching, inactive businesses, visual simulation, services at an inactive business, pause-world or any write for a non-active character. Not for multiplayer closed businesses (wargamaya-multiplayer), wallets (wargamaya-economy) or NPC behaviour (wargamaya-npcs).
---

# Wargamaya frozen progression

Packages the Wargamaya rules for what happens to a signature character and business that are not active in
single-player. The inactive business keeps looking alive, but nothing about it may change: no income, consumption,
salaries, wear, experience or reputation. This skill points to the rules and the recommended read-only design; it
decides nothing. All paths are relative to the `game-wargamaya` repository root, which is the canonical source: if
this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. This skill was last updated on 2026-12-10
   (M0.4R.2): all game work so far is on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not
   authorized. If project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). Each milestone has its own
   prototype limits `PRC-011` (`docs/rules/process.md#prc-011`) to `PRC-018`
   (`docs/rules/process.md#prc-018`). Inactive visual simulation is built in M7 (`docs/planning/roadmap.md#m7`),
   switching with freeze in M9 (`docs/planning/roadmap.md#m9`).
3. Read in order: `AGENTS.md`, `docs/glossary.md` (*active business*, *inactive business*, *frozen progression*,
   *visual simulation*), `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/progression-economy.md`, `docs/rules/npc-employees.md`, `docs/rules/environment.md`,
   `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a Recommendation:
   `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003` (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Switching steps, visible operation, cross-business services, pause, no offline progress | `docs/design/single-player.md` |
| Layers, read-only projection recommendation, acceptance | `docs/architecture/simulation-layers.md` |
| Business operating states table | `docs/design/business-framework.md` |
| Employees at inactive businesses | `docs/design/npc-employees.md` |
| Pause-world details | `docs/design/time-weather.md` |
| Contrast with multiplayer (closed, not operating) | `docs/design/multiplayer.md` |
| Owner presence, suspension, exterior views, environments | `docs/architecture/environments.md` |
| Character selection, menus pausing, leaving with a task | `docs/design/game-flow.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `PRG-002` | `docs/rules/progression-economy.md#prg-002` | only active character and business progress | Confirmed |
| `PRG-003` | `docs/rules/progression-economy.md#prg-003` | save and freeze before switching | Confirmed |
| `PRG-004` | `docs/rules/progression-economy.md#prg-004` | previous character becomes NPC, everything preserved | Confirmed |
| `PRG-005` | `docs/rules/progression-economy.md#prg-005` | visual simulation writes no persistent state | Confirmed |
| `PRG-006` | `docs/rules/progression-economy.md#prg-006` | no passive, idle, offline or inactive income | Confirmed |
| `PRG-007` | `docs/rules/progression-economy.md#prg-007` | services at inactive business change visitor only | Confirmed |
| `PRG-008` | `docs/rules/progression-economy.md#prg-008` | progression portable between modes | Confirmed |
| `PRG-009` | `docs/rules/progression-economy.md#prg-009` | payment at own inactive business not credited | Confirmed |
| `NPC-007` | `docs/rules/npc-employees.md#npc-007` | employee automation never writes inactive state | Confirmed |
| `NPC-006` | `docs/rules/npc-employees.md#npc-006` | seen NPCs match saved configuration | Confirmed |
| `ENV-006` | `docs/rules/environment.md#env-006` | pause-world setting, on by default | Confirmed |
| `ENV-008` | `docs/rules/environment.md#env-008` | pause stops entire local gameplay simulation | Confirmed |
| `CHR-003` | `docs/rules/characters-controls-transport.md#chr-003` | one character; switching keeps world, progression | Confirmed |
| `ARC-003` | `docs/rules/architecture.md#arc-003` | decorative layer never writes layers 1-2 | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | state changes only through validated commands | Confirmed |
| `ECO-005` | `docs/rules/progression-economy.md#eco-005` | no money from switching | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | essential entities exist on every profile | Confirmed |
| `PRG-010` | `docs/rules/progression-economy.md#prg-010` | eligible to progress vs operating now | Confirmed |
| `NPC-010` | `docs/rules/npc-employees.md#npc-010` | operations only while the owner is inside | Confirmed |
| `NPC-011` | `docs/rules/npc-employees.md#npc-011` | suspended outside: nothing advances, no catch-up | Confirmed |
| `NPC-012` | `docs/rules/npc-employees.md#npc-012` | exterior views read-only | Confirmed |
| `CHR-004` | `docs/rules/characters-controls-transport.md#chr-004` | changes only through character selection | Confirmed |
| `ENV-009` | `docs/rules/environment.md#env-009` | menus and selection pause the single-player world | Confirmed |
| `WLD-011` | `docs/rules/world-plots.md#wld-011` | leaving with an unfinished task asks first | Confirmed |

Multiplayer contrast (owned by `wargamaya-multiplayer`): `MPL-013` (`docs/rules/multiplayer.md#mpl-013`) inactive
business closed; `NPC-008` (`docs/rules/npc-employees.md#npc-008`) employee automation disabled; `MPL-014`
(`docs/rules/multiplayer.md#mpl-014`) disconnected player's businesses freeze. Do not apply single-player visual
simulation to multiplayer.

## Statuses to keep straight

- Confirmed since M0.4R: `D-108` (character selection), `D-116` (confirms the menu flow `D-110` and the suspension
  `D-112`), `D-118` (paused menus), `D-122` (leaving with a task).
- Confirmed: `D-034`, `D-046`, `D-047`, `D-048`, `D-053`, `D-085`, `D-088`, `D-033` (scope `D-085`; triggers open)
  (decision log anchors `#d-034`, `#d-046`, `#d-047`, `#d-048`, `#d-053`, `#d-085`, `#d-088`, `#d-033`).
- `SD-05` and `SD-14` (`docs/planning/decision-log.md#sd-05`, `#sd-14`) are supersession records: any older note
  that conflicts with `D-047`, `D-048` or `D-034` is void. Cite the `D-###`, never the `SD-##`, as the requirement.
- The **read-only projection** design in `simulation-layers.md` is a *Recommendation*. It is the documented approach,
  but its status is not Confirmed; name it as a Recommendation when you use it.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-37` | `docs/planning/open-decisions.md#od-37` | where a switched-away character is and does |
| `OD-61` | `docs/planning/open-decisions.md#od-61` | which in-game screens pause; behaviour when off (menus outside gameplay: `D-118`) |
| `OD-76` | `docs/planning/open-decisions.md#od-76` | cancellation compensation, penalties, step-by-step materials |
| `OD-41` | `docs/planning/open-decisions.md#od-41` | opening hours and closed-time activity |
| `OD-28` | `docs/planning/open-decisions.md#od-28` | employees at an active multiplayer business |
| `OD-44` | `docs/planning/open-decisions.md#od-44` | transfers between own characters |
| `OD-46` | `docs/planning/open-decisions.md#od-46` | hiring limits, salary timing, skill growth |

`OD-14` and `OD-45` are resolved (`D-085`, `D-088`); cite the decisions.

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **Two kinds of "not progressing".** An *inactive* business (owner not the active character) is frozen
  (`PRG-002`, `PRG-005`). The *active* business is eligible but is *suspended* whenever its owner is outside its
  activity environment: no income, expenses, stock use, employee experience or wear, and no catch-up on return
  (`PRG-010`, `NPC-010`, `NPC-011`). The core decides it from environment membership, never from what is rendered
  (`ARC-012`).
- **Seen from the street**, staff (and an inactive business's owner) may look busy; those views read a snapshot and
  have no command path (`NPC-012`, `PRG-005`).
- **Changing character** always goes through character selection (`CHR-004`, `CHR-005`, `D-108`); there is no direct
  in-world switch. In single-player the world does not advance while menus or selection are shown (`ENV-009`).
- **Leaving with an unfinished task** asks first; cancelling pays and charges nothing (`WLD-011`, `D-122`).

## Workflow

1. **Classify the task:** design text, switching flow, inactive-business presentation, cross-business service,
   pause behaviour, prototype (only when authorized), or review.
2. **List every persistent value the feature could touch** for each character and business involved: money,
   inventory, salaries, equipment condition, experience, reputation (the glossary's *frozen progression*), plus
   employee records.
3. **Decide who is active** for each write. Writes are allowed only for the active character and business
   (`PRG-002`), and only through validated commands (`ARC-005`).
4. **Inactive presentation:** following the *Recommendation* in `simulation-layers.md`, drive the visible owner
   and employees from a read-only snapshot of saved state so they match the configuration (`NPC-006`) and
   cannot reach the command path (`PRG-005`, `NPC-007`, `ARC-003`). Keep them present on every profile (`GFX-005`).
5. **Visitor services:** run them as ordinary interactions whose commands change only the visitor (`PRG-007`); a
   payment at the player's own inactive business follows `PRG-009`.
6. **Switching (through character selection):** end the task or cancel it with the player's confirmation, save the
   character's location (environment included) and the profile, unload gameplay, show selection, then freeze, convert
   to NPC and activate the chosen character at their saved location (`CHR-004`, `PRG-003`, `PRG-004`); switching
   creates no money (`ECO-005`).
7. **Pause and offline:** paused means the whole local gameplay simulation stops (`ENV-008`); nothing progresses while
   the game is closed (`PRG-006`); menus and character selection pause the single-player world (`ENV-009`). In-game
   screens and off-behaviour wait for `OD-61`.
8. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Pitfalls

- Re-using live employee automation for inactive businesses with "income disabled": it still consumes inventory or
  wears equipment (`NPC-007`).
- Catch-up simulation on load, on switch or on re-entering a business that grants what it "would have" earned
  (`PRG-006`, `NPC-011`).
- Letting the active business keep running while its owner explores the town, or deciding suspension from whether the
  interior happens to be loaded instead of from the owner's membership (`NPC-010`, `ARC-012`).
- Crediting the inactive owner when the active character pays at their own business (`PRG-009`).
- Decorative crowds at an inactive business that touch queues or customers of layer 2 (`ARC-003`).
- Treating the multiplayer *closed* state and single-player *visual simulation* as one mode.

## Review checklist

- [ ] No write path from the inactive business presentation to saved state (`PRG-005`, `NPC-007`, `ARC-003`).
- [ ] No income while inactive, paused or closed; no catch-up on load (`PRG-006`).
- [ ] Switch order: finish or cancel, save, freeze, NPC, activate (`PRG-003`, `PRG-004`, `CHR-003`).
- [ ] Visitor services change only the visitor; own-business payments not credited (`PRG-007`, `PRG-009`).
- [ ] Seen owner and employees match the saved configuration on every profile (`NPC-006`, `GFX-005`).
- [ ] Pause stops all local gameplay simulation (`ENV-008`); open parts cite `OD-61`.
- [ ] Multiplayer uses its own rules (`MPL-013`, `NPC-008`), not visual simulation.
- [ ] No `SD-##` cited as a requirement; the projection is labelled a Recommendation.
- [ ] The active business operates only while its owner is inside; leaving suspends it with no catch-up (`NPC-010`,
  `NPC-011`, `PRG-010`); exterior views are read-only (`NPC-012`).
- [ ] Character changes go through character selection; menus pause the single-player world (`CHR-004`, `ENV-009`).

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in prg-005 prg-006 prg-009 prg-010 npc-007 npc-010 npc-011 npc-012 env-008 env-009 chr-004 d-047 d-048 d-116 od-37 od-61; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -n "SD-[0-9]" <your-file>   # only as history
```

Prototype tests (not production tests) cover suspension, repeated transitions and leaving with a task:
`test_business_suspension` and `test_leave_with_task` in `sandbox/m0.3-prototype/godot/tests/run_core_tests.gd`, and
the scripted run's `suspended_outside`, `resumed_inside` and `leave_with_task` steps.

Planned tests (M1/M7, not yet runnable) in `docs/development/validation.md`: an inactive single-player business's
saved state is byte-identical after a visit (`PRG-005`, acceptance of `docs/planning/roadmap.md#m7`); a session with
paused world and inactive businesses produces zero income (`PRG-006`); decorative simulation has no write path
(`ARC-003`). When you prototype, compare a hash of the saved business document before and after the visit.

## Related skills

- Wargamaya: `wargamaya-economy`, `wargamaya-npcs`, `wargamaya-businesses`, `wargamaya-characters` (switching),
  `wargamaya-multiplayer` (closed businesses), `wargamaya-environment-rules` (pause world), `wargamaya-validation`.
- Reusable: `game-simulation-architecture` (layers, read-only projections), `game-economy-ledger`,
  `game-persistence`, `npc-behaviour`, `godot-typed-gdscript`.
