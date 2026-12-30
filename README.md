# bloodstream

Pure-Blood (`0.0.26`, zero FFI) streaming and TV casting toolkit: search movies, TV episodes, and anime, resolve cached streams via Premiumize.me, discover LAN receivers (DLNA/UPnP, Google Cast, AirPlay 1 & 2), and cast/control playback with optional LAN HTTP byte-range + subtitle proxying.

## Workspace Packages

| Package | Capabilities | Purpose |
| --- | --- | --- |
| `bs_core` | `[]` | Pure domain types, release/title/episode/pack/anime parsers (`s5ep3`, `S05E03`, `5x03`, absolute anime numbering), quality scoring, dedup, and single-file + subtitle picker |
| `bs_search` | `.Clock, .Fs, .Net, .Process, .Random, .Scheduler` | Cinemeta catalog/episode lookup plus APIBay, Knaben, Nyaa (XML), Archive.org, and Torznab (XML) indexers over `http.Client` |
| `bs_premiumize` | `.Clock, .Fs, .Net, .Process, .Random, .Scheduler` | Premiumize.me client (`account/info`, chunk-of-50 `cache/check`, single-file & pack `transfer/directdl`, transfer CRUD, `resolve_cached`) |
| `bs_discovery` | `.Clock, .Net` | Zero-FFI LAN discovery: SSDP (`239.255.255.250:1900`), mDNS (`224.0.0.251:5353` via `dns_wire` for `_googlecast._tcp.local` & `_airplay._tcp.local`), and LAN IPv4 selection |
| `bs_dlna` | `.Clock, .Fs, .Net, .Process, .Random, .Scheduler` | UPnP/DLNA `MediaRenderer` client (`AVTransport`, `RenderingControl`, `ConnectionManager` MIME negotiation, DIDL-Lite with subtitle tags) |
| `bs_cast` | `.Clock, .Fs, .Net, .Random` | Google Cast (`CastV2`) client over TCP `:8009` using `tls12` (TLS 1.2/1.3 self-signed peer support) and `proto` |
| `bs_airplay` | `.Clock, .Fs, .Net, .Random` | AirPlay 1 & 2 client with HAP TLV8, 3072-bit SRP-6a Pair-Setup (transient & PIN), Pair-Verify (X25519 + Ed25519 + HKDF-SHA512), ChaCha20-Poly1305 encrypted HTTP/RTSP transport, `/play`, and Unified Media Control (`PlayQueue`) via `neotales.darwin.plist` |
| `bs_proxy` | `.Clock, .Fs, .Net, .Process, .Random, .Scheduler` | Embeddable `pkg/http` LAN byte-range media & subtitle proxy with DLNA/CORS headers and on-the-fly `.srt` → WebVTT conversion |
| `bloodstream` | combined | High-level facade (`discover_devices`, `find_device`, `parse_watch_query`, `search_and_resolve`, unified `linear struct CastHandle`) |
| `bs_cli` | host CLI | Standalone CLI binary (`discover`, `info`, `account`, `search`, `resolve`, `cast`, `pair-airplay`, `control`) |

## Build & Verify

```bash
blood check --all-errors
blood lint pkg
BLOOD_TEST_VM=1 blood test pkg/bs_core
blood test --engine native pkg
blood build --release pkg/bs_cli -o build/bloodstream
```

## CLI Examples

```bash
# Discover DLNA, Google Cast, and AirPlay receivers on the LAN
./build/bloodstream discover

# Inspect a Sony Bravia over DLNA or AirPlay 2 (read-only; add --handshake to test HAP transient auth)
./build/bloodstream info 192.168.8.113 --protocol dlna
./build/bloodstream info 192.168.8.113 --protocol airplay --handshake

# Pair an Apple TV or PIN-protected AirPlay 2 TV once and save credentials
./build/bloodstream pair-airplay 192.168.8.135 --out ~/.config/bloodstream/appletv.json

# Search titles & torrents (automatically annotates [CACHED] if PREMIUMIZE_API_KEY is set)
export PREMIUMIZE_API_KEY="..."
./build/bloodstream search "Breaking Bad s5ep3"

# Resolve a cached direct stream + subtitle URLs
./build/bloodstream resolve "Breaking Bad s5ep3" --protocol dlna

# Cast a watch query or direct URL to a TV
./build/bloodstream cast "Breaking Bad s5ep3" --to "Living Room TV" --protocol dlna
./build/bloodstream control "Living Room TV" status
```

## Licensing & Attribution

MIT-licensed (see `LICENSE` and `NOTICE`). Title/episode parsing and UPnP/DLNA patterns incorporate derivations from MIT-licensed `torrential` and AirPlay 2 / CastV2 protocol knowledge from `dart_cast`.