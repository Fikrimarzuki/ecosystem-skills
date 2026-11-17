# Admission, reconnection and transaction sync

Session size, grace periods, what a player keeps after leaving, and whether late joiners are allowed are project
decisions. Values in examples are placeholders.

## Admission decision (host)

Inputs: the client's hello (`protocol`, `content`, `player_id`, `token`), the peer id, and the host's session state.
Output: one verdict, applied all at once.

```gdscript
# net/admission.gd
class_name Admission
extends RefCounted

static var session: SessionState # host-side roster; set when hosting starts

static func decide(hello: Dictionary, peer_id: int, protocol_version: int, content_hash: String) -> Dictionary:
	if not hello.get("protocol") is float or int(hello["protocol"]) != protocol_version:
		return {"ok": false, "reason": "version_mismatch"}
	if str(hello.get("content", "")) != content_hash:
		return {"ok": false, "reason": "content_mismatch"}
	var player_id: String = str(hello.get("player_id", ""))
	if player_id.is_empty() or player_id.length() > 64:
		return {"ok": false, "reason": "bad_identity"}
	var token: String = str(hello.get("token", ""))
	if session.is_returning(player_id, token):
		session.rebind(player_id, peer_id) # same player entity, new peer id
		return {"ok": true, "player_id": player_id, "token": token, "rejoin": true}
	if session.has_player(player_id):
		return {"ok": false, "reason": "already_in_session"}
	if session.is_full():
		return {"ok": false, "reason": "session_full"}
	var new_token: String = session.admit(player_id, peer_id) # reserves slot and player record together
	return {"ok": true, "player_id": player_id, "token": new_token, "rejoin": false}
```

`SessionState` is host-only data (not world state): player id to slot, peer id, token, status (joining, active,
away), away-since time, last accepted command id. Generate tokens with `Crypto.new().generate_random_bytes(16)`
encoded as hex; a token proves "same client as before", not real-world identity.

Atomicity rules:

- Version and content checks come first and change nothing.
- `admit` reserves the slot, creates or loads the player's record, and stores the token in one call; if any part
  fails, it changes nothing and returns an error.
- The player becomes active only when `peer_connected` fires and the snapshot has been sent. If the connection drops
  before that, the `peer_disconnected` handler releases the reservation.
- While a join is being processed, other joins wait (one at a time) or use `refuse_new_connections`.

## Reconnection vs new join

| Case | Detect | Result |
| --- | --- | --- |
| Same player, valid token, within grace period | `is_returning` true | Re-bind to existing entity; new peer id; resend snapshot; keep command sequence |
| Same player, token expired or grace period over | Token unknown | Treated as a new join under the project's rules (possibly not allowed) |
| Same player id already active | `has_player` and status active | Reject (`already_in_session`); a second copy of a profile must not join twice |
| Unknown player | No record | New join if allowed and not full |

On disconnect, mark the player away and keep the entity for the grace period (project decision). Do not remove a
player's items or money on disconnect; that is a ledger change and needs a command with a reason.

## Command ids and idempotency

- The client numbers commands per player (1, 2, 3, ...) and keeps the counter across reconnects.
- The host keeps, per player, the last accepted id and a small map of recent ids to results.
- Command with id already seen: return the stored result; do not apply again.
- Command with id older than the stored window: reject as stale.
- Ledger transaction ids derive from the command: `cmd:<player_id>:<command_id>` plus a suffix per transaction in the
  command, so even a host-side bug that applies a command twice cannot post twice.
- Rejection results are stored too, so a retry gets the same rejection.

## Ordering and snapshots

- The host numbers outgoing event batches (`host_seq`). Clients apply only `last_seq + 1`; on a gap or a decode error,
  they request a snapshot.
- A snapshot is the client-visible projection of world state at a tick, plus `host_seq`. It is sent on join, on
  rejoin, and on request. Size it: large worlds send only what the client needs (streaming and visibility).
- Snapshot payloads use plain data (`var_to_bytes` of dictionaries and arrays, or JSON), never object encoding.
- After applying a snapshot, a client discards pending local predictions that the snapshot supersedes.

## Leaving and host loss

- Player leaves: host marks them away, then removes per the project's rules; their profile saves locally on their
  own device.
- Host leaves or crashes: the session ends. Clients return to a menu with a clear message. Host migration is a
  separate, large feature; do not imply it exists.
- The host saves the world on its own schedule; clients never write the host's world.

## Test matrix

Run with two or three local instances (editor multi-instance run, or several command-line processes with user args).
Record build, transport and platform for each run.

| # | Scenario | Expected |
| --- | --- | --- |
| 1 | Client with different `PROTOCOL_VERSION` | Rejected with version reason; host state unchanged |
| 2 | Client with different content hash | Rejected; host state unchanged |
| 3 | Session full | Rejected; no slot reserved |
| 4 | Same profile joins twice | Second join rejected |
| 5 | Disconnect during authentication | Reservation released; next join works |
| 6 | Client sends the same command id twice | Applied once; both replies carry the same result |
| 7 | Client drops after sending a command, reconnects, retries | Applied once; rejoin keeps the entity |
| 8 | Reconnect after the grace period | Handled as the project's new-join rule says |
| 9 | Two clients spend the same balance in the same tick | One succeeds, one gets `insufficient_funds`; ledger audit passes |
| 10 | Malformed RPC arguments (wrong types, huge dictionaries, unknown ids) | Rejected without error spam or state change |
| 11 | Event gap on a client (simulate by dropping one batch in a debug build) | Client requests snapshot and converges |
| 12 | Host quits | Clients return to menu with a message; no client writes the world |
| 13 | Web client hidden tab (if web is a target) | Behaviour observed and documented |

After each scenario: host `Ledger.audit()` is empty, and each client's projection hash equals the host's projection
hash for the same `host_seq`.

## Measuring

Report bandwidth and latency only from real runs: state the transport, network (LAN, loopback, conditioned), number of
players and test duration. Loopback numbers say little about internet play.
