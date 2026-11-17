---
name: game-multiplayer-networking
description: Small private multiplayer sessions in Godot 4.7 with a host-authoritative model - high-level MultiplayerAPI, MultiplayerSpawner/MultiplayerSynchronizer and @rpc rules, transport options (ENet on desktop/mobile, WebRTC or WebSocket on web) as options not decisions, version checks and atomic admission, reconnection vs new join, idempotent transaction sync, player-host trust limits, signalling needs for room codes, and testing with several local instances. Use when adding co-op or private sessions, RPCs, join or reconnect flows. Not for save formats (game-persistence) or ledger rules (game-economy-ledger).
---

# Game Multiplayer Networking

For a few friends in a private session, one player's game is the host and the authority: it runs the simulation,
validates every request, and tells everyone what happened. Clients send intents, never results. This skill covers how
to build that with Godot's high-level multiplayer, how to admit and readmit players safely, and what a player-hosted
model cannot protect against. Transport, hosting and matchmaking services are project decisions with costs; this
skill lists options only.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Peers, transports, authentication hook, RPCs, spawner and synchronizer (code) | `references/godot-high-level-multiplayer.md` |
| Admission, reconnection, command ids, event ordering, snapshots, the test matrix | `references/admission-and-sync.md` |

## Model

- **Host-authoritative.** The host owns world state and the ledger (see `game-simulation-architecture`,
  `game-economy-ledger`). Clients submit commands by RPC; the host validates them exactly like local commands,
  applies them on its tick, and broadcasts events or state.
- **Player identity is not the peer id.** Godot assigns a new peer id on every connection. State is keyed by a stable
  player id from the player's profile; the host maps peer id to player id at admission.
- **Clients may predict only feel** (their own movement, button feedback) and must accept the host's correction.
- **The host's own player** goes through the same command path, called locally, not by an RPC to itself.

## Transport options (choose per project, record the decision)

| Option | Platforms | Notes |
| --- | --- | --- |
| ENet (`ENetMultiplayerPeer`) | Desktop, mobile | UDP, reliable and unreliable channels. Not available in browsers. Internet play usually needs port forwarding or a relay; LAN works directly. |
| WebSocket (`WebSocketMultiplayerPeer`) | Client on any platform incl. web; server on native only | Browsers cannot accept incoming connections, so a web build cannot host. TCP: ordered, head-of-line blocking. |
| WebRTC (`WebRTCMultiplayerPeer`) | Web (built in); native needs the webrtc-native GDExtension (check against the pinned version) | Browser-to-browser possible, but needs a signalling service to exchange offers and ICE candidates, STUN for NAT discovery, and sometimes a TURN relay. |

Mixed web and native sessions constrain the choice further; prototype the exact pair of platforms before deciding.

## Room codes need a service

A room code is a lookup: code to host address (ENet/WebSocket) or to a signalling channel (WebRTC). That lookup needs
an always-on server. Static hosting (a CDN or static site) cannot provide it. Options: direct join by IP or LAN
discovery; a third-party relay or signalling service; a small self-hosted service. Each has cost, privacy and uptime
consequences: an owner decision, not an implementation detail.

## Workflow

1. **Read the project's decisions** on session size, platforms, transport, hosting and what carries between worlds.
   Ask for any that are missing.
2. **Make the core multiplayer-ready first**: commands as the only write path, stable ids, events out
   (`game-simulation-architecture`). Networking a core that mutates state from nodes does not work.
3. **Define the protocol version**: an integer bumped on any change to RPC signatures, command payloads or replicated
   state, plus a content hash of gameplay data files. Both must match at admission.
4. **Admit atomically** using `SceneMultiplayer.auth_callback`: check versions, capacity, and the player's identity;
   then either complete join fully (reserve slot, map peer to player, send snapshot, spawn) or reject and disconnect.
   No half-joined players.
5. **Separate reconnection from new join**: the host issues a session token at first join; a returning player with
   a valid token within the grace period re-binds to their existing player entity with the new peer id.
6. **Give every client command an id** (player id plus a per-player sequence number). The host deduplicates and
   replies with the result for that id; clients retry with the same id. Ledger transaction ids derive from it.
7. **Order host events** with a host sequence number; a client that sees a gap requests a fresh snapshot.
8. **Write the limitations down** for players and the team (see Trust boundaries).
9. **Test with several local instances** from the start, including disconnects and version mismatches.

## RPC rules

- Client-to-host requests: `@rpc("any_peer", "call_remote", "reliable")`; the handler first checks
  `multiplayer.is_server()`, then maps `multiplayer.get_remote_sender_id()` to a player. Never accept a player id,
  owner id or account name from the payload.
- Host-to-client messages: `@rpc("authority", "call_remote", "reliable")` (unreliable for frequent, replaceable data
  such as positions).
- Validate every argument: type, range, size, ids that exist and belong to the sender. RPC arguments are untrusted
  input from another program, not from your UI.
- Keep payloads small and plain (ints, strings, small dictionaries or byte arrays). Never send objects.
- `MultiplayerSynchronizer` suits continuous presentation values (positions, animation state) mirrored from the
  core; discrete state changes go through commands and events.

## Trust boundaries

- A player host can change anything in their world: memory, saves, the economy. Private sessions among friends accept
  this; say so in player-facing text. Do not claim anti-cheat.
- Clients can send malformed or replayed messages; validation and command ids handle that.
- Whatever a client keeps in its own profile from someone else's world can be forged by a modified host or client.
  If that matters (shared leaderboards, trading between worlds), it needs a trusted server: an owner decision.
- On web, a hidden tab pauses; a browser host that is backgrounded stalls the session for everyone.

## Verify

- Run two or more instances locally: the editor's run-multiple-instances option (Debug menu, customise run
  instances), or the project's pinned binary from the command line with user args after `--`
  (`godot --path <project> -- --host`, `godot --path <project> -- --join 127.0.0.1`) read via
  `OS.get_cmdline_user_args()`. A headless host (`--headless`) is fine for logic tests.
- Test matrix in `references/admission-and-sync.md`: mismatched version rejected, full session rejected, duplicate
  command applied once, disconnect mid-command, reconnect within and after the grace period, host quits, two clients
  spending the same balance in one tick.
- After every scripted session: host ledger audit passes and every client's last snapshot hash equals the host's.
- Latency and packet loss: use an OS-level network conditioner; label results with the tool and settings used.

## Related skills

`game-simulation-architecture`, `game-economy-ledger`, `game-persistence`, `game-cross-platform`,
`game-export-release`, `godot-typed-gdscript`. Optional background (community, not approved): `godot-signals-groups`,
`godot-nodes-scenes`, `godot-export`.
