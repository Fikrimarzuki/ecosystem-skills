---
name: wargamaya-transportation
description: Apply Wargamaya's transportation and traffic rules (TRN) - lightweight arcade vehicle handling, persistent vehicle attributes (ownership, fuel, mechanical condition, cleanliness), parking and service queues, left-hand traffic, route-based NPC traffic on road and pedestrian graphs, and decorative traffic kept apart from gameplay traffic. Use when designing, prototyping or reviewing Wargamaya walking, bicycles, motorcycles, cars, vehicle attributes, parking, roads or traffic. Not for business queues (wargamaya-businesses), town layout (wargamaya-world-plots) or vehicle art (wargamaya-art-direction).
---

# Wargamaya transportation

Packages the Wargamaya documents on moving around the town: vehicles, their persistent attributes, parking, queues
and traffic. Vehicle attributes are what make the simulators depend on each other (SPBU, Bengkel, Car Wash). This
skill points to the rules and open questions; it decides nothing. All paths are relative to the `game-wargamaya`
repository root, which is the canonical source: if this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. When this skill was written (2026-11-30) the
   current milestone was M0.2 (`D-092`, `docs/planning/decision-log.md#d-092`) and M0.3 was **not** authorized. If
   project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). M0.2 limits: `PRC-010`
   (`docs/rules/process.md#prc-010`). M0.3 would prototype walking and one motorcycle
   (`docs/planning/roadmap.md#m0-3`); the vehicle and traffic systems are M6 (`docs/planning/roadmap.md#m6`).
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/characters-controls-transport.md`, `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a Recommendation:
   `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003` (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Handling, roll-out by milestone, attributes, queues, traffic | `docs/design/transportation.md` |
| Which simulator services which attribute | `docs/design/simulators/spbu.md`, `bengkel.md`, `car-wash.md` |
| Roads, junctions, river crossings in the town | `docs/design/world.md` |
| Gameplay versus decorative traffic layers | `docs/architecture/simulation-layers.md` |
| Vehicle origin, naming, budgets (guideline/Provisional) | `docs/art/asset-specification.md` |
| Riding clips | `docs/art/animation-library.md` |
| Weather effects on cleanliness and demand | `docs/design/time-weather.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `TRN-001` | `docs/rules/characters-controls-transport.md#trn-001` | arcade handling, not a driving simulation | Confirmed |
| `TRN-002` | `docs/rules/characters-controls-transport.md#trn-002` | persistent attributes, parking, service queues | Confirmed |
| `TRN-003` | `docs/rules/characters-controls-transport.md#trn-003` | left-hand traffic everywhere | Confirmed |
| `TRN-004` | `docs/rules/characters-controls-transport.md#trn-004` | NPC traffic on route graphs | Confirmed |
| `TRN-005` | `docs/rules/characters-controls-transport.md#trn-005` | decorative traffic separate, never blocks | Confirmed |

Neighbouring rules:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `GFX-003` | `docs/rules/graphics-performance.md#gfx-003` | profile never changes essential timing | Confirmed |
| `GFX-004` | `docs/rules/graphics-performance.md#gfx-004` | decorative traffic never interferes | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | service vehicles exist on every profile | Confirmed |
| `ARC-003` | `docs/rules/architecture.md#arc-003` | layer 3 never writes layers 1-2 | Confirmed |
| `ENV-007` | `docs/rules/environment.md#env-007` | weather effects only through essential rules | Confirmed |
| `SAV-007` | `docs/rules/persistence-trust.md#sav-007` | owned vehicles have stable unique IDs | Confirmed |
| `CAM-002` | `docs/rules/characters-controls-transport.md#cam-002` | driving input through the action layer | Confirmed |
| `CAM-003` | `docs/rules/characters-controls-transport.md#cam-003` | landscape-first on mobile | Confirmed |
| `PLT-008` | `docs/rules/world-plots.md#plt-008` | plot construction stays inside buildable volume | Confirmed |
| `NPC-004` | `docs/rules/npc-employees.md#npc-004` | distance levels never change outcomes | Confirmed |
| `AST-012` | `docs/rules/assets.md#ast-012` | fictional vehicle makes and brands | Confirmed |

## Statuses to keep straight

- Confirmed: `D-026` handling and attributes, `D-027` left-hand traffic, `D-028` route-based and decorative traffic
  (`docs/planning/decision-log.md#d-026`, `#d-027`, `#d-028`).
- The roll-out table in `transportation.md` (walking and running M4, bicycles and motorcycles M6, cars later, in
  depth in EX4) follows the roadmap. EX4 is a future phase (`docs/planning/roadmap.md#ex4`): build nothing for cars or
  commercial vehicles before a milestone authorizes it.
- *Recommendation* (decorative vehicles yield and despawn when blocked) is not a decision.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-40` | `docs/planning/open-decisions.md#od-40` | vehicle roster, attributes and value ranges |
| `OD-01` | `docs/planning/open-decisions.md#od-01` | town size and road network |
| `OD-13` | `docs/planning/open-decisions.md#od-13` | camera behaviour and control bindings |
| `OD-16` | `docs/planning/open-decisions.md#od-16` | weather model and gameplay effects |
| `OD-43` | `docs/planning/open-decisions.md#od-43` | price scale for fuel and services |
| `OD-54` | `docs/planning/open-decisions.md#od-54` | motion and camera comfort |

Simulator documents also leave vehicle questions open without an `OD` number: SPBU fuel stock as a hard or soft
constraint, Car Wash being motorcycle-only before cars, Bengkel car repair before EX4. Stop and ask about those too.
Never invent fuel capacity, consumption, wear or dirt rates, speeds, prices or traffic densities.

## Workflow

1. **Classify the task:** movement design, vehicle data, traffic design, prototype (only when authorized), or review.
2. **Handling:** keep it arcade with selected attributes (`TRN-001`); input through actions on keyboard, mouse and
   touch (`CAM-002`).
3. **Vehicle data:** an owned vehicle is a portfolio entity with a stable ID (`SAV-007`) and the persistent attributes
   of `TRN-002`; values come from `OD-40` when decided, never from the agent.
4. **Roads and traffic:** model left-hand traffic in the road graph, junction rules, parking and NPC behaviour
   (`TRN-003`); NPC vehicles and pedestrians follow route graphs without full traffic physics (`TRN-004`).
5. **Separate the two traffic systems:** gameplay traffic (customers, service vehicles) is essential and identical on
   every profile; decorative traffic is device-local and never blocks or affects economics (`TRN-005`, `GFX-004`,
   `GFX-005`).
6. **Service links:** fuel, condition and cleanliness changes happen through the owning simulator's tasks and queues
   (see `wargamaya-businesses`); weather changes attributes or demand only through essential rules (`ENV-007`).
7. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] Arcade handling; no full driving simulation (`TRN-001`).
- [ ] Ownership, fuel, condition and cleanliness persist; vehicles park in defined spaces and join queues (`TRN-002`).
- [ ] Left-hand traffic in graphs, junctions, parking and NPC behaviour, including SPBU entry and exit (`TRN-003`).
- [ ] NPC traffic uses route graphs (`TRN-004`).
- [ ] Decorative traffic cannot block gameplay traffic or change any outcome (`TRN-005`, `GFX-004`, `ARC-003`).
- [ ] Gameplay vehicles exist on every graphics profile with the same timing (`GFX-003`, `GFX-005`).
- [ ] Vehicles have stable IDs (`SAV-007`); brands and makes are fictional (`AST-012`).
- [ ] No invented roster or value ranges; open items cite `OD-40` and the others above.

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in trn-001 trn-002 trn-003 trn-004 trn-005 d-026 d-027 od-40; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -n "SD-[0-9]" <your-file>   # only as history
```

Planned acceptance (M6, not yet runnable): decorative traffic never blocks gameplay traffic
(`docs/planning/roadmap.md#m6`). A useful prototype check: run the same gameplay traffic scenario with decorative
traffic on and off and compare the essential outcome (arrival times, queue order).

## Related skills

- Wargamaya: `wargamaya-businesses` (service queues), `wargamaya-world-plots` (roads, parking on plots),
  `wargamaya-npcs` (pedestrians, drivers), `wargamaya-environment-rules` (weather), `wargamaya-performance`
  (traffic density by profile), `wargamaya-art-direction` (vehicle shapes), `wargamaya-characters` (riding).
- Reusable: `world-streaming`, `game-simulation-architecture`, `npc-behaviour`, `game-performance`,
  `low-poly-3d-art`, `game-cross-platform`.
