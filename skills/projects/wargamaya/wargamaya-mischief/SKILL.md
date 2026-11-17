---
name: wargamaya-mischief
description: Apply Wargamaya's Mischief Mode rules - host-configured, non-destructive social interactions between players (gags, pushes, sprays, honks, emotes, task interruptions), no permanent damage, resumable tasks, no economic penalty, cooldowns and protection (MIS rules; modes are a Proposal). Use when designing, implementing or reviewing Wargamaya pranks, player-to-player interactions, host interaction permissions or protection settings. Not for other host options (wargamaya-environment-rules), cooperative work (wargamaya-cooperative-employment) or animation production (character-rigs-animation).
---

# Wargamaya Mischief Mode

Mischief Mode is the one place where a Wargamaya host configures the world: which light-hearted interactions players
may use on each other. Everything about it must be harmless to progression and money. This skill maps mischief work to
the canonical rules and keeps the many undecided parts (modes, interaction list, cooldown values) clearly open. Read
each cited rule before acting; this skill does not restate them.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. When this skill was written (2026-11-30) the current milestone was M0.2 and
   M0.3 was **not** authorized. The status file wins if newer. Mischief is MP7 work (`docs/planning/roadmap.md#mp7`); do
   not exceed the authorized milestone (`PRC-001`, `docs/rules/process.md#prc-001`; `PRC-010`,
   `docs/rules/process.md#prc-010`).
2. Read `AGENTS.md`, `docs/glossary.md` (Mischief Mode, developer-controlled rule), `docs/rules/README.md` and the rule
   rows below.
3. **The interaction modes are a Proposal.** `MIS-006` derives from `D-073`, which is a Proposal. The mode contents in
   `docs/design/mischief.md#interaction-modes-proposal` are an agent draft (Recommendation). The interaction list
   there is candidates only. Never present any of these as Confirmed (`PRC-004`, `docs/rules/process.md#prc-004`).
4. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Candidates, safety rules, modes, content guidance | `docs/design/mischief.md` |
| Rule text | `docs/rules/multiplayer.md` (MIS section) |
| Why this is the only host setting | `docs/rules/environment.md#env-001`, `docs/rules/multiplayer.md#mpl-016` |
| Interrupted work at a business | `docs/design/cooperative-employment.md#exploit-prevention` |
| Shared animation library | `docs/art/animation-library.md` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `MIS-001` | `docs/rules/multiplayer.md#mis-001` | host configures social interaction permissions | Confirmed |
| `MIS-002` | `docs/rules/multiplayer.md#mis-002` | no permanent damage | Confirmed |
| `MIS-003` | `docs/rules/multiplayer.md#mis-003` | interrupted task keeps progress | Confirmed |
| `MIS-004` | `docs/rules/multiplayer.md#mis-004` | no indirect economic penalties | Confirmed |
| `MIS-005` | `docs/rules/multiplayer.md#mis-005` | cooldowns, recovery, moderation, personal protection | Confirmed (values open) |
| `MIS-006` | `docs/rules/multiplayer.md#mis-006` | Peaceful, Playful, Chaotic modes | Proposal |
| `ENV-001` | `docs/rules/environment.md#env-001` | everything else developer-controlled | Confirmed |
| `MPL-016` | `docs/rules/multiplayer.md#mpl-016` | Mischief is the only host world setting | Confirmed |
| `ECO-004` | `docs/rules/progression-economy.md#eco-004` | repetition exploits blocked | Confirmed |
| `ECO-005` | `docs/rules/progression-economy.md#eco-005` | money only from defined sources | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | validated commands | Confirmed |
| `AST-008` | `docs/rules/assets.md#ast-008` | shared skeleton and animation library | Confirmed |
| `NPC-009` | `docs/rules/npc-employees.md#npc-009` | dialogue in both languages | Confirmed |

Source decisions: `D-071`, `D-072` (Confirmed) and `D-073` (**Proposal**), in `docs/planning/decision-log.md`.
Player-facing text is bilingual (`D-004`).

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-26` | `docs/planning/open-decisions.md#od-26` | confirm modes; interactions, animations, cooldowns, limits |
| `OD-55` | `docs/planning/open-decisions.md#od-55` | age rating for cartoon punching |
| `OD-59` | `docs/planning/open-decisions.md#od-59` | player communication and moderation |
| `OD-54` | `docs/planning/open-decisions.md#od-54` | accessibility, motion and camera comfort |

## Workflow

1. **Host settings boundary.** The only host-configurable world settings are interaction permissions (`MIS-001`,
   `MPL-016`). A mischief settings screen must not expose any `ENV-001` item.
2. **Model modes as data, not as fixed behaviour.** Because modes are a Proposal (`MIS-006`) and their contents are
   open (`OD-26`), represent the permission set so that a different mode list or contents can be swapped in without
   code changes. Do not hard-code the draft table from `docs/design/mischief.md`.
3. **Harmlessness first.** For each interaction, list every state it can touch and show it is presentation or a
   temporary, recoverable state only (`MIS-002`). Task interruptions pause and resume with progress intact
   (`MIS-003`).
4. **No economic side effects.** Customers, reputation, orders and timeouts must not suffer from mischief (`MIS-004`).
   The timer-pausing approach in `docs/design/mischief.md` is a Recommendation; any mechanism that satisfies the rule is acceptable.
   Mischief never creates or moves money (`ECO-005`).
5. **Limits.** Implement cooldowns, recovery protection, host moderation and personal protection as configurable data
   with **no values filled in**: values are open (`MIS-005`, `OD-26`).
6. **Authority.** Mischief actions are commands validated by the host (`ARC-005`).
7. **Content.** Cartoon punching needs an age-rating review before store release (`OD-55`); flag it in reports.
8. **Report** rules touched and open decisions waiting. Unreviewed work is "built, awaiting review" (`PRC-008`,
   `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] Host can change only interaction permissions (`MIS-001`, `MPL-016`, `ENV-001`).
- [ ] No permanent change to characters, properties, vehicles, inventory or progression (`MIS-002`).
- [ ] Interrupted tasks resume with progress (`MIS-003`).
- [ ] No lost customers, reputation, failed orders or timeouts from mischief (`MIS-004`).
- [ ] Cooldowns, recovery, moderation and personal protection exist with values left open (`MIS-005`, `OD-26`).
- [ ] Modes labelled Proposal; draft contents not hard-coded (`MIS-006`, `D-073`).
- [ ] Repeated mischief cannot farm rewards or penalties (`ECO-004`).
- [ ] Interaction text in English and Bahasa Indonesia (`NPC-009`, `D-004`).
- [ ] Age-rating question (`OD-55`) noted for any physical gag.

## Verify

- From MP7, tests that run each interaction repeatedly against a working player and assert that wallet, reputation,
  customer outcomes and task progress are unchanged (`MIS-002` to `MIS-004`). Run and report through
  `wargamaya-validation`.
- Documentation edits: `node tools/check-docs.mjs` (the documentation check).

## Related skills

- Wargamaya: `wargamaya-multiplayer`, `wargamaya-cooperative-employment`, `wargamaya-environment-rules`,
  `wargamaya-characters` (shared animations), `wargamaya-economy`, `wargamaya-validation`.
- Reusable: `game-multiplayer-networking` (validated player commands), `character-rigs-animation` (gag animations on
  the shared rig), `game-simulation-architecture` (pausing timers), `game-localization`.
