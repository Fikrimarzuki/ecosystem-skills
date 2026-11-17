---
name: game-economy-ledger
description: Model in-game money and countable resources as an auditable double-entry ledger - integer amounts in 64-bit ints (never floats), explicit source and sink accounts so nothing is minted for free, idempotent transaction ids and replay safety, atomic multi-account postings, invariant and audit checks, an exploit checklist (duplicate rewards, task farming, rollback duplication) and balancing data kept out of code. Use when adding currencies, rewards, prices, wages, trades or shops, or reviewing an economy for exploits. Not for save file mechanics (game-persistence) or network sync (game-multiplayer-networking).
---

# Game Economy Ledger

Every change to money or a countable resource is a balanced transaction between named accounts, recorded once,
applied atomically, and checkable afterwards. That makes duplication, free minting and rounding drift detectable by a
test instead of by players. This skill gives the mechanism only: prices, rewards, wages, rates and caps are balancing
data that come from the designer, never from the implementer.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Implementing accounts, postings, the ledger, audit (GDScript) | `references/ledger-implementation.md` |
| Reviewing a feature or the whole economy for exploits | `references/exploit-checklist.md` |

## Model

- **Amount:** a signed 64-bit `int` (GDScript `int`) in the currency's smallest unit (minor units such as cents, or
  whole coins if the design has no fractions). Decide the unit once per currency and write it down. Never `float`.
- **Account:** a named holder of one currency: `player:<id>:coins`, `business:<id>:coins`, plus system accounts.
- **Source account** (`system:source:<reason>`): where new money comes from (quest rewards, starting grants). It goes
  negative as it issues; its balance is the total ever issued for that reason.
- **Sink account** (`system:sink:<reason>`): where money leaves circulation (fees, upkeep, decay). It only grows.
- **Transaction:** id, tick, reason code, and two or more postings `(account, delta)` whose deltas sum to zero.
- **Invariant:** the sum of all balances of a currency, system accounts included, is always exactly zero. Money in
  circulation equals the sum of non-system balances.

Items and inventories can use the same model (one account per holder per item type), or a separate inventory ledger
with the same rules.

## Workflow

1. **Read the project's decision log and economy design.** List the currencies, sources, sinks and every number the
   feature needs. Any number not in the design is a question for the designer: stop and ask. Do not fill in
   "reasonable" values, even temporarily, in shipped data.
2. **Name the accounts and reason codes** for the feature. Every reward names its source; every fee names its sink.
   A transaction with no system account must be a transfer between holders.
3. **Derive transaction ids from the cause, not at random.** `reward:<task_id>:<player_id>:<cycle>` is idempotent: a
   retry, double click or network resend produces the same id and is applied once. A random id per attempt is not.
4. **Post atomically.** Validate every posting first (accounts exist, currency matches, sum is zero, no balance below
   its floor, no overflow guard exceeded), then apply all of them. Never apply some postings and fail on the next.
5. **Commit the cause and the payment together.** Marking a task complete and paying its reward happen in the same
   command, the same tick and the same save. A crash between them duplicates or loses money.
6. **Keep balancing data out of code.** Prices, rewards and rates live in data files (JSON, CSV or `Resource`) owned
   by the designer, validated at load (types, ranges, required keys), and referenced from code by key.
7. **Audit.** Run the invariant checks in tests, on load, and periodically in debug builds. See Verify.
8. **Review exploits** with `references/exploit-checklist.md` before merging any change that creates, moves or
   destroys value.

## Rules and pitfalls

- Integer division truncates toward zero. For percentages use `amount * numerator / denominator` with an explicit,
  documented rounding rule, and give remainders to a named account (for example the sink, or largest-remainder by
  sorted account id). Check that the multiplication cannot overflow.
- GDScript `int` overflow is not reported as an error (treat as wrapping; check against the pinned version). Guard
  every posting and balance against a technical ceiling.
- Godot's JSON parser turns every number into a `float`. Integers above 2^53 lose precision. Store amounts and ids
  that may exceed that as strings in JSON, or keep a ceiling below 2^53 and validate that parsed values are integral.
- No negative-amount trick: a "buy" with quantity -1 must be rejected by validation, not by the UI.
- Only the authority posts. Clients and UI submit commands that may result in a transaction; they never send
  postings (see `game-multiplayer-networking`).
- Balances are a cache of the journal. If you prune the journal, keep a checkpoint of balances and the applied ids
  whose cause can still recur; pruning an id whose cause is still open re-enables duplication.
- Displaying money: format from integer minor units at the UI edge (localised separators via the localisation layer);
  never parse displayed strings back into amounts.
- Never present a balance as "balanced" or "tuned"; only the designer can judge that.

## Verify

- Headless tests (`godot --headless --path <project> --script res://tests/<ledger_tests>.gd`, project's pinned binary):
  - every transaction sums to zero; unbalanced transactions are rejected;
  - posting the same id twice changes nothing and reports a duplicate;
  - a failing posting in a multi-posting transaction leaves every balance unchanged;
  - after any scripted session, sum of all balances per currency is zero;
  - rebuilding balances from the journal equals the cached balances;
  - no non-system account is below its floor;
  - save, load, audit: still zero and still equal.
- Property-style test: random sequences of valid and invalid commands from a seeded RNG, audit after each.
- Data validation test: every price, reward and rate key referenced in code exists in the data files, and no data value
  is a placeholder marked as such.

## Related skills

`game-simulation-architecture`, `game-persistence`, `game-multiplayer-networking`, `game-localization`,
`godot-typed-gdscript`.
