# Dialogue tables keyed for localisation

NPC lines are authored text selected by rules. Nothing is generated at runtime. The writing itself is design work;
do not invent lines for a real project unless asked, and mark any sample text as placeholder.

## Two files, two owners

1. **Selection table** (design data): which line key can be said, by whom, when.
2. **Translation source** (text): key to text per locale. Godot imports CSV translation files (first column `keys`,
   one column per locale) or gettext PO files; see `game-localization` for the workflow.

Example selection table (JSON; CSV works too):

```json
[
  { "key": "npc.example_baker.greet.morning.1", "speaker": "example_baker", "event": "greet",
    "conditions": { "time_of_day": "morning" }, "weight": 1, "cooldown_ticks": 0 },
  { "key": "npc.example_baker.greet.default.1", "speaker": "example_baker", "event": "greet",
    "conditions": {}, "weight": 1, "cooldown_ticks": 0 }
]
```

`weight` and `cooldown_ticks` values here are placeholders; real ones come from the designer.

Example translation CSV (placeholder text):

```csv
keys,en,id
npc.example_baker.greet.morning.1,"Good morning, {name}.","Selamat pagi, {name}."
npc.example_baker.greet.default.1,"Hello, {name}.","Halo, {name}."
```

## Key rules

- Keys are stable, lower-case, dot-separated: `npc.<speaker>.<event>.<variant>.<n>`. Never rename a shipped key without
  a migration of the table and translations; never reuse a key for a different meaning.
- One key = one complete sentence or line. Never build sentences by concatenating translated fragments; word order
  differs between languages.
- Variables use named placeholders and `String.format`: `tr(key).format({"name": player_name})`.
- Plurals use `tr_n(singular_key, plural_key, n)` (or PO plural forms); do not branch on `n == 1` in code.
- Keep speaker gender/formality variants as separate keys chosen by conditions, not string edits.

## Selection

```gdscript
# npc/dialogue_picker.gd
class_name DialoguePicker
extends RefCounted

class Line:
	var key: StringName
	var speaker: StringName
	var event: StringName
	var conditions: Dictionary[StringName, Variant] = {}
	var weight: int = 1

var _lines: Array[Line] = []

## facts: current values of the facts conditions may test (time_of_day, relationship, quest_stage...).
## Deterministic: candidates are sorted by key and drawn from the supplied RNG.
func pick(speaker: StringName, event: StringName, facts: Dictionary[StringName, Variant], rng: RandomNumberGenerator) -> StringName:
	var candidates: Array[Line] = []
	for line: Line in _lines:
		if line.speaker == speaker and line.event == event and _matches(line.conditions, facts):
			candidates.append(line)
	if candidates.is_empty():
		return &""
	candidates.sort_custom(func(a: Line, b: Line) -> bool: return String(a.key) < String(b.key))
	var total: int = 0
	for line: Line in candidates:
		total += line.weight
	var roll: int = rng.randi_range(1, total)
	for line: Line in candidates:
		roll -= line.weight
		if roll <= 0:
			return line.key
	return candidates[-1].key

func _matches(conditions: Dictionary[StringName, Variant], facts: Dictionary[StringName, Variant]) -> bool:
	for fact: StringName in conditions:
		if not facts.has(fact) or facts[fact] != conditions[fact]:
			return false
	return true
```

Prefer the most specific match: either give specific lines higher weight, or select in passes (lines with N matching
conditions first, then fewer). Pick one policy and document it.

Dialogue choice for a decorative bark can use a local RNG. Dialogue that changes state (accepting a job, a trade)
submits a command; the line itself never changes state.

## Checks to automate

- Every `key` in the selection table exists in the translation source for every shipped locale.
- Every translation key is used by at least one row (or is listed as used from code).
- Every `speaker`, `event` and condition fact is known; condition values have the right type.
- Every placeholder in a translated string exists in the source-language string (catches `{nmae}` typos).
- Each `(speaker, event)` used by the game has a fallback row with no conditions.
- Pseudo-locale run (long strings) in a real window to catch UI overflow (see `game-localization`).
