# Typed GDScript patterns (Godot 4.7)

All examples pass with `untyped_declaration=2`. Indentation is tabs, as Godot writes it.

## Declarations

```gdscript
const MAX_SLOTS: int = 12
var speed: float = 4.5
var label_text: String = ""
var owner_id: StringName = &""
var inferred := 3                    # typed as int; allowed unless inferred_declaration is an error
@export var tint: Color = Color.WHITE
@onready var score_label: Label = %ScoreLabel

signal balance_changed(account_id: StringName, old_amount: int, new_amount: int)

func apply(amount: int) -> void:
	pass

func total() -> int:
	return 0
```

## Typed collections

```gdscript
var items: Array[ItemDef] = []
var ids: PackedStringArray = PackedStringArray()
var prices: Dictionary[StringName, int] = {}        # typed dictionaries: Godot 4.4+
var by_owner: Dictionary[StringName, Array] = {}    # nested element types are not checked; wrap in a class instead

for item: ItemDef in items:
	prices[item.id] = item.base_price
```

- A typed array rejects wrong element types at runtime; a function parameter typed `Array[ItemDef]` rejects an untyped
  `Array` argument, so build typed arrays from the start.
- Indexing a typed dictionary returns the value type. `get()` and engine APIs may still return `Variant`; cast
  explicitly (`var n: int = d.get(key, 0) as int`) and check the pinned version's behaviour.
- When a collection's element needs more than one type parameter, make a small `RefCounted` class instead of nesting
  untyped containers.

## Typed lambdas and callables

```gdscript
var cheaper_first: Callable = func(a: ItemDef, b: ItemDef) -> bool:
	return a.base_price < b.base_price
items.sort_custom(cheaper_first)

var affordable: Array[ItemDef] = items.filter(
	func(it: ItemDef) -> bool: return it.base_price <= budget)
```

`Callable` itself carries no parameter types, so type every lambda parameter and return. Whether `filter()` keeps the
array's element type is version-dependent; if assignment to `Array[ItemDef]` fails, build the result with a loop.

## Casts and Variant boundaries

```gdscript
var body: CharacterBody3D = node as CharacterBody3D      # null if the cast fails
if body == null:
	push_error("expected CharacterBody3D at %s" % node.get_path())
	return

var parsed: Variant = JSON.parse_string(text)
if typeof(parsed) != TYPE_DICTIONARY:
	return
var data: Dictionary = parsed as Dictionary
var version: int = int(data.get("version", 0))
```

Convert external data (JSON, save files, network messages) into typed objects at the boundary and validate it there.
Never pass a raw `Dictionary` through game logic.

## Resource definitions

```gdscript
class_name ItemDef
extends Resource

@export var id: StringName = &""
@export var display_key: String = ""          # translation key, not display text
@export var base_price: int = 0               # money as integers; see game-economy-ledger
@export var tags: PackedStringArray = PackedStringArray()
```

- One `class_name` per file; the file name matches it in snake_case (`item_def.gd`).
- Definitions are read-only at runtime (they are cached and shared). Runtime state lives elsewhere and refers to the
  definition by `id`.
- Values in `.tres` files come from the project's design documents or decision log. Do not invent them.

## Runtime state and services

```gdscript
class_name Inventory
extends RefCounted

signal changed(item_id: StringName, count: int)

var _counts: Dictionary[StringName, int] = {}

func add(item_id: StringName, count: int) -> void:
	assert(count > 0)
	var current: int = _counts.get(item_id, 0) as int
	_counts[item_id] = current + count
	changed.emit(item_id, _counts[item_id])

func count_of(item_id: StringName) -> int:
	return _counts.get(item_id, 0) as int
```

An autoload is a thin wrapper:

```gdscript
# src/autoload/game_services.gd, registered as autoload "Services"
extends Node

var inventory: Inventory = Inventory.new()
```

Nodes connect to `Services.inventory.changed` and call `Services.inventory.add(...)`. Tests construct `Inventory.new()`
directly. Do not give the autoload script `class_name Services`.

Use signals for "something happened" notifications from state to views. Do not let views write state fields directly;
go through methods that validate. Whether the project uses commands, a fixed tick or events is a
`game-simulation-architecture` decision.

## Overrides and inheritance (4.7)

```gdscript
class_name Shape2DDef
extends Resource

func area() -> float:
	return 0.0
```

```gdscript
class_name CircleDef
extends Shape2DDef

@export var radius: float = 1.0

func area() -> float:          # inherits the float return; every path must return
	if radius <= 0.0:
		return 0.0
	return PI * radius * radius
```

Since 4.7 (verified) an override inherits the parent's typed return, so a missing `return` on one branch is an error.

## Packed-array properties with setters (4.7)

```gdscript
var cells: PackedInt32Array = PackedInt32Array():
	set(value):
		cells = value
		_rebuild()

func mark(i: int) -> void:
	var copy: PackedInt32Array = cells
	copy[i] = 1
	cells = copy               # assigning the whole array calls the setter
```

Since 4.7 (verified) `cells[i] = 1` alone no longer calls the setter.

## Common warnings and fixes

| Warning | Typical cause | Fix |
| --- | --- | --- |
| `UNTYPED_DECLARATION` | `var x = 1`, `func f(a):`, missing `-> void` | Add the type |
| `UNSAFE_METHOD_ACCESS` | calling a method on a `Variant` or base type | Cast to the concrete type first |
| `UNSAFE_PROPERTY_ACCESS` | `node.some_field` on `Node` | `as` cast or a typed `@onready` reference |
| `UNSAFE_CALL_ARGUMENT` | passing `Variant` where `int` is expected | Cast or convert (`int(v)`) at the boundary |
| `INTEGER_DIVISION` | `a / b` on ints | `float(a) / b` for a fraction; `@warning_ignore("integer_division")` when truncation is intended |
| `RETURN_VALUE_DISCARDED` (if enabled) | ignoring `connect()` or `Error` results | Check the returned `Error` (`var err: Error = ...`) |

Warning names change between versions; check the pinned version's Project Settings > Debug > GDScript list.
