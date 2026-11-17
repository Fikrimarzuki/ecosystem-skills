---
name: wargamaya-world-plots
description: Apply Wargamaya's town and plot rules (WLD, PLT) - one organic town, regional streaming, plot classes, exactly four plot slots per simulator type, plot-local property coordinates, placeholder occupants, default starter properties and one business per type. Use when designing, prototyping or reviewing Wargamaya town layout, plot slots, plot classes, property configurations, construction bounds or world streaming. Not for business gameplay (wargamaya-businesses), multiplayer slot allocation (wargamaya-multiplayer) or performance budgets (wargamaya-performance).
---

# Wargamaya world and plots

Packages the canonical Wargamaya documents on the town and its plot slots for agents. The town is one fixed
geography; only plot-slot occupants differ between world saves, and a property must fit every slot of its plot class.
This skill points to the rules and open questions; it decides nothing. All paths are relative to the `game-wargamaya`
repository root, which is the canonical source: if this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. This skill was last updated on 2026-12-10
   (M0.4R.2): all game work so far is on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not
   authorized. If project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). No production town;
   prototype limits `PRC-011` (`docs/rules/process.md#prc-011`) to `PRC-018`
   (`docs/rules/process.md#prc-018`).
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/world-plots.md`, `docs/planning/open-decisions.md`, then the documents below that the task needs.
4. Cite rules by ID and link them; never restate them in your own words: `PRC-005`
   (`docs/rules/process.md#prc-005`). Never promote a Proposal, Provisional target or Recommendation: `PRC-004`
   (`docs/rules/process.md#prc-004`). No commits, pushes or edits to other repositories: `PRC-003`
   (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Town character, regions, public facilities, what may not be guessed | `docs/design/world.md` |
| Four-slot rule, plot classes, occupancy states, reserved space | `docs/design/plots.md` |
| Property configuration shape, placement, validation, class versions | `docs/architecture/property-portability.md` |
| Regions, cells, distance bands, simulation levels | `docs/architecture/world-streaming.md` |
| Plot registry as a module | `docs/architecture/game-core.md` |
| Milestones that build this (block-out, plot system, construction) | `docs/planning/roadmap.md#m0-3`, `#m3`, `#m8` |
| Exterior world and activity environments, entrances and exits | `docs/architecture/environments.md` |
| Building rendering, graduated detail, the disappearing-building root cause | `docs/architecture/world-streaming.md#building-rendering` |

## Rules

Read the rule text before acting. Topic labels below are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `WLD-001` | `docs/rules/world-plots.md#wld-001` | exactly one town design | Confirmed |
| `WLD-002` | `docs/rules/world-plots.md#wld-002` | organic layout, no district grid | Confirmed |
| `WLD-003` | `docs/rules/world-plots.md#wld-003` | same-type slots spread across town | Confirmed |
| `WLD-004` | `docs/rules/world-plots.md#wld-004` | integration never changes geography | Confirmed |
| `WLD-005` | `docs/rules/world-plots.md#wld-005` | load by region and distance | Confirmed |
| `PLT-001` | `docs/rules/world-plots.md#plt-001` | exactly four slots per simulator type | Confirmed |
| `PLT-002` | `docs/rules/world-plots.md#plt-002` | one plot class per type | Confirmed |
| `PLT-003` | `docs/rules/world-plots.md#plt-003` | orientation belongs to the slot | Confirmed |
| `PLT-004` | `docs/rules/world-plots.md#plt-004` | plot-local coordinates only | Confirmed |
| `PLT-005` | `docs/rules/world-plots.md#plt-005` | placeholder occupants, no dependencies | Confirmed |
| `PLT-006` | `docs/rules/world-plots.md#plt-006` | no public facility on a slot | Confirmed |
| `PLT-007` | `docs/rules/world-plots.md#plt-007` | reserve expansion envelope from start | Confirmed |
| `PLT-008` | `docs/rules/world-plots.md#plt-008` | construction stays inside buildable volume | Confirmed |
| `PLT-009` | `docs/rules/world-plots.md#plt-009` | one business per simulator type | Confirmed |
| `PLT-010` | `docs/rules/world-plots.md#plt-010` | unstarted business shows starter property | Confirmed |
| `WLD-006` | `docs/rules/world-plots.md#wld-006` | the exterior world and what it provides | Confirmed |
| `WLD-007` | `docs/rules/world-plots.md#wld-007` | business tasks only inside the activity environment | Confirmed |
| `WLD-008` | `docs/rules/world-plots.md#wld-008` | entering and leaving preserve everything | Confirmed |
| `WLD-009` | `docs/rules/world-plots.md#wld-009` | interiors not loaded in the exterior | Confirmed |
| `WLD-010` | `docs/rules/world-plots.md#wld-010` | outdoor businesses use an activity zone | Confirmed |
| `WLD-011` | `docs/rules/world-plots.md#wld-011` | leaving with an unfinished task asks first | Confirmed |
| `ARC-012` | `docs/rules/architecture.md#arc-012` | environments never change authoritative state | Confirmed |
| `GFX-011` | `docs/rules/graphics-performance.md#gfx-011` | nearby buildings always visible, no holes or toggling | Confirmed |
| `GFX-012` | `docs/rules/graphics-performance.md#gfx-012` | graduated exterior detail; owned properties recognizable | Confirmed |

Neighbouring rules that touch plots:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `MPL-007` | `docs/rules/multiplayer.md#mpl-007` | host allocates slots for every property | Confirmed |
| `AST-009` | `docs/rules/assets.md#ast-009` | modular kits in plot-local coordinates | Confirmed (snapping grid is a Proposal) |
| `ARC-002` | `docs/rules/architecture.md#arc-002` | module split includes plot registry | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | construction through validated commands | Confirmed |
| `TRN-003` | `docs/rules/characters-controls-transport.md#trn-003` | left-hand traffic on road graphs | Confirmed |
| `NPC-004` | `docs/rules/npc-employees.md#npc-004` | distance levels never change outcomes | Confirmed |

## Decision statuses to keep straight

- `D-082` (`docs/planning/decision-log.md#d-082`) one business per type: Confirmed. `D-084`
  (`docs/planning/decision-log.md#d-084`) default starter properties: Confirmed.
- `D-083` (`docs/planning/decision-log.md#d-083`) branches and franchises: **Future**. Build nothing for it.
- `SD-01` (`docs/planning/decision-log.md#sd-01`) variable capacities: **Superseded**. History only, never a
  requirement.
- The engine is **Provisional** (`D-008`, `docs/planning/decision-log.md#d-008`; `ARC-009`
  `docs/rules/architecture.md#arc-009`): name the Babylon.js equivalent or flag the gap when relying on a Godot
  feature.
- `world-streaming.md` labels its structure "Proposed", and its *Recommendation* lines are not decisions.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-01` | `docs/planning/open-decisions.md#od-01` | town dimensions, regions, geography |
| `OD-02` | `docs/planning/open-decisions.md#od-02` | plot-class dimensions per simulator type |
| `OD-03` | `docs/planning/open-decisions.md#od-03` | where each type's four slots sit |
| `OD-04` | `docs/planning/open-decisions.md#od-04` | slot yaw snapping and sloped sites |
| `OD-05` | `docs/planning/open-decisions.md#od-05` | plot-local coordinate convention |
| `OD-08` | `docs/planning/open-decisions.md#od-08` | multiplayer slot allocation |
| `OD-09` | `docs/planning/open-decisions.md#od-09` | single-player slot choice |
| `OD-10` | `docs/planning/open-decisions.md#od-10` | public facility list and interactivity |
| `OD-29` | `docs/planning/open-decisions.md#od-29` | whether guests change host world saves |

`OD-06` and `OD-07` are resolved (`D-084`, `D-082`); cite the decisions, not the old questions. The frame diagram in
`property-portability.md` is the *Recommendation* for `OD-05`, not a convention. Do not invent map sizes, plot
dimensions, height limits, grid steps or slot positions; leave a named placeholder that cites the OD instead.

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **One town, several environments** (`D-107`): the exterior world for exploration, transport and entrances
  (`WLD-006`), and one activity environment per business for its work (`WLD-007`; activity zones for outdoor
  businesses, `WLD-010`). Environments are views of the same state; membership is session state (`ARC-012`). The
  prototype builds each environment in place at its plot, so property data, anchors and routes are reused.
- **Transitions:** explicit entrance and exit at the frontage behind a short fade; on entry the exterior the
  environment does not need is unloaded (`WLD-009`); on exit the exterior around the entrance, including collision
  under the player, is restored before it is revealed (`WLD-008`); leaving with an unfinished task asks first
  (`WLD-011`).
- **Buildings near the player never disappear** (`GFX-011`). Measured root cause (M0.4R, Godot 4.7.2): a visibility
  range
  is measured to the centre of the whole instance's bounding box, and begin and end margins act as hysteresis in
  opposite directions, so a LOD pair on large batches left a band where nothing was drawn. Use per-building bands
  (near, medium, far silhouette) with hysteresis, or levels that share one bounding box and margin (`GFX-012`,
  `D-111`).
- **Property exteriors** come from the configuration at their slot and are never replaced by an impostor
  (`GFX-012`); what the street shows of a business's inside is open beyond staff at work (`OD-73`, `OD-74`).

## Workflow

1. **Classify the task:** documentation or design, disposable technical validation inside the authorized milestone, or
   review. Building the town or plot system belongs to M3 (`docs/planning/roadmap.md#m3`) and needs authorization.
2. **List the rules it touches** from the tables above and read each rule's text and source decision.
3. **Check the open decisions.** If the task needs an `OD` answered (dimensions, placement, frame convention), stop
   and
   ask the owner. Write the question; do not pick an answer, even the Recommendation.
4. **Design or document:** explain and link. A new fact goes to its canonical home (decision log, rules or
   open-decisions), proposed to the owner, never only in a design document.
5. **Prototype (only when authorized):** keep property data free of world coordinates, slot IDs and scene paths;
   do the slot transform in one place (the plot registry); validate construction in plot-local space; load plot
   occupants separately from streamed cells. Label every result a prototype.
6. **Review** with the checklist below and report "built, awaiting review" (`PRC-008`,
   `docs/rules/process.md#prc-008`), with what was and was not run.

## Pitfalls

- Baking a plot occupant into a streaming cell, so a different world save cannot replace it (`WLD-004`).
- Persisting a world position, slot index or node path in a property configuration (`PLT-004`).
- A slot with its own buildable size or access layout, so a property fits one slot and not another (`PLT-002`).
- Scenery that cannot be removed inside an expansion envelope (`PLT-007`).
- A quest, route or schedule that depends on a placeholder occupant (`PLT-005`).
- Designing for two businesses of one type in one portfolio, or for franchises (`PLT-009`, `D-083`).
- Showing an empty lot for an unstarted business instead of its starter property (`PLT-010`).
- Grouping all slots of one type into a single district (`WLD-003`).

## Review checklist

- [ ] Every cited WLD/PLT/D/OD ID exists and is linked to its anchor path; no rule is paraphrased (`PRC-005`).
- [ ] Geography is identical across world saves; only occupants vary (`WLD-004`).
- [ ] Four slots per released type, one plot class each, orientation per slot (`PLT-001`, `PLT-002`, `PLT-003`).
- [ ] Property data is plot-local only (`PLT-004`); construction is bounded and validated (`PLT-008`, `ARC-005`).
- [ ] Envelope reserved; placeholders removable; no public facility on a slot (`PLT-005`, `PLT-006`, `PLT-007`).
- [ ] At most one business per type; unstarted businesses show a starter property (`PLT-009`, `PLT-010`).
- [ ] Streaming by region and distance; level changes do not change outcomes (`WLD-005`, `NPC-004`).
- [ ] Business work only inside its activity environment; transitions restore the exterior before revealing it
  (`WLD-006` to `WLD-009`, `WLD-011`).
- [ ] No nearby building undrawn or toggling; per-building detail bands (`GFX-011`, `GFX-012`); audited with the
  prototype's building-visibility audit when rendering changes.
- [ ] No number, dimension or position that is not in the decision log; open items cite their `OD`.
- [ ] No `SD-##` cited as a requirement; Proposal/Provisional/Future statuses named as such (`PRC-004`).

## Verify

Run from the `game-wargamaya` root.

```sh
# every ID you cite exists (lower-case anchors)
for id in wld-004 plt-009 plt-010 d-082 d-084 od-02; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
# superseded records appear only as history
grep -n "SD-[0-9]" <your-file>
# numbers that need a decision-log source
grep -nE '[0-9]+(\.[0-9]+)? ?(m|metres|km|deg|degrees)\b' <your-file>
```

Planned tests (from M1/M3, not yet runnable): the rule tests mapped to `PLT-002`, `PLT-004` and `PLT-008` in
`docs/development/validation.md`, and the four-slot placement acceptance in `docs/planning/roadmap.md#m3`.

## Related skills

- Wargamaya: `wargamaya-businesses` (construction inside the plot), `wargamaya-multiplayer` (admission and
  allocation),
  `wargamaya-portfolio-sync`, `wargamaya-performance` (streaming budgets), `wargamaya-asset-generation` (building
  kits),
  `wargamaya-transportation` (road graphs), `wargamaya-validation`.
- Reusable: `world-streaming`, `game-simulation-architecture`, `game-persistence`, `procedural-3d-assets`,
  `godot-typed-gdscript`, `game-performance`. Community `godot-nodes-scenes` is optional background reading only
  (reviewed, not approved).
