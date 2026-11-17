# Simulator map

Where each candidate simulator is documented, and the questions its document leaves open. Paths are relative to the
`game-wargamaya` root. Everything here is *candidate* status (`docs/design/simulators/README.md`); read the simulator
file itself before designing. This map is a pointer list, not a summary of the design.

| Module | Document | Milestone | Vehicle attribute it services (`TRN-002`) |
| --- | --- | --- | --- |
| Bengkel | `docs/design/simulators/bengkel.md` | `docs/planning/roadmap.md#m10` | mechanical condition |
| Warung | `docs/design/simulators/warung.md` | `docs/planning/roadmap.md#m11` | none |
| Bakso | `docs/design/simulators/bakso.md` | `docs/planning/roadmap.md#m11` | none |
| Toko | `docs/design/simulators/toko.md` | `docs/planning/roadmap.md#m12` | none |
| SPBU | `docs/design/simulators/spbu.md` | `docs/planning/roadmap.md#m13` | fuel |
| Car Wash | `docs/design/simulators/car-wash.md` | `docs/planning/roadmap.md#m14` | cleanliness |
| Warnet | `docs/design/simulators/warnet.md` | `docs/planning/roadmap.md#m15` | none |

Bengkel is the template module for the others (its document says so). Warung and Bakso share food systems built once
in M11. Future candidates (Laundry, Farming, Kos and others) are listed under `D-012`
(`docs/planning/decision-log.md#d-012`) as candidates and belong to EX1 (`docs/planning/roadmap.md#ex1`).

## Open questions inside simulator documents

These have no `OD` number. Each is a question for the owner. Do not answer it in a design or prototype; if work
depends on it, stop and ask, and propose that the owner records it in `docs/planning/open-decisions.md`.

| Module | Question (see the document's "Open questions" section) | Rules it touches |
| --- | --- | --- |
| Bengkel | Car repair before EX4 or not; mini-games or step sequences in first-person | `OD-13` |
| Bakso | A mobile gerobak operating off the plot | `PLT-008` |
| Car Wash | Motorcycle-only before cars arrive | `TRN-002` |
| SPBU | Fuel stock as a hard constraint or a soft cost | `ECO-008` |
| Toko | Scope boundary with Warung small goods; buying from players' Toko | `OD-21` |
| Warnet | Session time on the world clock or its own timer; whether a session pays without a completed task | `COP-002`, `NPC-008`, `ENV-002` |
| Warung | Small groceries and the difference from Toko | none |

## Naming and branding

All business, product and brand names are fictional (`AST-012`, `docs/rules/assets.md#ast-012`). The SPBU and Warnet
documents each carry an explicit originality constraint; read them before naming or dressing those modules.
Player-entered business names need a policy before other players see them (`OD-59`,
`docs/planning/open-decisions.md#od-59`).

## Rule anchors used above

`TRN-002` `docs/rules/characters-controls-transport.md#trn-002`; `PLT-008` `docs/rules/world-plots.md#plt-008`;
`ECO-008` `docs/rules/progression-economy.md#eco-008`; `COP-002` `docs/rules/multiplayer.md#cop-002`;
`NPC-008` `docs/rules/npc-employees.md#npc-008`; `ENV-002` `docs/rules/environment.md#env-002`;
`OD-13` `docs/planning/open-decisions.md#od-13`; `OD-21` `docs/planning/open-decisions.md#od-21`
