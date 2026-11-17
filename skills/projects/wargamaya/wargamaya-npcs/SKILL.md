---
name: wargamaya-npcs
description: Apply Wargamaya's NPC and employee rules (NPC) - six NPC categories and their simulation layers, rule-based schedules, task states and navigation with no runtime generative AI, distance-based simulation levels, single-player hired employees, employees at inactive or multiplayer businesses, and English and Bahasa Indonesia dialogue with string IDs (D-004). Use when designing, prototyping or reviewing Wargamaya NPCs, residents, customers, employees, schedules or dialogue. Not for freeze rules (wargamaya-frozen-progression), traffic (wargamaya-transportation) or rigs (wargamaya-characters).
---

# Wargamaya NPCs and employees

Packages the Wargamaya documents on NPCs and hired employees for agents. Every NPC has one category that decides its
simulation layer and persistence; behaviour is authored and rule-based; dialogue ships in English and Bahasa
Indonesia. This skill points to the rules and open questions; it decides nothing. All paths are relative to the
`game-wargamaya` repository root, which is the canonical source: if this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. This skill was last updated on 2026-12-10
   (M0.4R.2): all game work so far is on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not
   authorized. If project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). Each milestone has its own
   prototype limits `PRC-011` (`docs/rules/process.md#prc-011`) to `PRC-018`
   (`docs/rules/process.md#prc-018`). NPCs arrive in M5 (`docs/planning/roadmap.md#m5`), employees with the
   framework in M7 (`docs/planning/roadmap.md#m7`); the prototype runs Bengkel and Warung customers and employees
   (prototype only).
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/npc-employees.md`, `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a Recommendation:
   `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003` (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Taxonomy, behaviour, simulation levels, employees by situation | `docs/design/npc-employees.md` |
| Which layer owns what | `docs/architecture/simulation-layers.md` |
| Distance bands and simulation levels | `docs/architecture/world-streaming.md` |
| Inactive businesses (visual simulation) | `docs/design/single-player.md` |
| Employees in multiplayer | `docs/design/multiplayer.md`, `docs/design/cooperative-employment.md` |
| Schedules on the world clock; developer-controlled behaviour | `docs/design/time-weather.md` |
| NPC animation clips (`npc`, `social`) | `docs/art/animation-library.md` |
| Owner presence, suspension, exterior views | `docs/architecture/environments.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `NPC-001` | `docs/rules/npc-employees.md#npc-001` | exactly one category decides layer | Confirmed |
| `NPC-002` | `docs/rules/npc-employees.md#npc-002` | rule-based schedules, tasks, navigation, dialogue | Confirmed |
| `NPC-003` | `docs/rules/npc-employees.md#npc-003` | no runtime generative AI; works offline | Confirmed |
| `NPC-004` | `docs/rules/npc-employees.md#npc-004` | distance levels never change outcomes | Confirmed |
| `NPC-005` | `docs/rules/npc-employees.md#npc-005` | single-player hiring with in-game money | Confirmed |
| `NPC-006` | `docs/rules/npc-employees.md#npc-006` | seen NPCs match saved configuration | Confirmed |
| `NPC-007` | `docs/rules/npc-employees.md#npc-007` | no persistent change at inactive business | Confirmed |
| `NPC-008` | `docs/rules/npc-employees.md#npc-008` | employee automation off in multiplayer | Confirmed |
| `NPC-009` | `docs/rules/npc-employees.md#npc-009` | bilingual dialogue keyed by string ID | Confirmed |
| `NPC-010` | `docs/rules/npc-employees.md#npc-010` | operations and automation only while the owner is inside | Confirmed |
| `NPC-011` | `docs/rules/npc-employees.md#npc-011` | suspended outside: no income, stock, experience or wear; no catch-up | Confirmed |
| `NPC-012` | `docs/rules/npc-employees.md#npc-012` | visual activity seen from outside is read-only | Confirmed |

Neighbouring rules:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `ARC-003` | `docs/rules/architecture.md#arc-003` | layer 3 never writes layers 1-2 | Confirmed |
| `GFX-004` | `docs/rules/graphics-performance.md#gfx-004` | decorative NPCs never block gameplay | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | essential NPCs exist on every profile | Confirmed |
| `ENV-001` | `docs/rules/environment.md#env-001` | schedules and employee behaviour developer-controlled | Confirmed |
| `PRG-004` | `docs/rules/progression-economy.md#prg-004` | switched-away character becomes an NPC | Confirmed |
| `PRG-005` | `docs/rules/progression-economy.md#prg-005` | visual simulation writes nothing | Confirmed |
| `COP-001` | `docs/rules/multiplayer.md#cop-001` | players do every multiplayer task | Confirmed |
| `TRN-004` | `docs/rules/characters-controls-transport.md#trn-004` | routes on road and pedestrian graphs | Confirmed |
| `AST-012` | `docs/rules/assets.md#ast-012` | NPCs are fictional people | Confirmed |

## Statuses to keep straight

- Confirmed: `D-004` bilingual text (`docs/planning/decision-log.md#d-004`), `D-042`, `D-050`, `D-051`, `D-052`,
  `D-053`, `D-063` (anchors `#d-042`, `#d-050` to `#d-053`, `#d-063`).
- `SD-07` (`docs/planning/decision-log.md#sd-07`) is a supersession record: any older note conflicting with `D-063`
  is void. Cite `D-063`, never the `SD-##`.
- *Recommendations* in the docs (keep the active business at Full simulation level; separate collision masks so
  decorative agents avoid essential ones) are not decisions.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-46` | `docs/planning/open-decisions.md#od-46` | hiring limits, salary timing, skill growth |
| `OD-28` | `docs/planning/open-decisions.md#od-28` | employees at an active multiplayer business |
| `OD-37` | `docs/planning/open-decisions.md#od-37` | where a switched-away character goes |
| `OD-41` | `docs/planning/open-decisions.md#od-41` | opening hours on the day |
| `OD-15` | `docs/planning/open-decisions.md#od-15` | validate day length against schedules |
| `OD-10` | `docs/planning/open-decisions.md#od-10` | public facilities NPCs visit |
| `OD-53` | `docs/planning/open-decisions.md#od-53` | voice or no voice |
| `OD-62` | `docs/planning/open-decisions.md#od-62` | others working at an absent player's business |

Do not invent NPC names, schedules, populations, wages, hiring caps or dialogue lines presented as final. Placeholder
dialogue must still exist in both languages with a string ID (`NPC-009`).

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **Employee automation follows the owner.** In single-player, employees of the active business work only while its
  owner is inside the activity environment (`NPC-010`). Leaving suspends them: a service in progress is dropped
  unpaid and nothing advances; on return a fresh simulation starts from the saved state (`NPC-011`). Suspend, never
  pause-and-resume a hidden simulation.
- **Seen from the street**, employees (and an inactive business's owner) may be shown at their stations; those views
  come from a saved-state snapshot with no command path (`NPC-012`, `PRG-005`), are single-player only, and appear
  only near the business.
- **Customers** exist only inside the activity environment (`WLD-009`); a customer whose task is cancelled returns to
  the queue, and the queue goes with the suspended simulation (`WLD-011`; open rules in `OD-76`).
- **Multiplayer** is unchanged: no employee automation (`NPC-008`), closed inactive businesses (`MPL-013`).

## Workflow

1. **Classify the task:** NPC design, employee design, dialogue, prototype (only when authorized), or review.
2. **Assign the category first** (`NPC-001`) using the taxonomy table in `npc-employees.md`; the category decides the
   layer, persistence and whether it must exist on every profile (`GFX-005`).
3. **Author behaviour as rules:** schedules from the world clock, task state machines, navigation graphs, contextual
   dialogue (`NPC-002`); no network or model call at runtime (`NPC-003`).
4. **Pick the situation for employees:** active single-player with the owner inside (operating), active with the
   owner outside (suspended), inactive single-player, or multiplayer, and apply the matching rule (`NPC-005`,
   `NPC-010`, `NPC-011`, `NPC-007`, `NPC-008`). Inactive details live in `wargamaya-frozen-progression`.
5. **Simulation levels:** coarser updates at distance are allowed; changed outcomes are not (`NPC-004`).
6. **Dialogue:** every line has a stable string ID and both an English and an Indonesian entry (`NPC-009`, `D-004`).
7. **Decorative NPCs** read state and never block, delay or write anything essential (`ARC-003`, `GFX-004`).
8. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] Every NPC type has exactly one category and the matching layer (`NPC-001`).
- [ ] Behaviour is rule-based and works offline, with no generative AI at runtime (`NPC-002`, `NPC-003`).
- [ ] Distance levels do not change authoritative outcomes (`NPC-004`).
- [ ] Employees hired with in-game money and working only while the active single-player business operates, that is
  while its owner is inside (`NPC-005`, `NPC-010`); suspended outside with no catch-up (`NPC-011`).
- [ ] Exterior views of staff read saved state only (`NPC-012`).
- [ ] Seen employees match saved identities, uniforms, stations and equipment (`NPC-006`).
- [ ] No persistent change at inactive businesses; automation off in multiplayer (`NPC-007`, `NPC-008`).
- [ ] Every dialogue line has a string ID and EN + ID text (`NPC-009`).
- [ ] Essential NPCs on every profile; decorative NPCs never interfere (`GFX-005`, `GFX-004`).
- [ ] Schedules and behaviour are not player or host settings (`ENV-001`).
- [ ] No invented hiring, salary or schedule values; open items cite their `OD`.

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in npc-001 npc-007 npc-008 npc-009 d-004 d-063 od-28 od-46; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -n "SD-[0-9]" <your-file>   # only as history
```

For dialogue data, check that every string ID has both an English and an Indonesian value before calling it done.
Planned tests in `docs/development/validation.md` that involve NPCs: decorative simulation has no write path
(`ARC-003`); Lightweight and High give the same authoritative outcome (`GFX-003`,
`docs/rules/graphics-performance.md#gfx-003`).

## Related skills

- Wargamaya: `wargamaya-frozen-progression`, `wargamaya-businesses`, `wargamaya-characters`,
  `wargamaya-transportation` (pedestrian and road graphs), `wargamaya-environment-rules` (schedules, clock),
  `wargamaya-multiplayer`, `wargamaya-cooperative-employment`, `wargamaya-performance`.
- Reusable: `npc-behaviour`, `game-localization`, `game-simulation-architecture`, `world-streaming`,
  `character-rigs-animation`, `game-performance`.
