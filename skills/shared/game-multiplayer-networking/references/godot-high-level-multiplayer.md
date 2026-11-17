# Godot high-level multiplayer (4.7, typed GDScript)

The 4.x API as this skill knows it; check signatures and signal names against the pinned class reference
(`SceneMultiplayer`, `ENetMultiplayerPeer`, `WebSocketMultiplayerPeer`, `WebRTCMultiplayerPeer`,
`MultiplayerSpawner`, `MultiplayerSynchronizer`) before relying on details.

## Session node

RPCs are resolved by node path: the node that declares them must exist at the same path on every peer (an autoload
or a node in the main scene that never moves).

```gdscript
# net/session.gd  (autoload "Session")
extends Node

signal rejected(reason: String)

const PROTOCOL_VERSION: int = 1 # bump on any RPC, payload or replicated-state change
const MAX_AUTH_BYTES: int = 4096

var content_hash: String = "" # hash of gameplay data files, computed at startup
var local_player_id: String = "" # from the player's profile
var session_token: String = "" # issued by the host at first join
var _player_by_peer: Dictionary[int, String] = {}

func host_enet(port: int, max_clients: int) -> Error:
	var peer: ENetMultiplayerPeer = ENetMultiplayerPeer.new()
	var err: Error = peer.create_server(port, max_clients)
	if err != OK:
		return err
	_install_auth()
	multiplayer.multiplayer_peer = peer
	return OK

func join_enet(address: String, port: int) -> Error:
	var peer: ENetMultiplayerPeer = ENetMultiplayerPeer.new()
	var err: Error = peer.create_client(address, port)
	if err != OK:
		return err
	_install_auth()
	multiplayer.multiplayer_peer = peer
	return OK

func _install_auth() -> void:
	var scene_mp: SceneMultiplayer = multiplayer as SceneMultiplayer
	scene_mp.auth_callback = _on_auth_data
	if not scene_mp.peer_authenticating.is_connected(_on_peer_authenticating):
		scene_mp.peer_authenticating.connect(_on_peer_authenticating)
```

Other transports swap only the peer object:

- `WebSocketMultiplayerPeer`: `create_server(port)` on a native host, `create_client("wss://...")` on clients. A page
  served over HTTPS may only open `wss://` (TLS) connections; plain `ws://` is for local testing.
- `WebRTCMultiplayerPeer`: `create_server()` / `create_client(peer_id)` / `create_mesh(peer_id)`, then
  `add_peer(connection, peer_id)` for each `WebRTCPeerConnection` after offers, answers and ICE candidates were
  exchanged through your signalling service. Godot does not include a signalling service.

## Admission with the authentication hook

With `auth_callback` set, a new connection stays in an authenticating state until both sides call `complete_auth`;
`peer_connected` fires only after that. Unanswered peers time out (`auth_timeout`).

```gdscript
func _on_peer_authenticating(peer_id: int) -> void:
	if multiplayer.is_server():
		return # wait for the client's hello
	var hello: Dictionary = {
		"protocol": PROTOCOL_VERSION,
		"content": content_hash,
		"player_id": local_player_id,
		"token": session_token,
	}
	(multiplayer as SceneMultiplayer).send_auth(peer_id, JSON.stringify(hello).to_utf8_buffer())

func _on_auth_data(peer_id: int, data: PackedByteArray) -> void:
	var scene_mp: SceneMultiplayer = multiplayer as SceneMultiplayer
	if data.size() > MAX_AUTH_BYTES:
		scene_mp.disconnect_peer(peer_id)
		return
	var parsed: Variant = JSON.parse_string(data.get_string_from_utf8())
	if not parsed is Dictionary:
		scene_mp.disconnect_peer(peer_id)
		return
	var message: Dictionary = parsed
	if multiplayer.is_server():
		var verdict: Dictionary = Admission.decide(message, peer_id, PROTOCOL_VERSION, content_hash) # admission-and-sync.md
		scene_mp.send_auth(peer_id, JSON.stringify(verdict).to_utf8_buffer())
		if verdict.get("ok") is bool and verdict["ok"]:
			_player_by_peer[peer_id] = str(verdict["player_id"])
			scene_mp.complete_auth(peer_id)
		else:
			scene_mp.disconnect_peer.call_deferred(peer_id) # delivery of the reason is not guaranteed
	else:
		if message.get("ok") is bool and message["ok"]:
			session_token = str(message.get("token", ""))
			scene_mp.complete_auth(peer_id)
		else:
			rejected.emit(str(message.get("reason", "rejected")))
```

`Admission.decide` must be all-or-nothing: if it returns ok, the slot and player record are already reserved; if the
peer then disconnects before `peer_connected`, release them in the `peer_disconnected` handler.

## Commands and results

```gdscript
var _next_command_seq: int = 1

## Client side: send an intent. The same id is reused on retry.
func send_command(kind: String, args: Dictionary) -> int:
	var command_id: int = _next_command_seq
	_next_command_seq += 1
	if multiplayer.is_server():
		_handle_command(local_player_id, command_id, kind, args) # host's own player, no RPC
	else:
		request_command.rpc_id(1, command_id, kind, args)
	return command_id

@rpc("any_peer", "call_remote", "reliable")
func request_command(command_id: int, kind: String, args: Dictionary) -> void:
	if not multiplayer.is_server():
		return
	var player_id: String = _player_by_peer.get(multiplayer.get_remote_sender_id(), "")
	if player_id.is_empty():
		return
	var result: String = _handle_command(player_id, command_id, kind, args)
	command_result.rpc_id(multiplayer.get_remote_sender_id(), command_id, result)

@rpc("authority", "call_remote", "reliable")
func command_result(command_id: int, result: String) -> void:
	pass # resolve the pending request with this id in the UI

func _handle_command(player_id: String, command_id: int, kind: String, args: Dictionary) -> String:
	# Deduplicate by (player_id, command_id), build a typed Command from kind and args with full validation,
	# submit it to the simulation, remember and return the result. See admission-and-sync.md.
	return "not_implemented"
```

The `_next_command_seq` counter must survive reconnects (keep it in the client session, and have the host remember
the last accepted id per player), or a reconnecting client reuses ids.

## Events to clients

```gdscript
var _host_seq: int = 0

func broadcast_events(events: Array[Dictionary]) -> void:
	_host_seq += 1
	apply_events.rpc(_host_seq, var_to_bytes(events))

@rpc("authority", "call_remote", "reliable")
func apply_events(seq: int, blob: PackedByteArray) -> void:
	var decoded: Variant = bytes_to_var(blob) # never the _with_objects variant
	if not decoded is Array:
		return
	# Check seq == last_seq + 1, otherwise request a snapshot. Validate each event before applying it to the
	# client's mirror of the projection.
```

## Spawner and synchronizer

- `MultiplayerSpawner`: set `spawn_path` to a container node and register scenes with `add_spawnable_scene(path)`.
  Nodes the authority adds under that container are created on clients. Give spawned nodes deterministic names that
  are valid node names (for example `avatar_%d` from a slot number) and add them with `add_child(node, true)`.
  For per-spawn data use `spawn_function` with `spawn(data)`.
- `MultiplayerSynchronizer`: replicates the properties in its `replication_config` from the node's multiplayer
  authority (the host, peer id 1, by default). Use it for presentation values mirrored from the core. Giving a
  client authority over its own avatar's position (`set_multiplayer_authority(peer_id)`) improves feel but lets that
  client place itself anywhere; record it as a trust decision.
- Visibility filters (`public_visibility`, `set_visibility_for`) limit which peers receive which nodes; useful with
  streaming, so clients do not receive far-away entities.

## Lifecycle signals

`multiplayer.peer_connected(id)`, `peer_disconnected(id)`, `connected_to_server`, `connection_failed`,
`server_disconnected`. On the host, `peer_disconnected` marks the player away (start the grace period); on clients,
`server_disconnected` returns to a menu with the reason. Set `multiplayer.multiplayer_peer = null` (or an
`OfflineMultiplayerPeer`) when leaving, and close the old peer.

To stop new joins during a critical phase or when full, set `refuse_new_connections = true` on the peer.
