# Translation files, keys, dialogue tables and checks

## CSV or gettext PO

| | CSV | gettext PO |
| --- | --- | --- |
| Shape | One file, a `keys` column then one column per locale | One `.po` per locale (plus a `.pot` template) |
| Plurals | Check the pinned version's CSV importer; historically not supported | Yes (`msgid_plural`, `Plural-Forms` header) |
| Context | Check the pinned version; historically not supported | Yes (`msgctxt`) |
| Translator notes | Not imported; keep in a separate source sheet | Yes (`#.` comments) |
| Tooling | Any spreadsheet | Poedit, Weblate, Crowdin and similar; Godot can generate a POT |
| Import | Godot imports it into `.translation` files (check where they are written on the pinned version) | `.po` files are added to the translations list directly |
| Good for | Short UI strings, small teams | Dialogue, plurals, external translators |

Mixing is allowed (UI in CSV, dialogue in PO) if the project records which domain uses which.

### CSV example

```csv
keys,en,id
ui.menu.start,Start,Mulai
ui.menu.settings,Settings,Pengaturan
hud.balance,Balance: {amount},Saldo: {amount}
```

Header cells are locale codes. Keep the file UTF-8 without BOM issues; quote cells containing commas. The translations
shown are examples of format; real text comes from the project's translators.

### PO example (Indonesian)

```po
msgid ""
msgstr ""
"Language: id\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Plural-Forms: nplurals=1; plural=0;\n"

#. Shown on the inventory panel. {count} is a whole number.
msgctxt "inventory"
msgid "inv.items"
msgid_plural "inv.items.plural"
msgstr[0] "{count} barang"
```

The English file has `Plural-Forms: nplurals=2; plural=(n != 1);` and `msgstr[0]`/`msgstr[1]`. Code:
`tr_n(&"inv.items", &"inv.items.plural", n, &"inventory").format({"count": LocaleFormat.integer(n, locale)})`.

Using keys as `msgid` (rather than English source text) keeps code stable; translators then need the English file or
notes as their source. Decide once per project.

## Key naming

- Lower-case, dot-separated, by area: `ui.<screen>.<element>`, `hud.<element>`, `item.<item_id>.name`,
  `item.<item_id>.desc`, `npc.<npc_id>.<topic>.<line_nn>`, `tutorial.<step>.<line>`, `error.<code>`.
- Data-driven names come from ids: an item definition stores `display_key`, not display text.
- Never rename a key without migrating every locale in the same change; never reuse a retired key for a new meaning.

## NPC dialogue tables

Keep dialogue as data, not in scripts. A source table (spreadsheet or CSV) per character or area, with metadata
columns, exported to the translation format by a small script:

| Column | Example | Purpose |
| --- | --- | --- |
| key | `npc.<npc_id>.greeting.01` | Stable id the dialogue system looks up |
| speaker | `<npc_id>` | Tone, register and voice per speaker |
| condition | `first_meeting` | When the line is used (the game's dialogue system decides how) |
| en / id | text | One column per locale |
| placeholders | `{player_name}` | Expected placeholders, checked automatically |
| max_chars | 90 | Bubble or box limit, if the UI has one |
| notes | "teasing, friendly" | Context for translators |
| status_en / status_id | draft, needs_review, reviewed | Review state per locale |
| reviewer_id | initials, date | Who reviewed the line |

- Dialogue content, characters' personalities and conditions come from the project's design docs. Do not write lore,
  rules or new characters to fill a table.
- Lines selected at random from a pool still each get their own key.
- Gendered or formal/informal address in Indonesian or English is handled by separate keys chosen by the game, not by
  string surgery.

## Review workflow and machine translation

1. A writer adds the source line (status `draft`).
2. Translation is written by a person, or drafted by machine translation and marked `needs_review` with the tool
   noted.
3. A fluent reviewer checks meaning, tone, register, placeholders and length in context (ideally in the running game),
   then sets `reviewed` with their name and date.
4. Release builds may include only `reviewed` strings for shipped locales; anything else blocks the release or falls
   back by a documented rule. The release checklist reports the counts.

## Automated checks (headless)

Write these as a test that runs with the other headless tests (`godot-typed-gdscript`; `TestContext` is the runner
helper from its headless-testing reference):

```gdscript
func check_locales(t: TestContext, locales: PackedStringArray) -> void:
	var reference: Translation = _translation_for(locales[0])
	for key: String in reference.get_message_list():
		var expected: PackedStringArray = _placeholders(String(reference.get_message(key)))
		for locale: String in locales:
			var tr_res: Translation = _translation_for(locale)
			var text: String = String(tr_res.get_message(key))
			t.check(text != "", "%s missing in %s" % [key, locale])
			t.check(_placeholders(text) == expected, "%s placeholders differ in %s" % [key, locale])

func _placeholders(text: String) -> PackedStringArray:
	var re: RegEx = RegEx.create_from_string("\\{[a-z_]+\\}")
	var found: PackedStringArray = PackedStringArray()
	for m: RegExMatch in re.search_all(text):
		found.append(m.get_string())
	found.sort()
	return found
```

`_translation_for(locale)` loads the project's translation resource for that locale (for CSV, the imported
`.translation` file; for PO, the `.po` resource). For plural messages use `get_plural_message`. Method names and
return types of `Translation` vary slightly between versions; check them against the pinned version's class reference.

Other checks worth automating:

- Every key used in code (`tr(&"...")`, `tr_n`) and in `.tres` `display_key` fields exists in the reference locale.
- No unused keys (warn only).
- Glyph coverage: for each character in every message, `font.has_char(text.unicode_at(i))` on the UI font or one of
  its fallbacks.
- Length: messages within `max_chars` where a limit is recorded.
- Status: count `draft` / `needs_review` per locale and print it in the test output.
