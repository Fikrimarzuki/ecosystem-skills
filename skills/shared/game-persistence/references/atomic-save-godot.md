# Envelope, atomic write and load with fallback (Godot 4.7, typed GDScript)

A sketch to adapt. Test it on every export target, including web, before trusting it.

## File layout

Line 1 is a one-line JSON header; everything after the first newline is the payload text. The checksum covers the
exact payload text, so it does not depend on re-serialising parsed data (JSON parsing turns ints into floats, and
re-stringifying would not reproduce the same bytes).

```text
{"app_version":"0.3.0","based_on_revision":41,"domain":"world","format":"example-save","payload_sha256":"9f...","revision":42,"saved_at_unix":1764460800,"schema_version":3}
{"entities":[...],"ledger":{...},"tick":"184220"}
```

The checksum detects truncation and corruption. It does not stop tampering: anyone can recompute it.

## Encode and decode

```gdscript
# persistence/save_codec.gd
class_name SaveCodec
extends RefCounted

const FORMAT_ID: String = "example-save" # set per project
const MAX_BYTES: int = 8 * 1024 * 1024 # technical guard; size it from real saves

class Decoded:
	var error: StringName = &"" # empty = ok
	var schema_version: int = 0
	var revision: int = 0
	var based_on_revision: int = 0
	var payload: Dictionary = {}

static func encode(domain: String, schema_version: int, revision: int, based_on: int, payload: Dictionary) -> String:
	var body: String = JSON.stringify(payload, "", true, true)
	var header: Dictionary = {
		"format": FORMAT_ID,
		"domain": domain,
		"schema_version": schema_version,
		"revision": revision,
		"based_on_revision": based_on,
		"app_version": str(ProjectSettings.get_setting("application/config/version", "")),
		"saved_at_unix": int(Time.get_unix_time_from_system()),
		"payload_sha256": body.sha256_text(),
	}
	return JSON.stringify(header, "", true) + "\n" + body

static func decode(text: String, expected_domain: String) -> Decoded:
	var out: Decoded = Decoded.new()
	var split_at: int = text.find("\n")
	if split_at <= 0:
		out.error = &"no_header"
		return out
	var header_json: JSON = JSON.new()
	if header_json.parse(text.substr(0, split_at)) != OK or not header_json.data is Dictionary:
		out.error = &"bad_header"
		return out
	var header: Dictionary = header_json.data
	var body: String = text.substr(split_at + 1)
	# str() first: comparing values of different Variant types with == can raise an error.
	if str(header.get("format", "")) != FORMAT_ID or str(header.get("domain", "")) != expected_domain:
		out.error = &"wrong_file"
		return out
	if str(header.get("payload_sha256", "")) != body.sha256_text():
		out.error = &"checksum_mismatch"
		return out
	for key: String in ["schema_version", "revision", "based_on_revision"]:
		var value: Variant = header.get(key)
		if not (value is float or value is int) or float(value) != floorf(float(value)) or float(value) < 0.0:
			out.error = &"bad_header_number"
			return out
	out.schema_version = int(header["schema_version"])
	out.revision = int(header["revision"])
	out.based_on_revision = int(header["based_on_revision"])
	var body_json: JSON = JSON.new()
	if body_json.parse(body) != OK or not body_json.data is Dictionary:
		out.error = &"bad_payload"
		return out
	out.payload = body_json.data
	return out
```

`decode` only proves the file is intact and of the right kind. Migration and validation come next
(`migrations-and-validation.md`).

## Atomic write

```gdscript
# persistence/save_files.gd
class_name SaveFiles
extends RefCounted

static func write_atomic(path: String, text: String) -> Error:
	var tmp_path: String = path + ".tmp"
	var bak_path: String = path + ".bak"
	var file: FileAccess = FileAccess.open(tmp_path, FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()
	file.store_string(text)
	file.flush()
	var write_error: Error = file.get_error()
	file.close()
	if write_error != OK:
		return write_error
	if FileAccess.get_file_as_string(tmp_path) != text:
		return ERR_FILE_CORRUPT
	if FileAccess.file_exists(path):
		if FileAccess.file_exists(bak_path):
			var remove_error: Error = DirAccess.remove_absolute(bak_path)
			if remove_error != OK:
				return remove_error
		var keep_error: Error = DirAccess.rename_absolute(path, bak_path)
		if keep_error != OK:
			return keep_error
	return DirAccess.rename_absolute(tmp_path, path)
```

Between the two renames there is a moment with no current file; the loader below handles it. Never rename onto an
existing file: replacement semantics differ by platform.

## Load with fallback

```gdscript
# in SaveFiles
static func read_limited(path: String) -> String:
	if not FileAccess.file_exists(path):
		return ""
	var file: FileAccess = FileAccess.open(path, FileAccess.READ)
	if file == null or file.get_length() > SaveCodec.MAX_BYTES:
		return ""
	return file.get_as_text()

## Returns the newest intact copy among current, temp and backup. `used_path` reports which.
static func load_newest(path: String, domain: String) -> Dictionary:
	var best: SaveCodec.Decoded = null
	var best_path: String = ""
	for candidate: String in [path, path + ".tmp", path + ".bak"]:
		var text: String = read_limited(candidate)
		if text.is_empty():
			continue
		var decoded: SaveCodec.Decoded = SaveCodec.decode(text, domain)
		if decoded.error != &"":
			push_warning("save copy rejected: %s (%s)" % [candidate, decoded.error])
			if candidate == path:
				quarantine(path)
			continue
		if best == null or decoded.revision > best.revision:
			best = decoded
			best_path = candidate
	return {"decoded": best, "used_path": best_path}

static func quarantine(path: String) -> void:
	var target: String = "%s.corrupt-%d" % [path, int(Time.get_unix_time_from_system())]
	DirAccess.rename_absolute(path, target)
```

- A valid `.tmp` with a higher revision is a finished write whose final rename did not happen: use it.
- If nothing is valid, start from defaults only for device preferences. For profile and world, tell the player and
  offer the quarantined files for export; never silently start over.
- After loading from `.tmp` or `.bak`, the next normal save repairs the set.
- Quarantined files accumulate; cap how many are kept.

## Revisions

Each successful save of a domain writes `revision = previous + 1` and `based_on_revision = previous`. Keep the last
loaded revision in memory; if the file on disk has a higher revision when you are about to save (another process or
an import changed it), stop and treat it as a conflict (see `migrations-and-validation.md`).

## Tests to write

Simulate each crash point by creating the files by hand in a test folder under `user://`: only `.tmp`; current plus
`.tmp` (newer and older); only `.bak`; corrupt current plus valid `.bak`; empty file; file over `MAX_BYTES`; header
from another domain. Assert which copy loads and that nothing valid is deleted.
