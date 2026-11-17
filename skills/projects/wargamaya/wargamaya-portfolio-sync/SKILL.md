---
name: wargamaya-portfolio-sync
description: Apply Wargamaya's portable-portfolio and persistence rules - separate portfolio, world save and device preference partitions, schema versions and migrations, atomic saves, idempotent transactions, revision-based conflict detection, checkpoints and recovery, global entity IDs, import/export, and returning multiplayer earnings to the guest (SAV rules, PRG-008). Use when designing, implementing or reviewing Wargamaya save files, portfolio sync, transaction journals, reconnection recovery or export/import. Not for session admission (wargamaya-multiplayer) or reward amounts (wargamaya-economy).
---

# Wargamaya portfolio synchronization

A Wargamaya player owns one portfolio that moves between single-player and multiplayer and must come back with every
legitimate change and nothing else. This skill routes persistence and sync work to the canonical rules, separates the
decided requirements from the Recommended mechanism, and lists the questions only the owner can answer. Read each
cited
rule before acting; this skill does not restate them.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. This skill was last updated on 2026-12-10 (M0.4R.2): all game work so far
   is
   on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not authorized. The status file wins if newer.
   Production save systems are M1 work and sync is MP0/MP4 work
   (`docs/planning/roadmap.md#mp0`, `#mp4`); do not exceed the authorized milestone (`PRC-001`,
   `docs/rules/process.md#prc-001`; prototype limits `PRC-011` to `PRC-018`, `docs/rules/process.md#prc-018`).
2. Read `AGENTS.md`, `docs/glossary.md` (portfolio, world save, host world, reconnection), `docs/rules/README.md` and
   the rule rows below.
3. `docs/architecture/portfolio-sync.md` says its design is a **Recommendation** to be proven. The "Approach" column
   in
   `docs/architecture/persistence.md` and its JSON format note are Recommendations too. Only the cited rules are
   decided (`PRC-004`, `docs/rules/process.md#prc-004`).
4. `SD-03` (separate multiplayer saves) is superseded history; never build it (`PRC-006`,
   `docs/rules/process.md#prc-006`).
5. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Lifecycle: submit, admit, play, return; conflicts; recovery | `docs/architecture/portfolio-sync.md` |
| Partitions, requirements, platform storage, cadence | `docs/architecture/persistence.md` |
| Rule text | `docs/rules/persistence-trust.md` |
| Ledger transactions | `docs/rules/progression-economy.md` (ECO section) |
| Round-trip acceptance example | `docs/architecture/portfolio-sync.md#the-acceptance-example`, `docs/planning/roadmap.md#mp4` |
| Trust limits | `docs/architecture/networking.md#trust-boundaries` |
| Save profiles, checkpoints, deletion and restore, save isolation | `docs/architecture/persistence.md#save-profiles` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `SAV-001` | `docs/rules/persistence-trust.md#sav-001` | three separate save partitions | Confirmed |
| `SAV-002` | `docs/rules/persistence-trust.md#sav-002` | schema version, ordered migrations, refuse newer | Confirmed |
| `SAV-003` | `docs/rules/persistence-trust.md#sav-003` | atomic saves | Confirmed |
| `SAV-004` | `docs/rules/persistence-trust.md#sav-004` | idempotent transaction IDs | Confirmed |
| `SAV-005` | `docs/rules/persistence-trust.md#sav-005` | revision counter and last transaction ID | Confirmed |
| `SAV-006` | `docs/rules/persistence-trust.md#sav-006` | recovery: checkpoint plus confirmed transactions | Confirmed |
| `SAV-007` | `docs/rules/persistence-trust.md#sav-007` | global entity IDs, single owner | Confirmed |
| `SAV-008` | `docs/rules/persistence-trust.md#sav-008` | export and validated import | Confirmed |
| `SAV-009` | `docs/rules/persistence-trust.md#sav-009` | one live session per portfolio | Proposal |
| `SAV-010` | `docs/rules/persistence-trust.md#sav-010` | integrity checks are not anti-cheat | Confirmed |
| `PRG-008` | `docs/rules/progression-economy.md#prg-008` | progression portable between modes | Confirmed |
| `ECO-002` | `docs/rules/progression-economy.md#eco-002` | every wallet change is a transaction | Confirmed |
| `ECO-003` | `docs/rules/progression-economy.md#eco-003` | pay out once; replay has no effect | Confirmed |
| `ECO-005` | `docs/rules/progression-economy.md#eco-005` | no money from sync side effects | Confirmed |
| `MPL-006` | `docs/rules/multiplayer.md#mpl-006` | whole portfolio comes along | Confirmed |
| `MPL-014` | `docs/rules/multiplayer.md#mpl-014` | disconnect freezes businesses | Confirmed |
| `MPL-017` | `docs/rules/multiplayer.md#mpl-017` | reconnect once synchronization is safe | Confirmed |
| `GFX-002` | `docs/rules/graphics-performance.md#gfx-002` | graphics settings never in saves | Confirmed |
| `ARC-001` | `docs/rules/architecture.md#arc-001` | single-player offline, local storage | Confirmed |
| `SAV-011` | `docs/rules/persistence-trust.md#sav-011` | a save profile is one complete game | Confirmed |
| `SAV-012` | `docs/rules/persistence-trust.md#sav-012` | several profiles; operations; initial defaults | Confirmed |
| `SAV-013` | `docs/rules/persistence-trust.md#sav-013` | device settings never in a profile | Confirmed |
| `SAV-014` | `docs/rules/persistence-trust.md#sav-014` | earlier saves preserved, never deleted silently | Confirmed |
| `SAV-015` | `docs/rules/persistence-trust.md#sav-015` | autosave checkpoints, unchanged saves skipped | Confirmed |
| `SAV-016` | `docs/rules/persistence-trust.md#sav-016` | recoverable deletion | Confirmed |
| `SAV-017` | `docs/rules/persistence-trust.md#sav-017` | player, backup, development, benchmark, test saves and preferences isolated | Confirmed |

Source decisions: `D-068`, `D-070`, `D-086` (Confirmed) and `D-069` (**Proposal**), in
`docs/planning/decision-log.md`.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-25` | `docs/planning/open-decisions.md#od-25` | enforcing one live session without a server |
| `OD-29` | `docs/planning/open-decisions.md#od-29` | whether sessions change any world save |
| `OD-36` | `docs/planning/open-decisions.md#od-36` | save storage per platform, cloud backup |
| `OD-47` | `docs/planning/open-decisions.md#od-47` | player identity without accounts |
| `OD-62` | `docs/planning/open-decisions.md#od-62` | "safe" sync; undelivered transactions at session end |
| `OD-43` | `docs/planning/open-decisions.md#od-43` | money price scale and storage format |

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **Save profiles** are the save unit: one world save plus the whole portfolio, several side by side (`SAV-011`,
  `SAV-012`); initial defaults: eight profiles, five-minute autosave, recoverable deletion (`D-117`).
- **Checkpoints:** entering or leaving a business, returning to character selection or the main menu, a major property
  upgrade, the end of an in-game day; an automatic save of an unchanged state is skipped; a multiplayer session exit
  is a future synchronization checkpoint (`SAV-015`).
- **Deletion moves, restore moves back** (`SAV-016`); an earlier prototype save is imported by copy once and never
  modified (`SAV-014`).
- **Save isolation** (`SAV-017`, `D-121`): every run has one persistence context. Only an ordinary launch uses the
  player's profiles and device preferences; development (`--play`), benchmark and test runs use their own roots and
  never fall back to the player's locations; a root that cannot be prepared disables saving instead. A write fence
  refuses writes into the player's data from any other context, and the earlier save is read-only everywhere.
  Device preferences stay outside profiles (`SAV-013`). Recovery backups are kept and never overwritten.
- **Lesson (M0.4R.1):** a profile-less benchmark that changed character saved into the default folder, which held the
  player's real save. Check that a new run kind cannot reach player data before running it, and keep the validation's
  player-data fingerprint check (`docs/development/validation.md#prototype-check`).

## Workflow

1. **Name the partition** each new field belongs to (`SAV-001`, the table in
   `docs/architecture/persistence.md#partitions`). Device
   preferences never enter a portfolio or world save (`GFX-002`); the world save references portfolio entities by ID
   and never copies them.
2. **Version it.** Any schema change bumps the version and adds an ordered migration with fixture tests
   (`SAV-002`). A newer file than the build understands is refused untouched.
3. **Write atomically** (`SAV-003`) and assume the process can be killed at any point, including web tab hide and
   mobile backgrounding (`docs/architecture/persistence.md#platform-storage`).
4. **Change progression only through transactions** with idempotent IDs (`SAV-004`, `ECO-002`, `ECO-003`). Returning
   from multiplayer applies confirmed transactions to the guest's own copy; the guest's local portfolio remains its
   source of truth (`docs/architecture/portfolio-sync.md#lifecycle`, Recommendation).
5. **Detect, never merge silently.** Compare revision and last transaction ID on import and return (`SAV-005`); a
   divergence goes to the player.
6. **Recover** per `SAV-006`; reconnection follows `MPL-017` with "safe" left open (`OD-62`).
7. **Ownership.** Global IDs; reject duplicate ownership on admission and import (`SAV-007`, `SAV-008`).
8. **Wording.** Never call checksums tamper-proof or saves cheat-proof (`SAV-010`).
9. **Report** rules touched, open decisions waiting, and whether the round-trip example was exercised. Unreviewed work
   is "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Platform notes (observed in M0.2 with Godot 4.7.2-stable, 2026-11-30)

- Web `user://` is IndexedDB and is not persistent in private browsing; export is the backup path.
- On macOS, a project's `user://` data goes to `~/Library/Application Support/Godot/app_userdata/<name>`, even when
  the
  editor runs in self-contained mode.
- Everything else in `docs/architecture/persistence.md#platform-storage` is "to verify".

## Review checklist

- [ ] Field lives in exactly one partition; no partition embeds another (`SAV-001`, `GFX-002`).
- [ ] Schema version and tested migration present; newer versions refused (`SAV-002`).
- [ ] Temp-write-and-replace or equivalent; interrupted save leaves the old one intact (`SAV-003`).
- [ ] Every progression change has an idempotent transaction ID; replay is a no-op (`SAV-004`, `ECO-003`).
- [ ] Revision and last transaction ID maintained and checked (`SAV-005`).
- [ ] No money or entity created by switch, disconnect, reconnect or retry (`ECO-005`, `SAV-007`).
- [ ] Import validates before writing anything (`SAV-008`).
- [ ] Development, benchmark and test runs write only into their own isolated location, never the player's, and do
  not save at all when it cannot be prepared (`SAV-017`); player data fingerprints unchanged after validation.
- [ ] Profiles: checkpoints, unchanged saves skipped, deletion recoverable (`SAV-015`, `SAV-016`).
- [ ] `SAV-009` treated as Proposal; `OD-25`, `OD-36`, `OD-62` unanswered by the change.
- [ ] No anti-cheat or tamper-proof claims (`SAV-010`).

## Verify

- From M1, the planned core rule tests: transaction replay, interrupted saves, migrations of fixture saves
  (`docs/development/validation.md#core-rule-tests`). From MP2, random disconnects with no lost or duplicated
  transaction and the round trip (`docs/development/validation.md#multiplayer-checks`).
- Documentation edits: `node tools/check-docs.mjs` (the documentation check). See `wargamaya-validation`.

## Related skills

- Wargamaya: `wargamaya-multiplayer`, `wargamaya-economy`, `wargamaya-frozen-progression`,
  `wargamaya-cooperative-employment`, `wargamaya-validation`.
- Reusable: `game-persistence` (atomic writes, migrations), `game-economy-ledger` (journal, idempotency),
  `game-multiplayer-networking`, `game-cross-platform` (storage per platform).
