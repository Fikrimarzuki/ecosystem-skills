---
name: wargamaya-environment-rules
description: Apply Wargamaya's developer-controlled world rules - the one shared world clock, day length, Indonesian-inspired tropical weather, host synchronization of clock and weather, and the single-player pause world setting (ENV rules, MPL-016). Use when designing, implementing or reviewing Wargamaya time, day-night, weather, world events, settings menus, host options or pause behaviour. Not for graphics profiles (wargamaya-performance), session admission (wargamaya-multiplayer) or Mischief permissions (wargamaya-mischief).
---

# Wargamaya environment rules

Wargamaya's clock, weather and other world rules are tuned by the developer and are never player or host settings.
This skill points an agent at the canonical rules and open questions for that domain so that a design, implementation
or review never adds a setting, number or behaviour the owner has not decided. It does not restate the rules: read the
cited rule text before acting.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. This skill was last updated on 2026-12-10 (M0.4R.2): all game work so far
   is
   on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not authorized. If the status file says
   something newer, it wins. Never exceed the authorized
   milestone: `PRC-001` (`docs/rules/process.md#prc-001`): one milestone at a time; prototype limits
   `PRC-011` to `PRC-018` (`docs/rules/process.md#prc-018`).
2. Read `AGENTS.md`, `docs/glossary.md`, `docs/rules/README.md` and every rule row listed below. Rule files are the
   canonical text; do not paraphrase them into other documents (`PRC-005`, `docs/rules/process.md#prc-005`).
3. Check each decision's status in `docs/planning/decision-log.md`. Provisional and Proposal items are not Confirmed
   (`PRC-004`, `docs/rules/process.md#prc-004`). `SD-##` records (for example `SD-11`) are history, never requirements
   (`PRC-006`, `docs/rules/process.md#prc-006`).
4. If the task needs an answer listed under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Clock, weather and pause overview | `docs/design/time-weather.md` |
| Rule text | `docs/rules/environment.md` |
| Host options and the Mischief exception | `docs/rules/multiplayer.md#mpl-016`, `docs/design/mischief.md` |
| Pause in single-player, no idle income | `docs/design/single-player.md`, `docs/rules/progression-economy.md#prg-006` |
| Where weather state vs rain effects live | `docs/architecture/simulation-layers.md` |
| Day boundary as admission point | `docs/design/multiplayer.md` |
| Menus, character selection and what pauses | `docs/design/game-flow.md#changing-character` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `ENV-001` | `docs/rules/environment.md#env-001` | developer-controlled items, never player or host settings | Confirmed |
| `ENV-002` | `docs/rules/environment.md#env-002` | one shared world clock | Confirmed |
| `ENV-003` | `docs/rules/environment.md#env-003` | day length target, read from configuration | Provisional |
| `ENV-004` | `docs/rules/environment.md#env-004` | in-game tropical weather, no weather API | Confirmed |
| `ENV-005` | `docs/rules/environment.md#env-005` | host is environment source of truth | Confirmed |
| `ENV-006` | `docs/rules/environment.md#env-006` | single-player pause world setting | Confirmed |
| `ENV-007` | `docs/rules/environment.md#env-007` | weather and time effects on gameplay | Confirmed |
| `ENV-008` | `docs/rules/environment.md#env-008` | pause scope: entire local simulation | Confirmed |
| `MPL-016` | `docs/rules/multiplayer.md#mpl-016` | hosts cannot change developer-controlled rules | Confirmed |
| `MIS-001` | `docs/rules/multiplayer.md#mis-001` | Mischief permissions: the host-configurable exception | Confirmed |
| `PRG-006` | `docs/rules/progression-economy.md#prg-006` | no passive, idle or offline income | Confirmed |
| `GFX-003` | `docs/rules/graphics-performance.md#gfx-003` | graphics profile never changes outcomes | Confirmed |
| `ARC-003` | `docs/rules/architecture.md#arc-003` | three simulation layers kept separate | Confirmed |
| `ARC-007` | `docs/rules/architecture.md#arc-007` | developer rules live in versioned data | Proposal (M0.1 guideline) |
| `ENV-009` | `docs/rules/environment.md#env-009` | menus and character selection pause the single-player world | Confirmed |

Source decisions: `D-029`, `D-030`, `D-032`, `D-033`, `D-085`, `D-071` (Confirmed) and `D-031` (**Provisional**: the
day length is a balancing target, not a verified standard), all in `docs/planning/decision-log.md` (anchors `#d-029`
and so on).

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-15` | `docs/planning/open-decisions.md#od-15` | validating the provisional day length |
| `OD-16` | `docs/planning/open-decisions.md#od-16` | weather model: states, frequencies, seasons, effects |
| `OD-61` | `docs/planning/open-decisions.md#od-61` | which in-game screens pause; behaviour when setting is off (menus outside gameplay are decided: `ENV-009`, `D-118`) |
| `OD-41` | `docs/planning/open-decisions.md#od-41` | opening hours on the day |
| `OD-63` | `docs/planning/open-decisions.md#od-63` | late joiner's wait until the day boundary |

The weather states listed in `docs/design/time-weather.md` are candidates, and the "Recommendation" column in
`docs/planning/open-decisions.md` is not a decision.

## Workflow

1. **Classify the item.** Compare whatever you are adding (a setting, a tunable, a world event, a timer) against the
   list in `ENV-001`. If it is on that list, it must never become a player setting or a host lobby option (`ENV-001`,
   `MPL-016`). The only host-configurable world setting is Mischief (`MIS-001`;
   see `wargamaya-mischief`).
2. **Clock.** Every system reads the single clock (`ENV-002`). Day length comes from developer configuration
   (`ENV-003`); never hard-code the provisional value, and never add speed-up, skip or slow-down paths.
3. **Weather.** Keep the weather *state* in the essential simulation and visual effects (rain particles, puddles) in
   decorative presentation (`ENV-007`, `GFX-003`, `ARC-003`; `docs/design/time-weather.md` explains the split). Do not
   invent weather states, probabilities or demand effects: `OD-16` is open.
4. **Multiplayer.** Guests never generate gameplay-relevant environment state (`ENV-005`). The pause world setting
   does not exist in multiplayer (`docs/design/time-weather.md`).
5. **Pause.** Apply `ENV-006` and `ENV-008` together with `PRG-006`. Which screens trigger it and what happens when it
   is off are open (`OD-61`); build only what is decided, behind a seam that can take the owner's answer. Decided:
   the main menu, profile selection and character selection pause the single-player world, and a multiplayer
   player's own character selection never pauses the shared world (`ENV-009`, `D-118`). The clock never stops for
   a business entrance or exit (`WLD-008`).
6. **Numbers.** No timing, frequency or balancing value may be introduced unless it is in the decision log
   (`ECO-008`, `docs/rules/progression-economy.md#eco-008`). Put developer values in data, not code (`ARC-007` is a
   Proposal: keep it replaceable).
7. **Report.** State which rules the work touches and which open decisions it is waiting on. Unreviewed work is
   "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] No player or host setting reaches an `ENV-001` item (`MPL-016`, `MIS-001` is the only exception).
- [ ] One clock; no per-system timers that drift from it (`ENV-002`).
- [ ] Day length read from configuration, labelled Provisional (`ENV-003`, `D-031`).
- [ ] No real-world weather API, no network weather dependency (`ENV-004`).
- [ ] In multiplayer only the host produces clock and weather (`ENV-005`).
- [ ] Weather affects gameplay only through essential-simulation rules, identical on every profile (`ENV-007`,
      `GFX-003`).
- [ ] Pause stops the entire local simulation and creates no income (`ENV-006`, `ENV-008`, `PRG-006`).
- [ ] Nothing decides `OD-15`, `OD-16`, `OD-41`, `OD-61` or `OD-63`.
- [ ] No `SD-##` record cited as a requirement (`PRC-006`).
- [ ] Menus and character selection pause the single-player world; a multiplayer player's selection does not
  pause the others (`ENV-009`).

## Verify

- Documentation edits: run the documentation check, `node tools/check-docs.mjs`, from the repository root (it checks
  links, anchors, cited IDs and skill references). If it does not exist yet, say so in the report.
- Rule IDs cited in your change exist: `grep -n 'id="env-00' docs/rules/environment.md`.
- Code (only once a milestone authorizes it): the planned core rule test "No player or host setting reaches a
  developer-controlled rule" and the paused-world zero-income test (`docs/development/validation.md#core-rule-tests`).
  Use `wargamaya-validation` for how to run and report checks.

## Related skills

- Wargamaya: `wargamaya-multiplayer` (host sync, day-boundary admission), `wargamaya-mischief` (the host exception),
  `wargamaya-performance` (decorative weather effects per profile), `wargamaya-frozen-progression` and
  `wargamaya-economy` (no idle income), `wargamaya-npcs` and `wargamaya-transportation` (schedules and traffic are
  developer-controlled), `wargamaya-validation`.
- Reusable: `game-simulation-architecture` (clock, layers, fixed-rate simulation), `game-multiplayer-networking`
  (replicating host state), `npc-behaviour`, `godot-typed-gdscript`.
