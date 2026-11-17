# Ledger implementation (Godot 4.7, typed GDScript)

Plain `RefCounted` classes inside the authoritative core (see `game-simulation-architecture`). No nodes, no floats.

## Types

```gdscript
# economy/posting.gd
class_name Posting
extends RefCounted

var account: StringName
var delta: int

func _init(p_account: StringName, p_delta: int) -> void:
	account = p_account
	delta = p_delta
```

```gdscript
# economy/ledger_transaction.gd
class_name LedgerTransaction
extends RefCounted

var id: String
var tick: int
var reason: StringName
var postings: Array[Posting] = []
```

Accounts hold one currency each; put the currency in the account name (`player:7:coins`). A trade of two currencies
is two transactions in one command, each balanced, validated together before either is posted.

## Ledger

```gdscript
# economy/ledger.gd
class_name Ledger
extends RefCounted

enum Kind { HOLDER, SOURCE, SINK }

## Technical overflow and JSON-precision guard (2^53 - 1). Not a design number.
const MAX_ABS: int = 9007199254740991

var balances: Dictionary[StringName, int] = {}
var kinds: Dictionary[StringName, int] = {} # account -> Kind value
var floors: Dictionary[StringName, int] = {} # lowest allowed balance for holders; default 0
var applied_ids: Dictionary[String, int] = {} # id -> tick applied
var journal: Array[LedgerTransaction] = []

## Returns false if the account already exists (never silently reset a balance).
func open_account(account: StringName, kind: Kind, floor_value: int = 0) -> bool:
	if kinds.has(account):
		return false
	kinds[account] = kind
	balances[account] = 0
	floors[account] = floor_value
	return true

## Returns &"ok", &"duplicate" (already applied: treat as success) or a rejection code.
func post(tx: LedgerTransaction) -> StringName:
	if applied_ids.has(tx.id):
		return &"duplicate"
	var reason: StringName = validate(tx)
	if reason != &"":
		return reason
	for p: Posting in tx.postings:
		balances[p.account] += p.delta
	applied_ids[tx.id] = tx.tick
	journal.append(tx)
	return &"ok"

func validate(tx: LedgerTransaction) -> StringName:
	if tx.id.is_empty():
		return &"missing_id"
	if tx.postings.size() < 2:
		return &"too_few_postings"
	var sum: int = 0
	var after: Dictionary[StringName, int] = {}
	for p: Posting in tx.postings:
		if not kinds.has(p.account):
			return &"unknown_account"
		if p.delta == 0 or absi(p.delta) > MAX_ABS:
			return &"bad_amount"
		var current: int = after.get(p.account, balances[p.account])
		var next: int = current + p.delta
		if absi(next) > MAX_ABS:
			return &"overflow_guard"
		match kinds[p.account]:
			Kind.HOLDER:
				if next < floors[p.account]:
					return &"insufficient_funds"
			Kind.SOURCE:
				if p.delta > 0:
					return &"source_cannot_receive"
			Kind.SINK:
				if p.delta < 0:
					return &"sink_cannot_pay"
		after[p.account] = next
		sum += p.delta
	if sum != 0:
		return &"unbalanced"
	return &""
```

Whether a source may receive (refunds) or a sink may pay out is a design rule; the strict version above is a safe
default to relax only on a recorded decision.

## Building transactions from causes

```gdscript
# economy/economy_ops.gd
class_name EconomyOps
extends RefCounted

## The amount comes from balancing data, looked up by key; never a literal here.
static func task_reward(task_id: int, player_id: int, cycle: int, tick: int, amount: int) -> LedgerTransaction:
	var tx: LedgerTransaction = LedgerTransaction.new()
	tx.id = "reward:%d:%d:%d" % [task_id, player_id, cycle]
	tx.tick = tick
	tx.reason = &"task_reward"
	tx.postings.append(Posting.new(&"system:source:task_reward:coins", -amount))
	tx.postings.append(Posting.new(StringName("player:%d:coins" % player_id), amount))
	return tx
```

The command that completes the task validates the task state, builds the transaction, validates it, and only then
marks the task complete and posts, all within one `apply`. If `validate` fails, neither happens.

## Splitting with remainders

```gdscript
# in EconomyOps
## Splits `amount` by integer weights; remainder units go to the largest fractional parts,
## ties broken by index order (callers sort by account id first). Weights come from data.
@warning_ignore("integer_division")
static func split(amount: int, weights: PackedInt64Array) -> PackedInt64Array:
	var total_weight: int = 0
	for w: int in weights:
		total_weight += w
	var shares: PackedInt64Array = PackedInt64Array()
	var remainders: Array[Vector2i] = [] # (remainder, index); fine while values fit 32 bits
	var given: int = 0
	for i: int in weights.size():
		var numerator: int = amount * weights[i] # check overflow bounds for your ranges
		shares.append(numerator / total_weight)
		given += shares[i]
		remainders.append(Vector2i(numerator % total_weight, i))
	remainders.sort_custom(func(a: Vector2i, b: Vector2i) -> bool:
		return a.x > b.x or (a.x == b.x and a.y < b.y))
	for k: int in amount - given:
		shares[remainders[k].y] += 1
	return shares
```

Test: the shares always sum to `amount`, for many random inputs. For large weights, store remainders in a typed array
of pairs of `int` instead of `Vector2i` (32-bit components).

## Audit

```gdscript
# in Ledger
func audit() -> PackedStringArray:
	var problems: PackedStringArray = PackedStringArray()
	var total: int = 0
	for account: StringName in balances:
		total += balances[account]
		if kinds[account] == Kind.HOLDER and balances[account] < floors[account]:
			problems.append("below floor: %s" % account)
	if total != 0:
		problems.append("sum of balances is %d, expected 0" % total)
	var rebuilt: Dictionary[StringName, int] = {}
	for tx: LedgerTransaction in journal:
		var tx_sum: int = 0
		for p: Posting in tx.postings:
			rebuilt[p.account] = rebuilt.get(p.account, 0) + p.delta
			tx_sum += p.delta
		if tx_sum != 0:
			problems.append("unbalanced transaction %s" % tx.id)
	for account: StringName in balances:
		if rebuilt.get(account, 0) != balances[account]:
			problems.append("cache differs from journal: %s" % account)
	return problems
```

With a checkpoint, start `rebuilt` from the checkpoint balances instead of empty. Use one ledger per currency, or group
the sum check by currency suffix.

## Saving

Save balances (or a checkpoint), the journal tail, `applied_ids` and account kinds in the same atomic save as the rest
of the world state (see `game-persistence`). In JSON, write amounts as strings if they may exceed 2^53, and on load
run `audit()` before the world becomes playable; a failed audit is a load failure, not a warning.
