---
name: wargamaya-economy
description: Apply Wargamaya's economy and progression rules (ECO, PRG) - Rupiah as the only currency, independent wallets per signature character, ledger transactions with idempotent IDs, pay-once tasks, no money creation, no passive or inactive income, portable progression, and ECO-008 (no invented prices or balancing). Use when designing, prototyping or reviewing Wargamaya wallets, transactions, prices, rewards, sinks, progression or exploit checks. Not for freeze mechanics (wargamaya-frozen-progression), co-op reward rules (wargamaya-cooperative-employment) or save sync (wargamaya-portfolio-sync).
---

# Wargamaya economy

Packages the Wargamaya economy and progression rules for agents. The structure is Confirmed: one currency, one wallet
per signature character, every change a recorded transaction, money only from play. The numbers are not: no price,
reward, rate or formula is decided, and an agent must never supply one. All paths are relative to the
`game-wargamaya` repository root, which is the canonical source: if this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. When this skill was written (2026-11-30) the
   current milestone was M0.2 (`D-092`, `docs/planning/decision-log.md#d-092`) and M0.3 was **not** authorized. If
   project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). M0.2 limits: `PRC-010`
   (`docs/rules/process.md#prc-010`). The economy is built in M9 (`docs/planning/roadmap.md#m9`); M0.3 excludes it.
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/progression-economy.md`, `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a Proposal or
   Recommendation: `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003`
   (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Currency, principles, sources and sinks, exploit checklist | `docs/design/economy.md` |
| What progresses, portability, data partitions, mode differences | `docs/design/progression.md` |
| Income in single-player, cross-business payments | `docs/design/single-player.md` |
| Worker rewards in multiplayer | `docs/design/cooperative-employment.md` |
| Transactions, revisions, recovery | `docs/architecture/persistence.md`, `docs/architecture/portfolio-sync.md` |
| Validated commands, economy module | `docs/architecture/game-core.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `PRG-001` | `docs/rules/progression-economy.md#prg-001` | independent wallet per signature character | Confirmed |
| `PRG-002` | `docs/rules/progression-economy.md#prg-002` | only the active character progresses | Confirmed |
| `PRG-003` | `docs/rules/progression-economy.md#prg-003` | save and freeze on switch | Confirmed |
| `PRG-004` | `docs/rules/progression-economy.md#prg-004` | previous character becomes NPC, property kept | Confirmed |
| `PRG-005` | `docs/rules/progression-economy.md#prg-005` | inactive visual simulation writes nothing | Confirmed |
| `PRG-006` | `docs/rules/progression-economy.md#prg-006` | no passive, idle, offline or inactive income | Confirmed |
| `PRG-007` | `docs/rules/progression-economy.md#prg-007` | services at inactive business change visitor only | Confirmed |
| `PRG-008` | `docs/rules/progression-economy.md#prg-008` | progression portable between modes | Confirmed |
| `PRG-009` | `docs/rules/progression-economy.md#prg-009` | payment at own inactive business not credited | Confirmed |
| `ECO-001` | `docs/rules/progression-economy.md#eco-001` | Rupiah is the only currency | Confirmed |
| `ECO-002` | `docs/rules/progression-economy.md#eco-002` | every wallet change is a recorded transaction | Confirmed |
| `ECO-003` | `docs/rules/progression-economy.md#eco-003` | a task pays at most once | Confirmed |
| `ECO-004` | `docs/rules/progression-economy.md#eco-004` | block repetition exploits | Confirmed |
| `ECO-005` | `docs/rules/progression-economy.md#eco-005` | money only from defined sources | Confirmed |
| `ECO-006` | `docs/rules/progression-economy.md#eco-006` | no permanent bankruptcy by default | Proposal |
| `ECO-007` | `docs/rules/progression-economy.md#eco-007` | prices and rewards developer-controlled | Confirmed |
| `ECO-008` | `docs/rules/progression-economy.md#eco-008` | no balancing number until owner decides | Confirmed |

Neighbouring rules:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `COP-007` | `docs/rules/multiplayer.md#cop-007` | reward rate from worker's own progression | Confirmed |
| `COP-008` | `docs/rules/multiplayer.md#cop-008` | earnings to worker's active character only | Confirmed |
| `COP-009` | `docs/rules/multiplayer.md#cop-009` | no unrestricted percentage profit sharing | Confirmed |
| `SAV-004` | `docs/rules/persistence-trust.md#sav-004` | idempotent progression transactions | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | money changes through validated commands | Confirmed |
| `ARC-007` | `docs/rules/architecture.md#arc-007` | balancing values in versioned data | Proposal (M0.1 guideline) |
| `GFX-003` | `docs/rules/graphics-performance.md#gfx-003` | graphics never change economic outcomes | Confirmed |
| `ENV-001` | `docs/rules/environment.md#env-001` | economy balancing never a setting | Confirmed |

## Statuses to keep straight

- Confirmed: `D-011`, `D-034`, `D-045`, `D-046`, `D-066` (formulas open), `D-067`, `D-068`, `D-088` (decision log
  anchors `#d-011`, `#d-034`, `#d-045`, `#d-046`, `#d-066`, `#d-067`, `#d-068`, `#d-088`).
- **Proposal:** forgiving financial recovery, `D-049` (`docs/planning/decision-log.md#d-049`) and `ECO-006`.
- Amounts in the docs (`Rp 5.000.000`, `Rp 50.000`, `Rp 25.000`) are the owner's **examples**, not prices or
  rewards. Use them only as the examples they are, for instance the portability round trip in `progression.md`.
- *Recommendations* (the ledger-of-accounts model, 64-bit whole-rupiah storage under `OD-43`) are not decisions.
- Superseded `SD-03`, `SD-10` and `SD-14` (`docs/planning/decision-log.md#sd-03`, `#sd-10`, `#sd-14`) are history;
  cite the decisions that replaced them.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-43` | `docs/planning/open-decisions.md#od-43` | price scale and storage format |
| `OD-44` | `docs/planning/open-decisions.md#od-44` | transfers between own characters |
| `OD-17` | `docs/planning/open-decisions.md#od-17` | financial recovery model |
| `OD-46` | `docs/planning/open-decisions.md#od-46` | hiring limits, salary timing, skill growth |
| `OD-18` | `docs/planning/open-decisions.md#od-18` | cross-occupation rewards |
| `OD-19` | `docs/planning/open-decisions.md#od-19` | advanced task eligibility |
| `OD-20` | `docs/planning/open-decisions.md#od-20` | rewards for unstarted occupations |
| `OD-21` | `docs/planning/open-decisions.md#od-21` | funding of cooperative rewards |
| `OD-22` | `docs/planning/open-decisions.md#od-22` | owner revenue when others help |
| `OD-42` | `docs/planning/open-decisions.md#od-42` | material costs during cooperative work |
| `OD-41` | `docs/planning/open-decisions.md#od-41` | opening hours and closed-time actions |
| `OD-56` | `docs/planning/open-decisions.md#od-56` | monetization and distribution model |

`OD-45` is resolved by `D-088`; cite `PRG-009`. Until `OD-44` is decided no money path between a player's own
characters may exist (`PRG-001`). Never fill a price table, reward formula, salary, rate, multiplier or level curve:
write a named placeholder that cites `ECO-008` and the relevant `OD`.

## Workflow

1. **Classify the task:** economy design, data schema, prototype (only when authorized), or review.
2. **Name the flow:** for each money movement, write its source, its destination wallet or sink, its reason and the
   affected entities (`ECO-002`). A flow with no defined source is a bug (`ECO-005`).
3. **Check which character is active.** Only the active character and business may change (`PRG-002`); inactive or
   paused states produce no income (`PRG-006`); payments at the player's own inactive business follow `PRG-009`.
4. **Make it idempotent:** every transaction has a unique ID, a task pays once, replays do nothing (`ECO-003`,
   `SAV-004`), and repetition exploits are closed (`ECO-004`).
5. **Keep numbers out of code and out of your head:** values come from owner-decided data (`ECO-007`, `ECO-008`,
   `ARC-007` as Proposal).
6. **Answer the exploit checklist** in `docs/design/economy.md` in the design itself.
7. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] One currency; one wallet per signature character; no cross-character path while `OD-44` is open
      (`ECO-001`, `PRG-001`).
- [ ] Every wallet change is a transaction with ID, source, reason and entities (`ECO-002`, `ARC-005`).
- [ ] Pay once; replay is a no-op; start/cancel and fake-service exploits blocked (`ECO-003`, `ECO-004`).
- [ ] No money from duplication, cooperative splits, switching, disconnecting or reconnecting (`ECO-005`).
- [ ] No passive, idle, offline, paused or inactive income (`PRG-006`); inactive businesses unchanged (`PRG-005`).
- [ ] Own-inactive-business payment debits the visitor only (`PRG-007`, `PRG-009`).
- [ ] Graphics profile changes no economic number (`GFX-003`).
- [ ] Every number is the owner's or a placeholder citing `ECO-008`; recovery is labelled Proposal (`ECO-006`).

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in eco-002 eco-005 eco-008 prg-006 prg-009 d-088 od-43 od-44; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -nE 'Rp ?[0-9]|[0-9]+ ?%|x ?[0-9]' <your-file>   # every amount must be an owner example or decided value
```

Planned tests (from M1/M9, not yet runnable), listed in `docs/development/validation.md`: transaction replay changes
nothing (`ECO-003`, `SAV-004`); a session with paused world and inactive businesses produces zero income (`PRG-006`);
the portability round trip (`docs/planning/roadmap.md#mp4`).

## Related skills

- Wargamaya: `wargamaya-frozen-progression`, `wargamaya-cooperative-employment`, `wargamaya-portfolio-sync`,
  `wargamaya-businesses`, `wargamaya-multiplayer`, `wargamaya-validation`.
- Reusable: `game-economy-ledger`, `game-persistence`, `game-simulation-architecture`, `game-localization` (Rupiah
  formatting), `godot-typed-gdscript`.
