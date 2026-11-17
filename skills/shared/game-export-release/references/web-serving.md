# Serving a Godot web export

## What the export contains

A web export (verified on 4.7.2, trivial project, no threads) wrote `index.html`, `index.js`, `index.wasm`,
`index.pck`, icons and two audio worklet scripts; 38 MB on disk. `index.wasm` alone was 39,514,754 bytes, 10,054,769
with gzip -9 and 6,902,599 with brotli q11. That is the engine floor before any game content.

## Threads or no threads

| Setting | Needs | Trade-off |
| --- | --- | --- |
| `variant/thread_support=false` (default) | Plain static hosting | Audio and loading share the main thread; widest compatibility; embeds in other pages work |
| `variant/thread_support=true` | `SharedArrayBuffer`: secure context (HTTPS or `localhost`) plus `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` | Every cross-origin resource (fonts, analytics, ads, embeds) must allow it; some hosts and iframe embeds cannot provide the headers |

GDExtension on web (`variant/extensions_support`) also needs the cross-origin isolation headers. Choose threads only
with a measured reason and a recorded decision.

## Headers and MIME types

| File | Content-Type | Compression |
| --- | --- | --- |
| `.wasm` | `application/wasm` | Serve precompressed brotli, gzip fallback |
| `.pck` | `application/octet-stream` | Serve precompressed (check the host does not double-compress) |
| `.js` | `text/javascript` | Compressed |
| `.html` | `text/html` | Compressed; short cache lifetime |

- Cache: hashed or versioned file names can be cached long-term; `index.html` should revalidate so a new release is
  picked up. Godot's default file names are not hashed, so put each release in a versioned path or set short cache
  lifetimes on `.pck`/`.wasm` too.
- Hosts that only allow headers through a config file (for example `_headers` or `vercel.json`/`netlify.toml`) need the
  COOP/COEP lines there if threads are on. Confirm with `curl -sI <url>/index.html` after deploy.

## PWA option

- `progressive_web_app/enabled` in the web preset adds a manifest and a service worker so the game can be installed and
  load offline after the first visit.
- The PWA service worker can also add the cross-origin isolation headers on hosts that cannot set them
  (`progressive_web_app/ensure_cross_origin_isolation_headers`; check the option on the pinned version). This needs one
  reload after the first visit.
- A service worker caches aggressively: plan how updates reach players (versioned cache names, an in-game "update
  available" prompt), and test an upgrade from the previous release, not just a fresh install.
- Offline play still depends on `user://` (IndexedDB) persistence; see `game-cross-platform`.

## Runtime behaviour to account for

- Compatibility renderer only (WebGL 2); WebGPU is not supported.
- The tab pauses when hidden; the game must handle the time gap as the project's rules say.
- Audio uses sample playback: audio bus effects are unavailable and positional audio can be unreliable. Audio starts
  only after a user gesture (click/tap) in most browsers.
- Browsers cannot use raw UDP; ENet is not available on web.
- Memory is limited compared with native; large single resources can fail to load on mobile browsers (unverified
  limits; measure).

## Local testing

```bash
# No COOP/COEP headers; check it sends application/wasm for .wasm on your Python version:
python3 -m http.server 8060 --directory ../build/web
```

- For a threads build, use a small server that adds the two headers (or Godot's "Run in Browser" from the editor,
  which is documented to serve them; check on the pinned version), and test on `localhost` or HTTPS.
- Test with the browser cache disabled once, and once as a returning visitor.
- Test on a real phone browser over the local network or a protected preview deploy (a threads build needs HTTPS there, since a LAN IP over HTTP is not a secure context); record browser and OS versions.

## Checks after deploy

- `curl -sI <url>/index.wasm` shows `content-type: application/wasm` and `content-encoding: br` or `gzip`.
- If threads are on: `curl -sI <url>/index.html` shows both COOP and COEP headers, and in the browser console
  `crossOriginIsolated` is `true`.
- Transfer size in the browser's network panel matches expectations (compressed, not raw).
- Reload after saving: data persisted. Private window: the non-persistent warning shows.
