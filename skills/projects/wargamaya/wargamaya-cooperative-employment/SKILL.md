---
name: wargamaya-cooperative-employment
description: Apply Wargamaya's cooperative employment rules - players doing every multiplayer task because NPC employees do not work, working at other players' businesses through invitations and permissions, rewards from the worker's own progression paid to the worker's active character, no unrestricted profit sharing, and exploit prevention (COP rules). Use when designing, implementing or reviewing Wargamaya multiplayer jobs, work invitations, task claiming, worker rewards or helper permissions. Not for reward numbers (wargamaya-economy), session flow (wargamaya-multiplayer) or pranks (wargamaya-mischief).
---

# Wargamaya cooperative employment

In Wargamaya multiplayer, businesses run on players: anyone may help at a friend's business, keeps their own identity,
and earns at their own rate. Most of the money questions behind that are still open. This skill maps the work to the
canonical rules and makes the open questions impossible to miss. Read each cited rule before acting; this skill does
not restate them.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. When this skill was written (2026-11-30) the current milestone was M0.2 and
   M0.3 was **not** authorized. The status file wins if newer. Cooperative employment is MP6 work
   (`docs/planning/roadmap.md#mp6`); do not exceed the authorized milestone (`PRC-001`, `docs/rules/process.md#prc-001`;
   `PRC-010`, `docs/rules/process.md#prc-010`).
2. Read `AGENTS.md`, `docs/glossary.md` (cooperative employment, workplace, reward rate, active character),
   `docs/rules/README.md` and the rule rows below.
3. No reward formula, price or split is decided (`ECO-008`). The owner's example in
   `docs/design/cooperative-employment.md#the-owners-example` illustrates `COP-007`; it is not a formula or a price
   table.
4. `COP-006` (owner presence) is a **Proposal** from `D-065`. Design for it, keep it replaceable, never call it
   Confirmed (`PRC-004`, `docs/rules/process.md#prc-004`). `SD-07` to `SD-10` are history only (`PRC-006`).
5. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Overview, example, unresolved list, exploit prevention | `docs/design/cooperative-employment.md` |
| Rule text | `docs/rules/multiplayer.md` (COP section) |
| Ledger and exploit rules | `docs/rules/progression-economy.md` (ECO section) |
| Employees in multiplayer | `docs/rules/npc-employees.md#npc-008` |
| Host validation and trust | `docs/architecture/networking.md#authority`, `#trust-boundaries` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `COP-001` | `docs/rules/multiplayer.md#cop-001` | players do every multiplayer task | Confirmed |
| `COP-002` | `docs/rules/multiplayer.md#cop-002` | income only from completed tasks | Confirmed |
| `COP-003` | `docs/rules/multiplayer.md#cop-003` | working at others' businesses, several together | Confirmed |
| `COP-004` | `docs/rules/multiplayer.md#cop-004` | no wallet or property access without permission | Confirmed |
| `COP-005` | `docs/rules/multiplayer.md#cop-005` | invitations, assignments, owner-granted permissions | Confirmed |
| `COP-006` | `docs/rules/multiplayer.md#cop-006` | owner presence before others operate | Proposal |
| `COP-007` | `docs/rules/multiplayer.md#cop-007` | reward rate from worker's own progression | Confirmed |
| `COP-008` | `docs/rules/multiplayer.md#cop-008` | earnings to worker's active character only | Confirmed |
| `COP-009` | `docs/rules/multiplayer.md#cop-009` | no unrestricted percentage profit sharing | Confirmed |
| `NPC-008` | `docs/rules/npc-employees.md#npc-008` | employee automation off, records frozen | Confirmed |
| `MPL-013` | `docs/rules/multiplayer.md#mpl-013` | inactive multiplayer businesses are closed | Confirmed |
| `MPL-014` | `docs/rules/multiplayer.md#mpl-014` | disconnect freezes the owner's businesses | Confirmed |
| `ECO-002` | `docs/rules/progression-economy.md#eco-002` | every wallet change is a transaction | Confirmed |
| `ECO-003` | `docs/rules/progression-economy.md#eco-003` | a task pays out at most once | Confirmed |
| `ECO-004` | `docs/rules/progression-economy.md#eco-004` | repetition exploits blocked | Confirmed |
| `ECO-005` | `docs/rules/progression-economy.md#eco-005` | money only from defined sources | Confirmed |
| `ECO-008` | `docs/rules/progression-economy.md#eco-008` | no balancing number until owner records it | Confirmed |
| `MIS-004` | `docs/rules/multiplayer.md#mis-004` | mischief causes no economic penalty | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | validated commands | Confirmed |
| `SAV-010` | `docs/rules/persistence-trust.md#sav-010` | no anti-cheat claims for player hosts | Confirmed |

Source decisions: `D-063`, `D-064`, `D-066` (Confirmed; formulas open), `D-067` (Confirmed) and `D-065`
(**Proposal**), in `docs/planning/decision-log.md`.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-18` | `docs/planning/open-decisions.md#od-18` | cross-occupation rewards |
| `OD-19` | `docs/planning/open-decisions.md#od-19` | advanced task eligibility at better workplaces |
| `OD-20` | `docs/planning/open-decisions.md#od-20` | rewards for unstarted occupations |
| `OD-21` | `docs/planning/open-decisions.md#od-21` | who funds the worker's reward |
| `OD-22` | `docs/planning/open-decisions.md#od-22` | owner revenue when assisted |
| `OD-23` | `docs/planning/open-decisions.md#od-23` | owner presence; permission scope and lifetime |
| `OD-42` | `docs/planning/open-decisions.md#od-42` | whose materials a helper consumes |
| `OD-28` | `docs/planning/open-decisions.md#od-28` | employees visible at active businesses |
| `OD-62` | `docs/planning/open-decisions.md#od-62` | working at an absent player's business |

## Workflow

1. **Separate structure from numbers.** Build the confirmed structure (who may work where, whose wallet is credited,
   whose progression sets the rate) and leave every amount, split and funding source as an explicit, unfilled input
   (`ECO-008`, `OD-18` to `OD-22`, `OD-42`).
2. **Permissions.** Every helper action on another player's business must be backed by an owner-granted invitation,
   assignment or permission (`COP-004`, `COP-005`). Scope and lifetime are open (`OD-23`); the presence check
   (`COP-006`) is a Proposal, so isolate it behind one predicate.
3. **Tasks.** Each task has an ID and one claimant; completion is validated by the host and recorded as a
   transaction (`ECO-002`, `ECO-003`, `ECO-004`, `ARC-005`). Cancelled or interrupted tasks are handled per
   `docs/design/cooperative-employment.md#exploit-prevention`.
4. **Rewards.** Rate from the worker's own progression; the workplace decides facilities and tasks (`COP-007`). Credit
   only the worker's active character (`COP-008`). Never implement a percentage split of profits (`COP-009`). Any
   reward needs a defined source account (`ECO-005`; funding open in `OD-21`).
5. **Employees.** No NPC employee performs a multiplayer task (`COP-001`, `NPC-008`). Whether they are shown is open
   (`OD-28`).
6. **Mischief interactions** never cost the worker or owner money (`MIS-004`); see `wargamaya-mischief`.
7. **Report** rules touched and every open decision the work depends on. Unreviewed work is "built, awaiting review"
   (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] No NPC employee works a multiplayer task (`COP-001`, `NPC-008`).
- [ ] Income only on completed, host-validated tasks (`COP-002`, `ARC-005`).
- [ ] Helper keeps own identity and progression (`COP-003`).
- [ ] No access to another wallet or property without granted permission (`COP-004`, `COP-005`).
- [ ] Owner-presence check labelled Proposal and replaceable (`COP-006`, `OD-23`).
- [ ] Rate from worker's progression; only the worker's active wallet credited (`COP-007`, `COP-008`).
- [ ] No percentage profit sharing (`COP-009`); no reward without a defined source (`ECO-005`).
- [ ] One completion, one reward; replay is a no-op (`ECO-003`, `ECO-004`).
- [ ] No invented formula, price or split (`ECO-008`); none of `OD-18` to `OD-23`, `OD-42` answered.

## Verify

- From MP6 the reward paths need replay and cancel tests mapped to `ECO-003` and `ECO-004`
  (`docs/development/validation.md#core-rule-tests` lists the replay test).
- Documentation edits: `node tools/check-docs.mjs` (the documentation check). See `wargamaya-validation`.

## Related skills

- Wargamaya: `wargamaya-multiplayer`, `wargamaya-economy`, `wargamaya-businesses`, `wargamaya-npcs`,
  `wargamaya-mischief`, `wargamaya-portfolio-sync`, `wargamaya-validation`.
- Reusable: `game-economy-ledger` (source accounts, idempotent rewards), `game-multiplayer-networking` (host
  validation), `game-simulation-architecture`, `npc-behaviour`.
