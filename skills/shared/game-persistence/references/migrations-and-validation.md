# Migrations, fixtures, validation, import/export and conflicts

## Migrations

A migration takes a payload `Dictionary` at version N and returns version N+1. It is pure (no file access, no
globals, no current-time reads), deterministic and never edited after the version ships.

```gdscript
# persistence/world_migrations.gd
class_name WorldMigrations
extends RefCounted

const CURRENT_VERSION: int = 3

static func migrate(payload: Dictionary, from_version: int) -> Dictionary:
	if from_version < 1 or from_version > CURRENT_VERSION:
		return {} # caller treats {} as "unsupported version"
	var data: Dictionary = payload.duplicate(true)
	for version: int in range(from_version, CURRENT_VERSION):
		data = _step(version, data)
		if data.is_empty():
			return {}
	return data

## Migrates `data` from `version` to `version + 1`. Add one branch per new version.
static func _step(version: int, data: Dictionary) -> Dictionary:
	match version:
		1:
			return _v1_to_v2(data)
		2:
			return _v2_to_v3(data)
	push_error("no migration from version %d" % version)
	return {}

static func _v1_to_v2(data: Dictionary) -> Dictionary:
	# Example: v2 renamed "gold" to "coins" and stores amounts as strings.
	if data.has("gold"):
		data["coins"] = str(int(data["gold"]))
		data.erase("gold")
	return data

static func _v2_to_v3(data: Dictionary) -> Dictionary:
	# Example: v3 added a per-entity "owner_id"; old entities have no owner.
	for entity: Variant in data.get("entities", []):
		if entity is Dictionary and not (entity as Dictionary).has("owner_id"):
			(entity as Dictionary)["owner_id"] = 0
	return data
```

Rules:

- Defaults added by a migration are decisions too: if the right default for old saves is not obvious, ask.
- Never delete player data in a migration without a recorded decision; move it to an `"archived"` key instead.
- A save with `schema_version > CURRENT_VERSION` is refused, left untouched, and reported ("made by a newer
  version").
- Migrate, then validate. Validation only knows the current schema.

## Fixture saves

Keep one real save per released schema version per domain, produced by that release (not hand-written later):
`tests/fixtures/saves/world/v1.save`, `v2.save`, ... Add the new fixture in the same change that bumps the version.
Test: every fixture decodes, migrates, validates, and produces expected spot values (a known balance, entity count).
Also keep hostile fixtures: truncated, bad checksum, wrong types, huge arrays, dangling ids.

## Validating loaded data

Treat a save like network input. Validate into typed state; reject the whole load on any error.

```gdscript
# persistence/read.gd
class_name Read
extends RefCounted

## JSON numbers arrive as float. Accept only integral values in range.
static func int_in(data: Dictionary, key: String, lo: int, hi: int, errors: PackedStringArray) -> int:
	var value: Variant = data.get(key)
	if not (value is float or value is int) or float(value) != floorf(float(value)):
		errors.append("%s: not an integer" % key)
		return lo
	var n: int = int(value)
	if n < lo or n > hi:
		errors.append("%s: %d out of range" % [key, n])
		return lo
	return n

## 64-bit values stored as decimal strings.
static func int64_string(data: Dictionary, key: String, errors: PackedStringArray) -> int:
	var value: Variant = data.get(key)
	if not value is String or not (value as String).is_valid_int():
		errors.append("%s: not an integer string" % key)
		return 0
	return (value as String).to_int()

static func enum_in(data: Dictionary, key: String, allowed: PackedStringArray, errors: PackedStringArray) -> StringName:
	var value: Variant = data.get(key)
	if not value is String or not allowed.has(value):
		errors.append("%s: unknown value" % key)
		return &""
	return StringName(value)
```

Check after reading every field:

- References: every id points to an existing record of the right kind; no duplicate ids; `next_entity_id` greater
  than every id.
- Sizes: arrays and strings under limits so a crafted file cannot exhaust memory.
- Invariants: ledger audit (sum zero, floors, journal matches cache), positions inside the world, timers non-negative.
- Strings shown in UI (names) are length-limited and treated as plain text (no BBCode unless escaped).
- Unknown keys: decide once per domain whether to drop or preserve them, and test that choice.

Check `String.is_valid_int` and `to_int` limits against the pinned version for values near the 64-bit range.

## Import and export

- Export: the envelope files for the chosen domains (profile and/or a world), never device preferences by default,
  bundled with a small manifest (format id, domains, app version). Desktop: write to a user-chosen path. Web:
  `JavaScriptBridge.download_buffer`.
- Import: decode, migrate and validate fully in memory first; show what will change (profile name, revision, date);
  import into a new slot or after making a backup of the current data; never overwrite on a single click.
- Never import with object decoding (`bytes_to_var_with_objects`, `ResourceLoader`); an imported file is untrusted.

## Conflict detection

Inputs: the local copy (revision `L`, checksum) and an incoming copy (revision `R`, based on `B`, checksum), both for
the same profile or world id.

| Situation | Meaning | Action |
| --- | --- | --- |
| Same revision, same checksum | Identical | Nothing to do |
| `B == L` | Incoming continues from local | Accept incoming (fast-forward) |
| Incoming revision below local, and local continues from it | Incoming is older | Keep local; tell the player |
| Anything else (same revision with different checksum, or neither continues from the other) | Divergent histories | Conflict: show both (date, revision, summary), let the player choose, keep the other as a backup |

Tracking only `based_on_revision` detects direct continuation; for multi-step history, also record a short list of
previous `(revision, checksum)` pairs. Never auto-merge worlds or ledgers. A device id (random, created once, kept in
device preferences) in the header helps explain conflicts to the player ("saved on another device").

## Multiplayer note

The host saves the world; each player saves only their own profile. What a player may carry out of someone else's
world is a project decision; whatever it is, the transaction ids that grant it must be idempotent across hosts (see
`game-economy-ledger` and `game-multiplayer-networking`).
