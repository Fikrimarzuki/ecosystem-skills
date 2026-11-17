---
name: game-persistence
description: Save and load game data safely in Godot 4.7 - separate save domains (personal profile, world, device preferences), versioned schemas with migrations tested on fixture saves from every version, atomic writes (temp file, flush, rename, keep previous), checksums, validation of everything loaded, import/export, revision-based conflict detection, JSON vs var_to_bytes trade-offs and web IndexedDB caveats. Use when designing a save format, writing save/load code, adding a saved field, or debugging lost or corrupt saves. Not for ledger rules (game-economy-ledger) or live network sync (game-multiplayer-networking).
---

# Game Persistence

A save system must survive crashes mid-write, old versions, hand-edited or truncated files, two copies of the same
profile, and browsers that drop storage. Do it with separate domains, a versioned envelope, atomic writes with a kept
previous copy, migrations proven against real old files, and full validation on load. What is saved, and what
happens on conflict, are project decisions; read them first.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Envelope format, atomic write, load with fallback, checksums (GDScript) | `references/atomic-save-godot.md` |
| Migrations, fixture saves, validating loaded data, import/export, conflicts | `references/migrations-and-validation.md` |

## Save domains

| Domain | Contains | Owner | Synced or exported | Lost if corrupt |
| --- | --- | --- | --- | --- |
| Profile | Player identity id, name, progression and items that belong to the player | The player | Exported; may travel between devices | Player progress: protect hardest |
| World | Authoritative world state (entities, ledger, clock, RNG state) | The world owner (single player: the player; multiplayer: the host) | Exported per world | That world only |
| Device preferences | Graphics, audio, input bindings, window, accessibility, local device id | The device | Never synced; excluded from exports by default | Defaults are fine |

One file (or file set) per domain, each with its own schema version and revision. A corrupt preferences file must
never cost progress, and an exported profile must never carry another device's settings.

## Workflow

1. **Read the project's decisions** on what persists, slots, cloud or sharing, and conflict policy. If missing, ask.
2. **Assign every saved field to a domain** and list it in a schema document per domain (name, type, range, default,
   since version).
3. **Use an envelope**: header (format id, domain, schema version, revision, app version, payload checksum, saved-at)
   and payload. See `references/atomic-save-godot.md`.
4. **Write atomically**: write a temp file, flush, close, read back and verify, move the current file to `.bak`, rename
   temp to current. Never write the live file in place.
5. **Load defensively**: try current, then a verified temp (an interrupted rename), then `.bak`. Report which copy
   was used. Move unreadable files aside (`.corrupt-<unix time>`) instead of deleting them.
6. **Validate everything loaded**: types, ranges, enums, id references, collection sizes, string lengths, and
   cross-record invariants (ledger audit). Build state through the same constructors the game uses. Reject or fall
   back; never half-load.
7. **Version and migrate**: `schema_version` increments on every saved-shape change. Migrations are pure functions
   `v(n) -> v(n+1)` on dictionaries, applied in order, never edited after release. Keep a fixture save for every
   released version and test that each loads into the current version.
8. **Refuse the future**: a file with a newer schema than the build supports is not loaded and not overwritten.
9. **Detect conflicts with revisions**: each save increments `revision` and records the revision it was based on;
   on import or sync, a divergent history is a conflict to show the player, not something to merge silently.
10. **Save at the right moments**: at meaningful checkpoints, on quit (`NOTIFICATION_WM_CLOSE_REQUEST` with
    `get_tree().set_auto_accept_quit(false)` on desktop), on application pause or focus loss on mobile and web. Which
    notification fires on each platform is something to verify per export.

## Godot specifics

- `user://` is the per-user data folder. On desktop it lives under the OS app-data directory; it is not inside the
  project, and an editor in self-contained mode still uses the OS location for a project's `user://`.
- `FileAccess.open()` returns `null` on failure; read `FileAccess.get_open_error()`. After writing, check
  `file.get_error()`.
- `FileAccess.flush()` pushes Godot's buffer to the operating system. It is not documented as a guaranteed disk sync;
  a power cut can still lose the newest file, which is why `.bak` exists.
- `DirAccess.rename_absolute(from, to)` and `DirAccess.remove_absolute(path)` return an `Error`. Whether rename onto an
  existing file replaces it differs by platform; the protocol above never renames onto an existing file.
- JSON (`JSON.stringify`, `JSON.parse`): readable, diffable, safe to parse. Every number comes back as `float`; ints
  above 2^53 lose precision, so write such values as strings, and convert floats back to `int` with an integral check.
- `var_to_bytes` / `bytes_to_var`: compact binary Variant encoding; does not encode or decode objects. Never use
  `bytes_to_var_with_objects`, `FileAccess.get_var(true)` or `ResourceLoader` on files a player can supply or edit:
  objects can carry scripts, which means code execution from a save file.
- Do not save `Resource` files (`.tres`/`.res`) as player saves for the same reason.
- `FileAccess.open_encrypted_with_pass` is obfuscation: the key ships with the game.

## Web

- On web, `user://` is backed by IndexedDB. It is not persistent in private browsing, and browsers may evict site
  storage under pressure (browser policy, not testable from Godot).
- Writes reach IndexedDB through Emscripten's file system sync; whether a save made just before the tab closes is
  persisted is unverified for 4.7. Save early, and test reload right after save in the real export.
- The tab pauses when hidden; do not rely on running code after the player switches away.
- Offer export: download the save with `JavaScriptBridge.download_buffer(bytes, file_name, mime)`. Import on web needs
  a browser file picker; check the options in the pinned version before designing the flow.

## Verify

- Headless tests (`godot --headless --path <project> --script res://tests/<save_tests>.gd`):
  - round trip: state hash before save equals after load, for every domain;
  - every fixture `tests/fixtures/saves/<domain>/v<N>.*` migrates and validates;
  - truncated file, flipped byte, wrong checksum, wrong domain, newer schema, missing fields, wrong types,
    huge collections, unknown ids: each is rejected with a clear code and falls back correctly;
  - interrupted write simulations (temp only, bak only, temp plus bak) load the newest valid copy.
- Manual on each export target, including web: save, quit or close tab, relaunch, load.
- `grep -rn "bytes_to_var_with_objects\|get_var(true" <src>` prints nothing.

## Related skills

`game-simulation-architecture`, `game-economy-ledger`, `game-multiplayer-networking`, `game-cross-platform`,
`game-export-release`, `godot-typed-gdscript`.
