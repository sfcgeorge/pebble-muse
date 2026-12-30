# AGENTS.md

Instructions for AI coding agents working on **pebble-muse**. See [README.md](README.md) for the full design, UI specification, pairing flow, verified platform facts, open questions, and milestones.

## Architecture & Scope

One `.pbw` bundle containing three cooperating parts (no separate companion phone app):

1. **Watchapp (C SDK — primary build):** Written in C (not Alloy) for small binary/RAM footprint, instant launch, native button paging, and broad mic-equipped Pebble support. Primary target is **Pebble Round 2 (`gabbro`)**, supporting all mic-equipped platforms (`basalt`, `chalk`, `diorite`, `flint`, `emery`, `gabbro`; `aplite` has no mic and is currently an open question).
2. **PebbleKit JS (`src/pkjs/index.js`):** Receives sent drafts over `AppMessage`, invokes the bundled plugin for a short-lived VM session token, holds the encrypted **Noise** chat session to the user's Muse VM (send + subscribe for reply), and chunks replies back to the watch.
3. **Bundled Plugin (phone, same `.pbw`):** Owns `Pebble.secureStorage` (phone keystore-encrypted; unavailable to PKJS). Imports and stores the pairing bundle, refreshes rotated device tokens over HTTPS when due, looks up the VM, and returns **only** a short-lived VM session token to PKJS.
   - **Security invariant:** Long-lived access/refresh tokens must never leave the plugin or reach PKJS or the watch.
   - **Timeout constraint:** Plugin actions are time-limited (~20 s) — use the plugin for token refresh + VM lookup, never for waiting on a chat reply.

## Pebble SDK & Documentation

- **SDK version:** Pebble SDK `4.44` (installed via `uv tool install pebble-tool` and `pebble sdk install latest`).
  - Note: `sdkVersion` in `package.json` stays `"3"` for all SDK 4.x apps; `pebble-tool` (5.x) is versioned separately from the SDK (4.x). Run `pebble sdk list` to inspect installed SDKs.
- **Official agent-friendly docs:** `https://developer.repebble.com/llms.txt`
  - Append `.md` in place of a trailing `/` on any `developer.repebble.com` page to fetch clean Markdown (e.g. `https://developer.repebble.com/guides/events-and-services/dictation.md`).
  - Full-section references:
    - `https://developer.repebble.com/docs/c/llms-full.txt`
    - `https://developer.repebble.com/docs/pebblekit-js/llms-full.txt`
    - `https://developer.repebble.com/api-index.json` (C and PebbleKit JS symbol index)
  - Plugin docs: `https://developer.repebble.com/guides/plugins/preview/`
  - Touch docs: `https://developer.repebble.com/guides/events-and-services/touch/`
- **Important SDK notes:**
  - The legacy Timeline web API is no longer available (the Pebble mobile app does not sync server pins). Use local pins if timeline integration is ever needed.
  - Always check the `.md` doc page before calling an unfamiliar Pebble C, PebbleKit JS, or Plugin API.

## Watch UI & Hardware Constraints

Follow the two-screen UX defined in [README.md](README.md):

- **Compose screen:** Chunked dictation via `dictation_session_create` / `dictation_session_start` with confirmation disabled (firmware records up to 15 s per chunk; use a ~1 KB transcription buffer; guard with `PBL_MICROPHONE`). Right-edge `ActionBarLayer` aligned with Up (undo latest chunk via offset stack), Select (dictate & append), Down (send; inert when empty), Back (leave, persisting the unsent draft). Mirror icons as tap targets and support pan/swipe on touch watches (`PBL_TOUCH`).
- **History screen:** Full-screen `ScrollLayer` + `TextLayer` per message with continuous boundary crossing (vibration tick + position indicator) and `text_layer_enable_screen_text_flow_and_paging()` on round screens. Adapt sender colours for color, greyscale, and B/W screens (`PBL_IF_COLOR_ELSE`). Keep history in-memory only and capped per platform (evict oldest whole messages); only the unsent draft persists across app exits.
- **Waiting & empty states:** Show a thin indeterminate loading bar while waiting for a reply. Empty/waiting avatar must be an original Pebble-pin-style PDCS vector sequence (`svg2pdc`) — **never** copy or reuse Meta's Jollybot assets (excluded from the gadget SDK's Apache license).
- **Memory & AppMessage limits:**
  - **RAM (code + heap):** 64 KB on `basalt`, `chalk`, `diorite`, `flint`; 128 KB on `emery`, `gabbro` (24 KB on `aplite`). Bound all buffers per platform and free heap allocations cleanly on window unload.
  - **AppMessage:** Declare matching message keys in `package.json` and chunk long replies sequentially with clean retry/timeout handling.
  - **Battery:** Avoid tight polling loops; animate the PDCS avatar only while the empty or waiting state is visible.

## Muse Protocol & Security Guidelines

- Keep Muse protocol/Noise-session logic isolated in dedicated PKJS modules and token/pairing storage isolated in the bundled plugin.
- **Never hardcode or commit** Muse SDK tokens (`mgst_…`), pairing bundles, device access/refresh tokens, or `.env` files.
- Remember token refresh rotates the access/refresh pair (the server accepts each refresh token once, plus the previous one); handle refresh atomically in the plugin and surface clear re-pair errors on the watch if invalidated.

## Build, Emulator & Verification Workflow

When code is present, verify changes using the Pebble CLI and emulator before opening or updating a PR:

```bash
pebble build
pebble install --emulator gabbro
pebble screenshot --no-open --emulator gabbro screenshots/gabbro.png
pebble emu-button click select --emulator gabbro
pebble logs --emulator gabbro
```

- **Headless / container / CI environments:** Pass `--vnc` to every command that uses `--emulator`.
- **Screenshots:** `pebble screenshot` does not create parent directories — `mkdir -p screenshots` first, and do not commit temporary screenshots.
- **Emulator recovery:** If the emulator hangs, times out on install, or shows stale state, run `pebble kill && pebble wipe` and reinstall.
- Test on the primary round target (`gabbro`) plus at least one rectangular platform (`emery` or `flint`) and a B/W platform (`flint` or `diorite`) when changing UI layout or colors.

## Repository Conventions

- Work on feature branches and open pull requests against `main`.
- Keep commits small, focused, and descriptive.
- Keep `README.md` and `AGENTS.md` aligned as milestones land and open questions are resolved.
