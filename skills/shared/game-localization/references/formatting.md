# Locale-aware formatting: numbers, money, dates

Godot's `tr()` translates text but does not format numbers, currency or dates for a locale.
`TextServer.format_number()` converts digits to a language's numeral system; whether the pinned version offers digit
grouping or currency formatting: check the class reference. Until then, use a small, tested formatter.

## Conventions (en and id)

| Item | English (`en`) | Bahasa Indonesia (`id`) |
| --- | --- | --- |
| Thousands separator | `,` (1,250,000) | `.` (1.250.000) |
| Decimal separator | `.` (2.5) | `,` (2,5) |
| Rupiah amount | project style, e.g. `Rp 1,250,000` or `IDR 1,250,000` | `Rp` prefix with `.` grouping, e.g. `Rp1.250.000` or `Rp 1.250.000` |
| Percent | `12.5%` | `12,5%` |
| Date (long) | 30 November 2026 / November 30, 2026 (pick one) | 30 November 2026 |
| Time | project style (12 h or 24 h) | 24 h; `14.30` or `14:30` (pick one) |

Choices marked "pick one" or "project style" are recorded in the project's localisation style guide; do not decide
them silently. Indonesian month names: Januari, Februari, Maret, April, Mei, Juni, Juli, Agustus, September, Oktober,
November, Desember. Day names: Senin, Selasa, Rabu, Kamis, Jumat, Sabtu, Minggu.

## Money

- Store amounts as `int` in the smallest unit the project's economy defines (for Rupiah usually whole rupiah). Never
  `float`. Arithmetic, rounding rules and limits belong to `game-economy-ledger` and the project's rules.
- Format only at display time. Parsing player input (if any) uses the same locale rules in reverse and rejects
  ambiguous input.
- Which currency the game shows, and whether it changes with locale, is a project decision. A game set in Indonesia
  might show Rupiah in both locales with only the separators changing.
- Negative amounts: pick a form (`-Rp1.000` or `Rp-1.000`, `-Rp 1,000`) and use it everywhere.
- Very large values: decide whether to abbreviate (`1,2 jt` / `1.2M`); abbreviations need translation keys for the
  suffixes.

## Typed formatter

```gdscript
class_name LocaleFormat
extends RefCounted

const GROUP: Dictionary[String, String] = {"en": ",", "id": "."}
const DECIMAL: Dictionary[String, String] = {"en": ".", "id": ","}
const CURRENCY_PREFIX: String = "Rp"        # project decision
const CURRENCY_SPACE: bool = false          # project decision: "Rp1.000" vs "Rp 1.000"

static func _lang(locale: String) -> String:
	var lang: String = locale.get_slice("_", 0)
	return lang if GROUP.has(lang) else "en"

static func integer(value: int, locale: String) -> String:
	var sep: String = GROUP[_lang(locale)]
	var digits: String = str(absi(value))
	var out: String = ""
	var count: int = 0
	for i: int in range(digits.length() - 1, -1, -1):
		out = digits[i] + out
		count += 1
		if count % 3 == 0 and i > 0:
			out = sep + out
	return ("-" + out) if value < 0 else out

static func decimal(value_hundredths: int, locale: String) -> String:
	# Fixed-point input (e.g. 1250 -> "12.50" / "12,50"); avoids float rounding in display.
	var whole: int = absi(value_hundredths) / 100
	var frac: int = absi(value_hundredths) % 100
	var minus: String = "-" if value_hundredths < 0 else ""
	return "%s%s%s%02d" % [minus, integer(whole, locale), DECIMAL[_lang(locale)], frac]

static func money(amount: int, locale: String) -> String:
	var body: String = integer(absi(amount), locale)
	var prefix: String = CURRENCY_PREFIX + (" " if CURRENCY_SPACE else "")
	return ("-" if amount < 0 else "") + prefix + body
```

Notes:

- `absi` of the minimum 64-bit integer overflows; the economy's limits should keep amounts far from it.
- `absi(value_hundredths) / 100` is intended integer division; add `@warning_ignore("integer_division")` if the
  project enables that warning.
- Locale strings may arrive as `id`, `id_ID` or the legacy `in`; normalise once at startup (see SKILL.md).

## Tests (expected outputs)

```gdscript
func run(t: TestContext) -> void:
	t.equal(LocaleFormat.integer(1250000, "en"), "1,250,000", "en grouping")
	t.equal(LocaleFormat.integer(1250000, "id"), "1.250.000", "id grouping")
	t.equal(LocaleFormat.integer(999, "id"), "999", "no separator below 1000")
	t.equal(LocaleFormat.integer(-1000, "id"), "-1.000", "negative")
	t.equal(LocaleFormat.decimal(1250, "id"), "12,50", "id decimal")
	t.equal(LocaleFormat.money(1250000, "id_ID"), "Rp1.250.000", "rupiah, no space")
	t.equal(LocaleFormat.integer(0, "en"), "0", "zero")
```

Adjust the expected strings to the project's recorded style; the test is the style guide's executable form.

## Dates and times

- Keep timestamps as integers (Unix seconds or game ticks); format at display.
- In-game calendars (game days, seasons) are game data: their names are translation keys, and their rules come from the
  project's design docs.
- Real-world dates: `Time.get_datetime_dict_from_unix_time(ts)` gives fields; build the string per locale with month
  names from translation keys (`date.month.01` ... `date.month.12`) and an order pattern key (`date.pattern.long`,
  e.g. `{day} {month} {year}`).
- Time zones: `Time` functions use UTC or the system zone depending on the call; say which one the game shows.

## Durations and counts

- "3 days left" needs plurals in English and none in Indonesian ("3 hari lagi"): use `tr_n` with a placeholder for the
  formatted number.
- Ordinals ("1st", "ke-1") need their own keys or a per-locale rule; Indonesian commonly uses the `ke-` prefix, with
  `pertama` for first; the project style guide decides.
