---
name: wargamaya-multiplayer
description: Apply Wargamaya's multiplayer session rules - private host sessions with room codes, same-platform compatibility groups first, version checks, full portfolio integration, day-boundary admission, reconnection without waiting, character switching, closed inactive businesses, no NPC automation (MPL rules). Use when designing, implementing or reviewing Wargamaya sessions, lobbies, joining, admission, disconnects, reconnection or networking. Not for transaction return (wargamaya-portfolio-sync), working at others' businesses (wargamaya-cooperative-employment) or pranks (wargamaya-mischief).
---

# Wargamaya multiplayer

Wargamaya multiplayer is a cooperative extension of each player's own portfolio, hosted by a player for at most a
small private group. This skill maps session work to the canonical rules, decisions and open questions, and marks
what is a Recommendation rather than a decision. It does not restate rules: read each cited rule before acting.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. This skill was last updated on 2026-12-10 (M0.4R.2): all game work so far
   is
   on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not authorized. The status file wins if newer.
   Multiplayer networking is excluded from every
   prototype milestone so far (`PRC-018`, `docs/rules/process.md#prc-018`) and belongs to the MP milestones in
   `docs/planning/roadmap.md`
   (`#mp0` onwards). Never exceed the authorized milestone (`PRC-001`, `docs/rules/process.md#prc-001`).
2. Read `AGENTS.md`, `docs/glossary.md` (admission, reconnection, day boundary, compatibility group, closed),
   `docs/rules/README.md` and the rule rows below.
3. `docs/architecture/networking.md` decides nothing beyond its cited rules. Its "Authority" section and transport
   table are Recommendations and options (`ARC-010`, `OD-33`). Do not present them as chosen (`PRC-004`,
   `docs/rules/process.md#prc-004`).
4. `SD-02` and `SD-04` are superseded history; never build them (`PRC-006`, `docs/rules/process.md#prc-006`).
5. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Sessions, joining, switching, disconnects | `docs/design/multiplayer.md` |
| Transports, trust boundaries, compatibility groups | `docs/architecture/networking.md` |
| Rule text | `docs/rules/multiplayer.md` (MPL section) |
| What travels back to the guest | `docs/architecture/portfolio-sync.md` (use `wargamaya-portfolio-sync`) |
| Plot slots for admitted properties | `docs/rules/world-plots.md`, `docs/architecture/property-portability.md` |
| Milestone order | `docs/planning/roadmap.md#mp0`, `#mp1`, `#mp4`, `#mp8`, `#mp9`, `#mp10` |
| Environments in a session, membership on the host | `docs/architecture/environments.md#multiplayer` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `MPL-001` | `docs/rules/multiplayer.md#mpl-001` | same personal portfolio, no separate save | Confirmed |
| `MPL-002` | `docs/rules/multiplayer.md#mpl-002` | private host sessions, player limit | Confirmed |
| `MPL-003` | `docs/rules/multiplayer.md#mpl-003` | room codes | Confirmed |
| `MPL-004` | `docs/rules/multiplayer.md#mpl-004` | same-platform compatibility groups until MP10 | Confirmed |
| `MPL-005` | `docs/rules/multiplayer.md#mpl-005` | version validation before admission | Confirmed |
| `MPL-006` | `docs/rules/multiplayer.md#mpl-006` | whole portfolio comes along | Confirmed |
| `MPL-007` | `docs/rules/multiplayer.md#mpl-007` | compatible plot slot per property | Confirmed |
| `MPL-008` | `docs/rules/multiplayer.md#mpl-008` | late joiners wait for day boundary | Confirmed |
| `MPL-009` | `docs/rules/multiplayer.md#mpl-009` | day-boundary transition order and rollback | Confirmed |
| `MPL-010` | `docs/rules/multiplayer.md#mpl-010` | lobby players enter together | Confirmed |
| `MPL-011` | `docs/rules/multiplayer.md#mpl-011` | in-session character switching | Confirmed |
| `MPL-012` | `docs/rules/multiplayer.md#mpl-012` | switching never relocates property | Confirmed |
| `MPL-013` | `docs/rules/multiplayer.md#mpl-013` | inactive multiplayer businesses are closed | Confirmed |
| `MPL-014` | `docs/rules/multiplayer.md#mpl-014` | disconnect freezes the player's businesses | Confirmed |
| `MPL-015` | `docs/rules/multiplayer.md#mpl-015` | reconnection separate from admission | Confirmed |
| `MPL-016` | `docs/rules/multiplayer.md#mpl-016` | hosts cannot change developer rules | Confirmed |
| `MPL-017` | `docs/rules/multiplayer.md#mpl-017` | reconnect without waiting once sync safe | Confirmed |
| `NPC-008` | `docs/rules/npc-employees.md#npc-008` | NPC employee automation off in multiplayer | Confirmed |
| `COP-001` | `docs/rules/multiplayer.md#cop-001` | players do every multiplayer task | Confirmed |
| `ENV-005` | `docs/rules/environment.md#env-005` | host syncs clock and weather | Confirmed |
| `GFX-006` | `docs/rules/graphics-performance.md#gfx-006` | graphics locked for the session | Confirmed |
| `GFX-007` | `docs/rules/graphics-performance.md#gfx-007` | switching keeps graphics lock | Confirmed |
| `ARC-005` | `docs/rules/architecture.md#arc-005` | validated commands, one path for both modes | Confirmed |
| `ARC-010` | `docs/rules/architecture.md#arc-010` | networking separate, nothing chosen before MP1 | Confirmed |
| `SAV-009` | `docs/rules/persistence-trust.md#sav-009` | one live session per portfolio | Proposal |
| `SAV-010` | `docs/rules/persistence-trust.md#sav-010` | no anti-cheat claims for player hosts | Confirmed |
| `PLT-009` | `docs/rules/world-plots.md#plt-009` | one business per simulator type | Confirmed |
| `MPL-018` | `docs/rules/multiplayer.md#mpl-018` | character selection is personal | Confirmed |
| `MPL-019` | `docs/rules/multiplayer.md#mpl-019` | players in different environments at once | Confirmed |
| `ARC-012` | `docs/rules/architecture.md#arc-012` | membership is session state, never authoritative | Confirmed |

Key decisions in `docs/planning/decision-log.md`: `D-054` to `D-063`, `D-080`, `D-075`, and the M0.2 additions
`D-086` (reconnect without waiting; Confirmed) and `D-087` (no mid-day admission; Confirmed). `D-065` (owner presence)
and `D-069` (exclusive sessions) are **Proposals**.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-62` | `docs/planning/open-decisions.md#od-62` | reconnection: place kept, "safe", absent player's businesses |
| `OD-63` | `docs/planning/open-decisions.md#od-63` | waiting experience before the day boundary |
| `OD-33` | `docs/planning/open-decisions.md#od-33` | topology, transport, relay, signalling |
| `OD-08` | `docs/planning/open-decisions.md#od-08` | which free slot each property gets |
| `OD-28` | `docs/planning/open-decisions.md#od-28` | employees at an active multiplayer business |
| `OD-29` | `docs/planning/open-decisions.md#od-29` | whether guests change any world save |
| `OD-30` | `docs/planning/open-decisions.md#od-30` | graphics-lock scope |
| `OD-25` | `docs/planning/open-decisions.md#od-25` | enforcing one live session without a server |
| `OD-47` | `docs/planning/open-decisions.md#od-47` | player identity without accounts |
| `OD-59` | `docs/planning/open-decisions.md#od-59` | player communication and moderation |

## Current architecture (M0.4R to M0.4R.2)

Recorded in the docs; nothing networked is built (`ARC-010`). Cite the rules, not this summary.

- Players may be in different environments at once; the host keeps the whole town and every player's environment
  membership, and validates a guest's business commands against it; each device loads only its player's
  environment (`MPL-019`, `ARC-012`, `docs/architecture/environments.md#multiplayer`).
- Character selection is personal: no disconnect, no reallocation, the others keep playing, the world keeps running
  (`MPL-018`, `ENV-009`).
- The single-player suspension of a business outside its environment does **not** apply: multiplayer keeps manual
  task earnings, closed inactive businesses, no employee automation and cooperative employment (`D-116`,
  `MPL-013`, `NPC-008`). Whether an owner must be inside their active business is open (`OD-23`).
- Leaving with an unfinished task asks first and pays nothing, for owners and invited workers alike (`WLD-011`).
- A session exit is a future synchronization checkpoint (`SAV-015`).

## Workflow

1. **Locate the flow.** Is the work about session creation, discovery, admission (new portfolio), reconnection
   (already-integrated portfolio), switching, disconnect, or leave? Admission and reconnection are different flows
   (`MPL-015`, `MPL-017`); a reconnection must never run the admission transition.
2. **Same platform first.** Carry the compatibility group in discovery and in the admission handshake and reject
   mismatches at both (`MPL-004`). Do not design cross-platform behaviour before its milestone (MP9, MP10).
3. **Admission.** Validate versions (`MPL-005`), then follow the transition in `MPL-009` exactly as written; the
   diagram in `docs/design/multiplayer.md` explains it. Late joiners wait (`MPL-008`, `D-087`); the wait's experience
   is open (`OD-63`).
4. **Integration.** Whole portfolio (`MPL-006`), slots for every property including unstarted ones (`MPL-007`).
   Slot choice is open (`OD-08`).
5. **During play.** Commands are validated by the host (`ARC-005`); the clock and weather come from the host
   (`ENV-005`); NPC employees do not work (`NPC-008`, `COP-001`); inactive businesses are closed (`MPL-013`). For work
   at another player's business use `wargamaya-cooperative-employment`.
6. **Disconnect and reconnect.** Apply `MPL-014` and `MPL-017`. What "safe" means is open (`OD-62`); the definition in
   `docs/architecture/portfolio-sync.md#reconnection` is a Recommendation. Put the safety check behind one function so
   the owner's answer
   slots in.
7. **Trust.** Never claim protection against a malicious host (`SAV-010`); see the trust table in
   `docs/architecture/networking.md`.
8. **Report** rules touched and open decisions waiting. Unreviewed work is "built, awaiting review" (`PRC-008`,
   `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] Uses the player's own portfolio; no multiplayer-only character, wallet or save (`MPL-001`).
- [ ] Group check at discovery and admission (`MPL-004`); version check before anything is imported (`MPL-005`).
- [ ] No mid-day admission (`MPL-008`, `D-087`); transition order and rollback per `MPL-009`.
- [ ] Reconnection skips admission and waits only for safe sync (`MPL-015`, `MPL-017`, `D-086`).
- [ ] Switching per `MPL-011`/`MPL-012`, through a personal character selection (`MPL-018`); graphics stay locked
  (`GFX-006`, `GFX-007`).
- [ ] Environment membership held by the host and never written into authoritative state (`MPL-019`, `ARC-012`).
- [ ] Inactive businesses closed (`MPL-013`); employee automation off (`NPC-008`, `COP-001`).
- [ ] No host option for developer-controlled rules (`MPL-016`).
- [ ] Transport, relay or topology not presented as chosen (`ARC-010`, `OD-33`).
- [ ] `SAV-009` and `D-065` labelled Proposal; no `OD-##` answered.

## Verify

- Documentation edits: `node tools/check-docs.mjs` (the documentation check).
- From MP2 the planned checks are failure injection at each transition step, random disconnects and mismatch rejection
  (`docs/development/validation.md#multiplayer-checks`). Run them through `wargamaya-validation`.

## Related skills

- Wargamaya: `wargamaya-portfolio-sync`, `wargamaya-cooperative-employment`, `wargamaya-mischief`,
  `wargamaya-environment-rules`, `wargamaya-world-plots` (slots), `wargamaya-npcs`, `wargamaya-frozen-progression`,
  `wargamaya-performance` (graphics lock), `wargamaya-validation`.
- Reusable: `game-multiplayer-networking`, `game-persistence`, `game-economy-ledger`, `game-simulation-architecture`,
  `game-cross-platform`.
