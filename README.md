# pebble-muse

Talk to Muse from a Pebble Round 2: microphone in, text replies out.

## Why

Existing Pebble Muse options leave a gap on the Round 2: dictation can reach the main Muse chat, but replies are read in the phone app rather than on the watch. pebble-muse is a regular Pebble app — not a port of the Muse gadget SDK — whose job is to show the reply on the Round 2 screen.

## Shape

- **Watch (Gabbro / Pebble Round 2):** press to dictate, show a short status while waiting, then show Muse's reply as scrollable text. No speaker, so text only.
- **Phone (PebbleKit JS):** receives the transcription, makes the Muse API request over HTTPS, and sends the reply back to the watch.
- **Replies:** chunk long replies for AppMessage transport and reassemble on the watch; cap or summarise very long answers rather than trying to render them whole.

## Verified platform facts (28 Dec 2026)

- Dictation is supported on Gabbro (Pebble Round 2) and needs a connected phone with internet: https://developer.repebble.com/guides/alloy/dictation/
- The Alloy `Dictation` class drives the system dictation UI and delivers the transcription via `onReadable` / `this.read()`, with `onError(status)` for failures.
- Watch ↔ phone messaging uses the Alloy `Message` class plus PebbleKit JS in `src/pkjs/index.js`; message keys are declared in `package.json` and must match on both sides: https://developer.repebble.com/guides/alloy/app-messages/
- PebbleKit JS has internet access via `XMLHttpRequest`: https://developer.rebble.io/guides/communication/using-pebblekit-js/

## Open questions before code

1. Which Muse API surface and auth flow should PKJS use? (Do not embed a long-lived credential in the watchapp.)
2. Alloy JavaScript or classic C for the watch side? Alloy looks quicker for a first version.
3. Reply length policy: full text chunked, or ask Muse for a watch-length answer?
4. Conversation continuity: one-shot prompts, or keep a thread ID on the phone?

## First milestone

Dictate on the Round 2 → transcription appears on the watch → PKJS echoes it back → echoed text renders scrollably. That proves dictation, both message directions, and round-screen text layout before any Muse API work.
