---
name: game-localization
description: Localise a Godot 4.7 game into two (or more) locales such as English and Bahasa Indonesia - TranslationServer, CSV vs gettext PO, stable tr() keys, plurals with tr_n, UI string expansion, fonts and glyph coverage, locale-aware number, date and currency formatting (Rupiah "Rp", "." thousands; money stored as integers), NPC dialogue tables, pseudo-localisation and translation review. Use when adding or changing player-facing text, a locale, fonts or formatted numbers. Not for economy rules (game-economy-ledger) or UI layout in general (godot-ui-control).
---

# Game Localization

Every player-facing string goes through a translation key, every number and amount through a locale-aware formatter,
and every locale is checked in the running UI. The examples use English (`en`) and Bahasa Indonesia (`id`); the same
approach works for any pair. Machine translation may produce drafts, never shipped text without human review.

## Read only what the task needs

| Task | Read |
| --- | --- |
| CSV or PO files, key naming, plurals, dialogue tables, review status, automated checks | `references/translation-files.md` |
| Numbers, currency (Rupiah), dates, times, percentages; a typed formatter | `references/formatting.md` |

## Workflow

1. **Read the project's locale decisions**: which locales ship, the default and fallback locale, tone and register
   (for Indonesian, formal "Anda" or informal "kamu", possibly per character), currency display style. If something
   is undecided, ask the owner; do not decide tone, names or terminology yourself.
2. **Choose the file format once** (`references/translation-files.md`): CSV for short UI strings, gettext PO when you
   need plurals, context and translator comments (dialogue usually does). Register files in Project Settings >
   Localization > Translations (`internationalization/locale/translations`).
3. **Use stable keys**, never English text as the key in code: `tr(&"ui.shop.buy")`. Keys describe meaning and
   location; English text can change without breaking other locales.
4. **Interpolate with named placeholders** so translators can reorder:

   ```gdscript
   label.text = tr(&"hud.balance").format({"amount": LocaleFormat.money(balance, locale)})
   # en: "Balance: {amount}"   id: "Saldo: {amount}"
   ```

   Never build sentences by concatenating translated fragments.
5. **Plurals** with `tr_n(&"inv.items", &"inv.items.plural", count)` and PO plural forms. English has two forms;
   Indonesian normally uses one form for all counts (`Plural-Forms: nplurals=1; plural=0;`). Still call `tr_n` so
   each locale applies its own rule.
6. **Format numbers, money and dates per locale** (`references/formatting.md`). Store money as integers in the smallest
   unit the project's economy uses; format only for display.
7. **Make UI tolerate expansion**: containers instead of fixed sizes, `autowrap_mode`, `text_overrun_behavior` only as
   a last resort, and no text baked into images. Check the longest locale at the smallest supported resolution.
8. **Fonts**: pick fonts whose licence allows embedding (record it), covering every character used by every locale
   plus pseudo-localisation accents. Add fallback fonts in the theme. Test with an automated glyph check.
9. **Switch locale at runtime** with `TranslationServer.set_locale("id")`, persist the choice in settings, and refresh
   text set from code on `NOTIFICATION_TRANSLATION_CHANGED`. Controls whose `text` is a key auto-translate (see
   `auto_translate_mode`).
10. **Check with pseudo-localisation**, then review in both real locales, then verify.

## Locale selection

```gdscript
func initial_locale(saved: String) -> String:
	if saved != "":
		return saved
	var lang: String = OS.get_locale_language()      # "en", "id", ...
	if lang == "in":                                  # legacy code for Indonesian on some systems
		lang = "id"
	return lang if lang in ["en", "id"] else "en"
```

Set `internationalization/locale/fallback` to the project's fallback locale. Supported locales and the fallback come
from the project's decisions; `["en", "id"]` above is an example.

## Rules and pitfalls

- No player-facing string literal in scripts or scenes except keys. Debug logs may stay in English.
- One key, one meaning. "Open" (verb, a door) and "Open" (adjective, a shop) are two keys or two contexts.
- Give translators context: where the string appears, who speaks, maximum length, what each placeholder holds.
- Placeholders must survive translation exactly; an automated check compares them across locales.
- Names of NPCs, places and items: whether they are translated, kept or adapted is a project decision.
- Do not assume Indonesian strings are shorter or longer for a given string; test real text and pseudo-localised
  expansion.
- Do not use `str(float)` or `"%.2f"` for amounts shown to players; use the formatter.
- Fonts with large coverage (for example CJK) are big; this matters for web download size (`game-performance`).
- Right-to-left scripts are out of scope until a project adds such a locale; pseudo-localisation `fake_bidi` can still
  reveal layout assumptions.
- Never ship machine-translated text marked as reviewed. Track a status per string (draft, needs review, reviewed) and
  who reviewed it.

## Pseudo-localisation

Godot has built-in pseudo-localisation (`internationalization/pseudolocalization/*`: `use_pseudolocalization`,
`replace_with_accents`, `double_vowels`, `expansion_ratio`, `prefix`, `suffix`, `skip_placeholders`, `fake_bidi`; check
names on the pinned version). It can also be toggled at runtime through `TranslationServer`. Use it to find:

- hard-coded strings (they appear without the accents and brackets);
- clipped or overflowing text (with an expansion ratio set);
- missing glyphs (accented characters render as boxes);
- broken placeholders (`skip_placeholders` should keep `{amount}` intact).

## Verify

- Headless test: every key exists in every shipped locale, no value is empty, placeholders match per key, plural
  entries exist where `tr_n` is used (`references/translation-files.md`).
- Headless test: the formatter outputs for fixed inputs match expected strings in each locale
  (`references/formatting.md`).
- Glyph test: every character in every translation is covered by the UI font or its fallbacks (`Font.has_char`).
- Grep scenes and scripts for player-facing literals (for example `text = "` in `.tscn` files that is not a key).
- Visual check: pseudo-localised and each real locale at the smallest supported resolution, with screenshots from a
  real window (headless cannot render).
- Report which strings are still draft or unreviewed.

## Related skills

- `godot-typed-gdscript` (headless tests), `game-economy-ledger` (integer money), `npc-behaviour` (dialogue triggers),
  `game-cross-platform` (system locale, virtual keyboards), `game-performance` (font size on web),
  `game-export-release` (store text per locale).
- Community `godot-ui-control`: optional background only, not vetted for this repository.
