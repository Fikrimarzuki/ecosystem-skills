---
name: wargamaya-art-direction
description: Apply Wargamaya's art direction and asset rules (AST) - stylized low-poly semi-cartoon Indonesian-inspired 3D, the draft art bible, asset specification (scale, origins, naming, markers, LODs, provisional budgets) and the originality rule AST-012 (no real brands, logos, people or copied games). Use when designing, prototyping or reviewing Wargamaya art, palettes, building kits, props, signage, business identity or asset specs. Not for running generators (wargamaya-asset-generation), rigs and animation (wargamaya-characters) or frame-rate budgets (wargamaya-performance).
---

# Wargamaya art direction

Packages the Wargamaya art bible, asset specification and asset rules for agents. The direction itself is Confirmed;
almost everything below the pillars is an M0.1 draft or guideline for owner review, finalized in M2. This skill tells
you which parts are binding and which are drafts; it decides nothing. All paths are relative to the `game-wargamaya`
repository root, which is the canonical source: if this skill and the docs disagree, the docs win.

## Before you start

1. Read `docs/planning/project-status.md`; it decides what is authorized. When this skill was written (2026-11-30) the
   current milestone was M0.2 (`D-092`, `docs/planning/decision-log.md#d-092`) and M0.3 was **not** authorized. If
   project-status and the decision log disagree about the milestone, stop and ask the owner.
2. Do not exceed the authorized milestone: `PRC-001` (`docs/rules/process.md#prc-001`). M0.2 forbids production
   assets: `PRC-010` (`docs/rules/process.md#prc-010`); prototype labelling: `AST-011` (`docs/rules/assets.md#ast-011`).
3. Read in order: `AGENTS.md`, `docs/glossary.md`, `docs/planning/decision-log.md`, `docs/rules/README.md`,
   `docs/rules/assets.md`, `docs/planning/open-decisions.md`, then the documents below that the task needs.
4. Cite rules by ID; never restate them: `PRC-005` (`docs/rules/process.md#prc-005`). Never promote a draft, Proposal
   or Provisional budget: `PRC-004` (`docs/rules/process.md#prc-004`). No commits or edits to other repositories,
   including Ecosystem Assets: `PRC-003` (`docs/rules/process.md#prc-003`).

## Read only what the task needs

| Task | Read |
| --- | --- |
| Pillars, Indonesian vocabulary, shape language, palette, lighting, business identity | `docs/art/art-direction.md` |
| Format, scale and origins, naming, kits, collision, markers, LODs, budgets | `docs/art/asset-specification.md` |
| Skeleton, proportions, faces, clothing (character art) | `docs/art/character-rig.md` |
| Generator flow, determinism, reuse check | `docs/development/asset-pipeline.md` |
| Asset checks and visual review plan | `docs/development/validation.md` |
| Business silhouettes and branding constraints per simulator | `docs/design/simulators/README.md` and the simulator file |

## Rules

Read the rule text before acting. Topic labels are reminders, not the rule.

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `AST-001` | `docs/rules/assets.md#ast-001` | every shipped asset follows art bible | Confirmed |
| `AST-002` | `docs/rules/assets.md#ast-002` | Blender, GLB, deterministic generators | Confirmed |
| `AST-003` | `docs/rules/assets.md#ast-003` | generators run without any MCP | Confirmed |
| `AST-004` | `docs/rules/assets.md#ast-004` | metres, +Y up, pivot conventions | Proposal (M0.1 guideline) |
| `AST-005` | `docs/rules/assets.md#ast-005` | asset naming scheme | Proposal (M0.1 guideline; finalized in M2) |
| `AST-006` | `docs/rules/assets.md#ast-006` | collision and marker conventions | Proposal (M0.1 guideline) |
| `AST-007` | `docs/rules/assets.md#ast-007` | polygon and texture budgets | Provisional |
| `AST-008` | `docs/rules/assets.md#ast-008` | shared skeleton, animation library, modular clothing | Confirmed |
| `AST-009` | `docs/rules/assets.md#ast-009` | modular building kits, plot-local placement | Confirmed (snapping grid is a Proposal) |
| `AST-010` | `docs/rules/assets.md#ast-010` | Lightweight-compatible version of every asset | Confirmed |
| `AST-011` | `docs/rules/assets.md#ast-011` | no production assets; prototypes labelled | Confirmed |
| `AST-012` | `docs/rules/assets.md#ast-012` | all content original and fictional | Confirmed |
| `AST-013` | `docs/rules/assets.md#ast-013` | pinned Blender through `tools/blender` | Provisional |

Neighbouring rules:

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `GFX-004` | `docs/rules/graphics-performance.md#gfx-004` | decorative entities never block gameplay | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | essential entities exist on every profile | Confirmed |
| `GFX-010` | `docs/rules/graphics-performance.md#gfx-010` | targets and measurements recorded separately | Confirmed |
| `PLT-008` | `docs/rules/world-plots.md#plt-008` | construction inside the buildable volume | Confirmed |
| `CHR-002` | `docs/rules/characters-controls-transport.md#chr-002` | customization keeps character recognizable | Confirmed |

## What is binding and what is a draft

- Binding: the direction (`D-007`, `docs/planning/decision-log.md#d-007`), the Blender and GLB pipeline (`D-009`,
  `docs/planning/decision-log.md#d-009`), originality (`D-010`, `docs/planning/decision-log.md#d-010`), and the
  Confirmed AST rules.
- Draft for owner review: everything in `art-direction.md` below the pillars (palette ramps, materials list,
  lighting, shape language), marked "M0.1 draft". Gameplay size is decided in M0.3, not now.
- Guideline (Proposal): `asset-specification.md` as a whole unless a line cites a Confirmed rule, including the
  1 m grid, marker prefixes, LOD ratios and the facing convention ("verify for the pinned version").
- Provisional: the budget table (`AST-007`, `OD-35`). Never present a budget as a measured result (`GFX-010`).
- Provisional tools: Godot 4.7.2 (`D-093`, `docs/planning/decision-log.md#d-093`) and Blender 5.2.3 (`D-094`,
  `docs/planning/decision-log.md#d-094`); the engine choice stays Provisional until M0.4 (`D-008`).

## Originality (`AST-012`)

Read `docs/rules/assets.md#ast-012` before any naming, signage, logo, product, vehicle or building work. Use real
Indonesian streets and objects as *types* only, as `art-direction.md` describes. Specific traps named in the docs:
the SPBU brand and colours (`docs/design/simulators/spbu.md`) and on-screen content in the Warnet
(`docs/design/simulators/warnet.md`). When unsure whether something is too close to a real brand, building, person
or game, stop and ask the owner. Never invent provenance (source, licence, prompt, seed) for an asset.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question |
| --- | --- | --- |
| `OD-35` | `docs/planning/open-decisions.md#od-35` | confirm polygon and texture budgets |
| `OD-34` | `docs/planning/open-decisions.md#od-34` | reference devices and performance targets |
| `OD-11` | `docs/planning/open-decisions.md#od-11` | signature character names and visual designs |
| `OD-12` | `docs/planning/open-decisions.md#od-12` | customization preset counts |
| `OD-02` | `docs/planning/open-decisions.md#od-02` | plot-class dimensions and height limits |
| `OD-64` | `docs/planning/open-decisions.md#od-64` | commit GLBs or regenerate them |
| `OD-54` | `docs/planning/open-decisions.md#od-54` | accessibility, including colour-blind support |
| `OD-53` | `docs/planning/open-decisions.md#od-53` | audio direction |

## Workflow

1. **Classify the task:** art-bible text, asset specification, prototype asset (M0.3 scope, only once authorized), or
   review. Production assets belong to M2 (`docs/planning/roadmap.md#m2`).
2. **Read the rules it touches** and note each one's status. A Proposal or draft may be followed, but write
   "Proposal" or "draft" next to it and keep it replaceable.
3. **Check the open decisions.** Budgets, character designs, plot sizes and preset counts are open: stop and ask.
4. **Reuse first:** check Ecosystem Assets with the `ecosystem-assets` skill and record the result
   (`asset-pipeline.md`). Do not edit that repository from here (`PRC-003`).
5. **Make or specify** with the `stylized-game-art` method: art bible first, then production. Every M0.3 output is
   labelled "prototype" (`AST-011`).
6. **Review at gameplay size** (see Verify) and report "built, awaiting review" (`PRC-008`,
   `docs/rules/process.md#prc-008`). Never call art final, polished or production-ready.

## Review checklist

- [ ] Style matches the pillars: warm, readable, lively; not realistic, not generic (`AST-001`).
- [ ] Original: no real brand, logo, company, product, person, building or game recreated (`AST-012`).
- [ ] Source is a Blender file or deterministic generator that runs without MCP (`AST-002`, `AST-003`, `AST-013`).
- [ ] Scale, origin, naming and markers follow the guideline and are labelled as such (`AST-004`-`AST-006`).
- [ ] Triangle and texture counts compared with the Provisional budget and reported as targets (`AST-007`, `GFX-010`).
- [ ] A Lightweight-compatible version exists; higher profiles add no gameplay element (`AST-010`).
- [ ] Building pieces fit the kit and plot-local placement (`AST-009`, `PLT-008`).
- [ ] Characters use the shared skeleton and modular clothing (`AST-008`).
- [ ] Prototype label present; nothing claimed production (`AST-011`).
- [ ] No `SD-##` cited as a requirement; no invented numbers (palette values, budgets, sizes) beyond the docs.

## Verify

```sh
# every ID you cite exists (run from the game-wargamaya root)
for id in ast-001 ast-012 ast-007 d-007 od-35; do grep -rq "id=\"$id\"" docs || echo "missing: $id"; done
# names that might imitate real brands need a human check
grep -niE 'logo|brand|trademark' <your-file>
```

Visual review uses the `stylized-game-art` checklist at gameplay size. Headless Godot cannot render (verified in M0.2):
for a screenshot run `tools/godot` with a real window and `--rendering-method gl_compatibility`, wait a few frames
(`await RenderingServer.frame_post_draw`), then save `get_viewport().get_texture().get_image()` with `save_png`. Look
at the image before judging; automated checks prove an asset loads, not that it looks right.

## Related skills

- Wargamaya: `wargamaya-asset-generation` (generators, manifests), `wargamaya-characters` (rig, clothing),
  `wargamaya-world-plots` (kits on plots), `wargamaya-businesses` (business identity), `wargamaya-performance`,
  `wargamaya-validation`.
- Reusable: `stylized-game-art`, `low-poly-3d-art`, `procedural-3d-assets`, `blender-automation`, `ecosystem-assets`,
  `game-performance`.
