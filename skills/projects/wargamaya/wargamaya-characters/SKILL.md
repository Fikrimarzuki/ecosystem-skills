---
name: wargamaya-characters
description: Apply Wargamaya's character rules (CHR) and the camera and input rules that touch characters (CAM) - signature characters with fixed identity and occupation, semi-customization presets, one active character and switching, the shared humanoid skeleton, modular clothing, hand sockets and the shared animation library. Use when designing, prototyping or reviewing Wargamaya characters, customization, rigs, clothing, animation clips, switching or character cameras and input. Not for NPC behaviour (wargamaya-npcs), freeze rules (wargamaya-frozen-progression) or art style (wargamaya-art-direction).
---

# Wargamaya characters

Packages the Wargamaya documents on signature characters, customization, the shared rig and animation library, and
the camera and input rules that touch characters. The character rules are Confirmed; the camera system, rig details
and clip list are Proposals that M0.3 prototypes and M2/M4 finalize. This skill decides nothing. All paths are
relative to the `game-wargamaya` repository root, which is the canonical source: if this skill and the docs disagree,
the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. This skill was last updated on 2026-12-10
   (M0.4R.2): all game work so far is on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not
   authorized. If project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). Each milestone has its own
   prototype limits `PRC-011` (`docs/rules/process.md#prc-011`) to `PRC-018`
   (`docs/rules/process.md#prc-018`).
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/characters-controls-transport.md`, `docs/planning/open-decisions.md`, then the documents below.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a Proposal or
   Recommendation: `PRC-004` (`docs/rules/process.md#prc-004`). No commits: `PRC-003`
   (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Signature characters, customization categories, switching, World Mode | `docs/design/characters.md` |
| Skeleton family, bone set, proportions, faces, clothing, skin tones, sockets | `docs/art/character-rig.md` |
| Clip principles, naming, initial clip list, blending | `docs/art/animation-library.md` |
| Camera modes, input methods, contextual actions, M0.3 questions | `docs/design/cameras-controls.md` |
| What switching does in each mode | `docs/design/single-player.md`, `docs/design/multiplayer.md` |
| Character triangle budgets (Provisional) | `docs/art/asset-specification.md` |
| Milestones | `docs/planning/roadmap.md#m0-3`, `#m2`, `#m4` |
| Character selection, return paths, saved locations | `docs/design/game-flow.md` |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `CHR-001` | `docs/rules/characters-controls-transport.md#chr-001` | fixed identity and occupation | Confirmed |
| `CHR-002` | `docs/rules/characters-controls-transport.md#chr-002` | limited presets, stays recognizable | Confirmed |
| `CHR-003` | `docs/rules/characters-controls-transport.md#chr-003` | one character at a time, safe switching | Confirmed |
| `CAM-001` | `docs/rules/characters-controls-transport.md#cam-001` | four camera modes, contextual overrides | Proposal (prototype validation in M0.3/M4) |
| `CAM-002` | `docs/rules/characters-controls-transport.md#cam-002` | keyboard, mouse and touch through action layer | Confirmed |
| `CAM-003` | `docs/rules/characters-controls-transport.md#cam-003` | landscape-first on mobile | Confirmed |
| `CAM-004` | `docs/rules/characters-controls-transport.md#cam-004` | contextual actions, not permanent buttons | Confirmed |
| `AST-008` | `docs/rules/assets.md#ast-008` | shared skeleton, animations, modular clothing | Confirmed |
| `CHR-004` | `docs/rules/characters-controls-transport.md#chr-004` | changes only through character selection | Confirmed |
| `CHR-005` | `docs/rules/characters-controls-transport.md#chr-005` | what character selection shows | Confirmed |
| `MPL-018` | `docs/rules/multiplayer.md#mpl-018` | selection is personal in multiplayer | Confirmed |
| `ENV-009` | `docs/rules/environment.md#env-009` | selection pauses the single-player world | Confirmed |

Neighbouring rules:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `PRG-001` | `docs/rules/progression-economy.md#prg-001` | own wallet and progression per character | Confirmed |
| `PRG-003` | `docs/rules/progression-economy.md#prg-003` | save and freeze before switching | Confirmed |
| `PRG-004` | `docs/rules/progression-economy.md#prg-004` | previous character becomes an NPC | Confirmed |
| `MPL-011` | `docs/rules/multiplayer.md#mpl-011` | in-session switching after safe completion | Confirmed |
| `GFX-007` | `docs/rules/graphics-performance.md#gfx-007` | switching does not unlock graphics settings | Confirmed |
| `COP-003` | `docs/rules/multiplayer.md#cop-003` | anyone may work at any business | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | essential characters exist on every profile | Confirmed |
| `AST-007` | `docs/rules/assets.md#ast-007` | polygon and texture budgets | Provisional |
| `NPC-009` | `docs/rules/npc-employees.md#npc-009` | dialogue in English and Indonesian | Confirmed |

## Statuses to keep straight

- Confirmed: `D-011`, `D-021`, `D-022`, `D-023`, `D-025` (bindings pending) in
  `docs/planning/decision-log.md` (anchors `#d-011`, `#d-021`, `#d-022`, `#d-023`, `#d-025`).
- **Proposal:** the hybrid camera, `D-024` (`docs/planning/decision-log.md#d-024`). Prototype it; do not ship it as
  settled.
- **Future (EX2):** World Mode's custom character, `D-013` (`docs/planning/decision-log.md#d-013`). Build nothing for
  it.
- **M0.1 guideline (Proposal):** everything in `character-rig.md` and `animation-library.md` beyond `AST-008`, such as
  the bone list, the "5 to 5.5 heads" proportion, face shape keys and clip names.
- *Recommendations* (identity anchors in `characters.md`, the touch layout in `cameras-controls.md`) are not
  decisions.
- Engine facts in the docs are marked "verify for the pinned version" (Godot `SkeletonProfileHumanoid`
  retargeting, the import facing convention). Treat them as unverified until a recorded check exists.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-11` | `docs/planning/open-decisions.md#od-11` | names, final designs, roster size |
| `OD-12` | `docs/planning/open-decisions.md#od-12` | counts of faces, bodies, hair, skin tones |
| `OD-13` | `docs/planning/open-decisions.md#od-13` | camera behaviour, overrides, exact bindings |
| `OD-37` | `docs/planning/open-decisions.md#od-37` | where a switched-away character goes |
| `OD-38` | `docs/planning/open-decisions.md#od-38` | World Mode character beside signature characters |
| `OD-54` | `docs/planning/open-decisions.md#od-54` | accessibility: remapping, motion and camera comfort |
| `OD-58` | `docs/planning/open-decisions.md#od-58` | starting character and unlocks |
| `OD-26` | `docs/planning/open-decisions.md#od-26` | which Mischief clips exist |

Refer to characters by role ("the Bengkel owner") until `OD-11` is answered, as `characters.md` does. Do not invent
names, personalities, preset counts or key bindings.

## Current architecture (M0.4R to M0.4R.2)

Proven on the prototype and recorded in the docs (`docs/architecture/environments.md`, `docs/design/game-flow.md`,
`docs/architecture/persistence.md`). Cite the rules, not this summary; the docs win.

- **Character selection is the only way to change character** (`CHR-004`, `D-108`): a running task is finished or,
  with the player's confirmation, cancelled without payment; the character's location (environment included) and the
  profile are saved; gameplay is unloaded; selection shows occupation, business level, wallet, started or not and
  where each character is (`CHR-005`); the chosen character loads at their saved location, inside a business if that
  is where they were. There is no direct in-world switch (`SD-16` is history).
- In single-player the world does not advance while selection is shown (`ENV-009`); in multiplayer selection is
  personal and never pauses or disconnects the others (`MPL-018`).
- Every signature character keeps an independent wallet in the one town; saves are whole profiles (`SAV-011`).

## Workflow

1. **Classify the task:** design text, rig or clip specification, prototype (M0.3 scope: one rigged humanoid,
   shared-skeleton animations, a clothing swap, third-person and isometric cameras; only once authorized), or review.
2. **Read the rules it touches** and their source decisions. Note which parts are Proposal.
3. **Check the open decisions** above. Stop and ask when the task needs one answered.
4. **Identity before presentation:** keep one canonical character configuration with stable IDs; customization picks
   presets inside it (`CHR-002`). Every humanoid uses the one skeleton family (`AST-008`), with hand sockets shared
   so any character can perform any occupation's clips (`COP-003`).
5. **Input through actions:** characters respond to input actions, never device events (`CAM-002`); interactions are
   offered contextually (`CAM-004`).
6. **Switching:** through character selection only (`CHR-004`, `CHR-005`), following `CHR-003` with the mode-specific
   rules (`PRG-003`, `PRG-004`, `MPL-011`, `MPL-018`); hand freeze details to `wargamaya-frozen-progression`.
7. **Review** with the checklist and report "built, awaiting review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Review checklist

- [ ] Identity and occupation are fixed and not exposed to customization (`CHR-001`).
- [ ] Customization uses limited presets and the result stays recognizable (`CHR-002`).
- [ ] One active character per player; switching keeps the world and progression (`CHR-003`) and goes through
  character selection, with the saved location and environment restored (`CHR-004`, `CHR-005`).
- [ ] One skeleton family, modular clothing, shared clip library (`AST-008`).
- [ ] Camera work is labelled Proposal (`CAM-001`); input goes through an action layer (`CAM-002`).
- [ ] Touch is complete and landscape-first (`CAM-003`); actions are contextual (`CAM-004`).
- [ ] Essential characters render on every graphics profile (`GFX-005`).
- [ ] Player-facing text and voice lines planned in both languages (`NPC-009`, `D-004`).
- [ ] No invented names, counts, bindings or budgets; open items cite their `OD`.

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in chr-001 chr-002 chr-003 cam-001 ast-008 d-024 od-11 od-13; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
grep -n "SD-[0-9]" <your-file>   # superseded records only as history
```

Planned acceptance (M4, not yet runnable): each character stays recognizable under every customization, and touch and
keyboard-and-mouse are both complete (`docs/planning/roadmap.md#m4`).

## Related skills

- Wargamaya: `wargamaya-art-direction`, `wargamaya-asset-generation`, `wargamaya-frozen-progression` (switching
  freeze), `wargamaya-multiplayer` (in-session switching), `wargamaya-npcs` (switched-away characters as NPCs),
  `wargamaya-cooperative-employment`, `wargamaya-mischief` (Mischief clips).
- Reusable: `character-rigs-animation`, `low-poly-3d-art`, `blender-automation`, `godot-typed-gdscript`,
  `game-cross-platform` (touch and input), `game-localization`. Community `godot-animation` is optional background
  reading only (reviewed, not approved).
