---
name: wargamaya-businesses
description: Apply Wargamaya's shared business framework (ARC-006) and the plot rules that bound construction - customers, queues, inventory, suppliers, equipment, workstations, employees, ledger, reputation, branding, opening hours, the task model and operating states, plus candidate simulators (Bengkel, Warung, Bakso, Toko, SPBU, Car Wash, Warnet). Use when designing, prototyping or reviewing a Wargamaya business system, simulator, task or construction feature. Not for money rules (wargamaya-economy), inactive freezing (wargamaya-frozen-progression) or co-op work (wargamaya-cooperative-employment).
---

# Wargamaya businesses

Packages the Wargamaya business framework, the simulator candidate documents and the plot rules that bound
construction. Every simulator is a module on one shared framework and adds only occupation-specific gameplay. The
simulator documents are *candidate* designs, not commitments. This skill decides nothing. All paths are relative to
the `game-wargamaya` repository root, which is the canonical source: if this skill and the docs disagree, the docs
win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. This skill was last updated on 2026-12-10
   (M0.4R.2): all game work so far is on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not
   authorized. If project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). Production simulator
   modules are not authorized; prototype limits `PRC-011` (`docs/rules/process.md#prc-011`) to `PRC-018`
   (`docs/rules/process.md#prc-018`). The framework is M7, simulators M10-M15.
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/architecture.md`, `docs/rules/world-plots.md`, `docs/rules/progression-economy.md`,
   `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a candidate,
   Proposal or Recommendation: `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003`
   (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Framework systems, layers, task model, operating states | `docs/design/business-framework.md` |
| Which simulator, milestone, template for a simulator doc | `docs/design/simulators/README.md` |
| One simulator's loop, tasks, plot inputs, open questions | `docs/design/simulators/<name>.md`; map in `references/simulator-map.md` |
| Construction bounds and property data | `docs/design/plots.md`, `docs/architecture/property-portability.md` |
| Commands, modules, state outside scenes | `docs/architecture/game-core.md` |
| Layer 1/2/3 placement of a system | `docs/architecture/simulation-layers.md` |
| Milestones | `docs/planning/roadmap.md#m7`, `#m8`, `#m10` to `#m15` |
| Activity environments, entrances and exits, owner presence | `docs/architecture/environments.md` |
| Leaving a business, navigation | `docs/design/game-flow.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `ARC-006` | `docs/rules/architecture.md#arc-006` | modules build on the shared framework | Confirmed |
| `ARC-002` | `docs/rules/architecture.md#arc-002` | one gameplay module per simulator | Confirmed |
| `ARC-004` | `docs/rules/architecture.md#arc-004` | state outside scene nodes | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | meaningful changes through validated commands | Confirmed |
| `ARC-007` | `docs/rules/architecture.md#arc-007` | balancing values in versioned data files | Proposal (M0.1 guideline) |
| `PLT-002` | `docs/rules/world-plots.md#plt-002` | one plot class per simulator type | Confirmed |
| `PLT-004` | `docs/rules/world-plots.md#plt-004` | property data in plot-local coordinates | Confirmed |
| `PLT-007` | `docs/rules/world-plots.md#plt-007` | expansion envelope reserved from start | Confirmed |
| `PLT-008` | `docs/rules/world-plots.md#plt-008` | construction stays inside buildable volume | Confirmed |
| `PLT-009` | `docs/rules/world-plots.md#plt-009` | one business per simulator type | Confirmed |
| `PLT-010` | `docs/rules/world-plots.md#plt-010` | unstarted business shows starter property | Confirmed |
| `AST-009` | `docs/rules/assets.md#ast-009` | buildings from modular kits | Confirmed (snapping grid is a Proposal) |
| `AST-012` | `docs/rules/assets.md#ast-012` | fictional business names and brands | Confirmed |
| `ECO-002` | `docs/rules/progression-economy.md#eco-002` | every wallet change is a transaction | Confirmed |
| `ECO-003` | `docs/rules/progression-economy.md#eco-003` | a task pays at most once | Confirmed |
| `ECO-007` | `docs/rules/progression-economy.md#eco-007` | prices and demand developer-controlled | Confirmed |
| `ENV-001` | `docs/rules/environment.md#env-001` | developer-controlled world rules | Confirmed |
| `ENV-007` | `docs/rules/environment.md#env-007` | weather affects demand via essential rules | Confirmed |
| `NPC-005` | `docs/rules/npc-employees.md#npc-005` | single-player hiring with in-game money | Confirmed |
| `PRG-005` | `docs/rules/progression-economy.md#prg-005` | inactive visual simulation writes nothing | Confirmed |
| `MPL-013` | `docs/rules/multiplayer.md#mpl-013` | inactive multiplayer business is closed | Confirmed |
| `COP-001` | `docs/rules/multiplayer.md#cop-001` | no employee work in multiplayer | Confirmed |
| `COP-002` | `docs/rules/multiplayer.md#cop-002` | multiplayer income needs completed tasks | Confirmed |
| `MIS-003` | `docs/rules/multiplayer.md#mis-003` | interrupted task keeps its progress | Confirmed |
| `TRN-002` | `docs/rules/characters-controls-transport.md#trn-002` | vehicle attributes, parking, service queues | Confirmed |
| `WLD-006` | `docs/rules/world-plots.md#wld-006` | no business tasks in the exterior world | Confirmed |
| `WLD-007` | `docs/rules/world-plots.md#wld-007` | tasks only inside the activity environment | Confirmed |
| `WLD-008` | `docs/rules/world-plots.md#wld-008` | entering and leaving preserve everything | Confirmed |
| `WLD-010` | `docs/rules/world-plots.md#wld-010` | outdoor businesses use an activity zone | Confirmed |
| `WLD-011` | `docs/rules/world-plots.md#wld-011` | leaving with an unfinished task asks first | Confirmed |
| `PRG-010` | `docs/rules/progression-economy.md#prg-010` | eligible to progress vs operating now | Confirmed |
| `NPC-010` | `docs/rules/npc-employees.md#npc-010` | operations only while the owner is inside | Confirmed |
| `NPC-011` | `docs/rules/npc-employees.md#npc-011` | suspended outside, no catch-up | Confirmed |

## Statuses to keep straight

- Confirmed: `D-041` framework, `D-042` hands-on to management, `D-043` occupation-specific gameplay, `D-044`
  customization inside plot boundaries, `D-082`, `D-084` (decision log anchors `#d-041` to `#d-044`, `#d-082`,
  `#d-084`).
- **Future:** branches and franchises, `D-083` (`docs/planning/decision-log.md#d-083`). Build nothing for them.
- **Candidate:** every simulator document. Task lists, specializations and plot inputs are not commitments.
- The "Active, closed" progression row in `business-framework.md` is marked "candidate" and depends on `OD-41`.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-02` | `docs/planning/open-decisions.md#od-02` | plot-class dimensions per simulator type |
| `OD-41` | `docs/planning/open-decisions.md#od-41` | opening hours and closed-time activity |
| `OD-46` | `docs/planning/open-decisions.md#od-46` | hiring limits, salary timing, skill growth |
| `OD-28` | `docs/planning/open-decisions.md#od-28` | employees at an active multiplayer business |
| `OD-43` | `docs/planning/open-decisions.md#od-43` | price scale and storage format |
| `OD-21` | `docs/planning/open-decisions.md#od-21` | cooperative reward funding (and Toko supply) |
| `OD-59` | `docs/planning/open-decisions.md#od-59` | player-entered names, communication, moderation |
| `OD-13` | `docs/planning/open-decisions.md#od-13` | first-person task interaction and bindings |
| `OD-17` | `docs/planning/open-decisions.md#od-17` | financial recovery model |

Simulator documents also list their own open questions (for example Warnet session payment, a Bakso gerobak off the
plot, SPBU fuel stock). They have no `OD` number yet; treat them the same way: stop and ask. See
`references/simulator-map.md`. Never invent prices, task timings, capacities, plot sizes or reward values
(`ECO-008`, `docs/rules/progression-economy.md#eco-008`).

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **Activity environments.** Business work happens only inside the business's activity environment (an interior, or
  an activity zone for outdoor businesses); the exterior world is for exploration, transport and entrances (`WLD-006`
  to `WLD-010`). The core refuses business commands from outside; employees belong to their business.
- **Operating vs eligible.** In single-player the active character's business operates (customers, tasks, employee
  automation, money, stock, experience, wear) only while its owner is inside; leaving suspends it with its transient
  simulation and a fresh one starts on return, with no catch-up (`PRG-010`, `NPC-010`, `NPC-011`, `D-116`).
- **Leaving with an unfinished task** asks: continue working, or cancel the task and leave. A cancelled task pays and
  charges nothing; materials are taken and payment made only at completion, in one command (`WLD-011`, `ECO-004`,
  `D-122`). Compensation, penalties and step-by-step materials are open (`OD-76`).
- **Entrances and exits** are explicit, behind a short fade; the exterior and its collision are ready before the
  player
  can move again (`WLD-008`).
- **From the street** a business shows its configured exterior and may show staff at work as a read-only projection
  (`NPC-012`, `GFX-012`); queues outside are open (`OD-73`).

## Workflow

1. **Classify the task:** framework design, simulator design (fill the template in `simulators/README.md`),
   prototype (only when authorized), or review.
2. **Framework first.** For each feature ask: is this a framework system (customers, inventory, equipment,
   workstations, employees, transactions, reputation, progression, construction, branding, opening hours)? If yes, it
   belongs in the framework and the module only configures or extends it (`ARC-006`).
3. **Model work as tasks** using the shared task model in `business-framework.md`: one completion produces one
   validated command (`ARC-005`) and pays at most once (`ECO-003`).
4. **Place each piece of state in a layer** (`simulation-layers.md`); state lives outside scene nodes (`ARC-004`).
5. **Respect the plot:** every construction, decoration and equipment placement is plot-local and bounded
   (`PLT-004`, `PLT-008`); the plot-class inputs a simulator needs go to `OD-02` as questions, not dimensions.
6. **Cover every operating state** from `business-framework.md`: active open, active closed, inactive single-player,
   inactive multiplayer, and the active single-player business while its owner is outside (suspended, `PRG-010`).
   Inactive behaviour is owned by `wargamaya-frozen-progression` and `wargamaya-multiplayer`.
7. **Run the exploit checklist** in `docs/design/economy.md` for anything that moves money.
8. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] No framework system reimplemented inside a simulator module (`ARC-006`).
- [ ] Task completion is one validated command and pays once (`ARC-005`, `ECO-002`, `ECO-003`).
- [ ] Prices, demand and rewards are developer-controlled data, with no invented values (`ECO-007`, `ECO-008`).
- [ ] Construction is plot-local, inside the envelope, from modular kits (`PLT-004`, `PLT-008`, `AST-009`).
- [ ] One business per type; unstarted businesses use the starter property (`PLT-009`, `PLT-010`).
- [ ] Employees work only while the active single-player business operates, that is while its owner is inside
  (`NPC-005`, `NPC-010`, `NPC-011`, `COP-001`); exterior views are read-only (`NPC-012`).
- [ ] Business commands only inside the activity environment; leaving with an unfinished task asks first and a
  cancellation pays and charges nothing (`WLD-006`, `WLD-007`, `WLD-011`).
- [ ] Inactive single-player writes nothing; inactive multiplayer is closed (`PRG-005`, `MPL-013`).
- [ ] Multiplayer income only from completed tasks; interruption keeps progress (`COP-002`, `MIS-003`).
- [ ] Names, brands and in-game content are fictional (`AST-012`).
- [ ] Open questions cite their `OD` or the simulator document; none answered by the agent.

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in arc-006 plt-008 plt-009 eco-003 wld-007 wld-011 prg-010 npc-010 d-041 d-083 d-116 d-122 od-41 od-46 od-76; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -nE 'Rp ?[0-9]|[0-9]+ ?(%|m|min|s)\b' <your-file>   # each hit needs a decision-log source
```

Prototype evidence (not production tests): `sandbox/m0.3-prototype/godot/tests/run_core_tests.gd`, the scripted run
(`--autoplay=demo`) and `tools/validate-prototype.sh`, described in `docs/development/validation.md#prototype-check`.

Planned acceptance (not yet runnable): the M7 framework test module and inactive-business check
(`docs/planning/roadmap.md#m7`), and the construction bounds test in `docs/development/validation.md` (`PLT-008`).

## Related skills

- Wargamaya: `wargamaya-world-plots`, `wargamaya-economy`, `wargamaya-frozen-progression`, `wargamaya-npcs`
  (employees), `wargamaya-cooperative-employment`, `wargamaya-transportation` (vehicle service queues),
  `wargamaya-environment-rules` (opening hours, weather demand), `wargamaya-art-direction` (business identity).
- Reusable: `game-simulation-architecture`, `game-economy-ledger`, `npc-behaviour`, `game-persistence`,
  `godot-typed-gdscript`. Community `godot-nodes-scenes` and `godot-signals-groups` are optional background reading
  only (reviewed, not approved).
