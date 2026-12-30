# pebble-muse

Talk to Muse from a Pebble Round 2: microphone in, text replies out.

An open, free Pebble app. Each user pairs it with their own Muse using their own
token — no credential is embedded in or shared through this project. pebble-muse is
an independent community project, not affiliated with or endorsed by Meta or Core
Devices.

## Why

Existing Pebble Muse options leave a gap on the Round 2: dictation can reach the
main Muse chat, but replies are read in the phone app rather than on the watch.
pebble-muse is a regular Pebble app — not a port of the Muse gadget SDK — whose job
is to show the reply on the Round 2 screen.

There is no official public API for talking to a personal Muse. The route here is
the Muse Gadget SDK protocol: pair once as a community gadget, then send chat text
and subscribe to reply events over the encrypted (Noise) session to your Muse VM,
the same way a Wi-Fi gadget does after pairing.

## Shape

One `.pbw` bundle containing both parts:

- **Watchapp (the primary build, written in C):** press to dictate, show a short
  status while waiting, then show Muse's reply as scrollable text. No speaker, so
  text only. Long replies are chunked for AppMessage transport and reassembled on
  the watch. C rather than Alloy (on-watch JavaScript) for the best experience:
  smaller binary and memory footprint, instant launch, native button paging, and
  support for older Pebbles as well as the Round 2 — every platform with a
  microphone (Basalt, Chalk, Diorite, Emery, Flint, Gabbro). Aplite (original /
  Steel) has no microphone; whether it gets a read-only mode is an open question.
- **PebbleKit JS (phone):** receives the sent draft, holds the Noise chat session
  to the Muse VM (send + subscribe for the reply), and passes reply text back to
  the watch.
- **Plugin (phone, same bundle):** exists for secure storage. It holds the pairing
  bundle in `Pebble.secureStorage`, refreshes the device tokens over HTTPS when
  due, looks up the VM, and hands PKJS only a short-lived VM session token. The
  long-lived refresh token never reaches PKJS or the watch.

## Compose UI

Pebble dictation records at most 15 seconds at a time, which is tight for a whole
message, so composing is chunked instead of one-shot. There is no dictation
confirmation screen; the draft itself is the review surface:

- The draft text fills the screen, with an action bar down the right edge whose
  three icons align with the Up / Select / Down buttons. On touch watches the same
  icons are tap targets — one layout, two ways to press it.
- **Select (microphone):** dictate a chunk (confirmation disabled); the transcript
  appends to the draft and the view auto-scrolls to it. Pause and think between
  chunks for as long as needed — no clock runs.
- **Up (undo):** removes the latest chunk. Press repeatedly to walk back to empty;
  there is no separate clear. The draft is one buffer plus a stack of chunk start
  offsets, so undo is a truncation.
- **Down (paper plane):** send the draft; inert while it is empty.
- **Back:** leave, keeping the draft; it is persisted so an accidental exit or the
  app being offloaded does not lose a half-composed message.
- Draft scrolling: auto-scroll on append; swipe/pan on touch watches.

## History UI

Backing out of compose lands in the message history: both sent messages and Muse
replies, only what was sent/received on the watch. The app has two screens —
compose and history — toggled by Select/Back.

- Each message gets its own full-screen scroll area. Up/Down page within the
  message; one more press at the top crosses to the bottom of the previous
  message, and at the bottom to the top of the next, so text flows continuously
  in both directions. Swipe up/down does the same on touch watches. A small
  position indicator (e.g. 3/12) and a vibration tick on crossing a boundary
  keep orientation.
- Sender colours: user messages on a blue background with white text (grey on
  greyscale watches, inverted white-on-black on black-and-white models); Muse
  replies black text on white for maximum clarity.
- History is in-memory only and capped (message count and total text, sized per
  platform) to avoid running out of memory; oldest messages are evicted whole.
  Nothing is persisted or loaded from the phone — reopening the app after it has
  been closed/evicted starts with a blank chat. The unsent draft is the one
  exception: it persists.
- After sending, the sent message shows with a thin indeterminate loading bar
  while waiting; the reply then becomes the new latest message.
- Empty state (no messages yet): a placeholder with our own small animated
  avatar — generic style, Jollybot-inspired in spirit (small character, blink /
  bounce, similar proportions, hands and feet) without copying any files or the
  exact look. Differentiations: tall oval eyes and a wider smile after Pebble's
  timeline sun, a boxier rounded-rect body, flat colours and simple vector
  shapes in the Pebble icon/pin style. Meta's Jollybot avatar is not covered by
  the gadget SDK's Apache license, so it cannot be reused in this open project.
  Implemented as a Pebble Draw Command sequence (PDCS, authored as SVG frames
  and converted with `svg2pdc`) — the same vector format as the timeline pin
  animations — animated only while the placeholder or waiting state is visible.

## Pairing: getting your token

Pairing is a one-time setup. Bluetooth is only the provisioning channel: something
must advertise as a BLE peripheral (`MuseGadget…`) so the Muse phone app can
connect and provision device tokens. A web page can't do this — Web Bluetooth is
central-only — so a small native helper does it:

1. Generate your own Muse SDK token (`mgst_…`) at
   https://gadgets.muse.ai/settings/sdk-tokens
2. Run a pairing helper such as **Muse Pair** (Mac:
   https://github.com/notef-neighbor/musedive-iphone/tree/main/MacPairApp — source
   audited 30 Dec 2026, no exfiltration found; building from source is preferred
   over trusting a downloaded binary) and enter your SDK token. On Linux, Meta's
   own gadget SDK client can pair. A Windows helper exists but its source isn't
   published, so treat it with caution.
3. In the Muse app: Settings → Devices → Developer mode → allow community
   devices, then add the device the helper advertises. The Muse app provisions a
   device access/refresh token pair to the helper.
4. Import the pairing bundle the helper shows (QR code or JSON) into the
   pebble-muse plugin settings. It is stored in secure storage on the phone.
   **Treat the QR/JSON like a password** — it contains your device tokens in
   plaintext. Quit the helper afterwards so the phone is the only holder of the
   pairing; token refresh rotates the pair, so two holders refreshing would
   invalidate each other.

After that, no helper is needed: the plugin refreshes tokens over HTTPS as needed
and the watchapp just works.

## Verified platform facts

- The C Dictation API (`dictation_session_create` / `dictation_session_start`)
  drives the system dictation UI on every platform with a microphone and needs a
  connected phone with internet. Guard with `PBL_MICROPHONE` for platforms
  without one: https://developer.rebble.io/guides/events-and-services/dictation/
  The firmware records at most 15 seconds per dictation and gives the phone
  15 seconds from the end of the recording to return the transcript (the
  6-second figure in Pebble's help centre is legacy copy). The transcription
  buffer size is chosen by the app and truncates longer text; 1 KB is far more
  than 15 seconds of speech.
- The action bar (`ActionBarLayer`) puts three icons down the right edge aligned
  with Up / Select / Down. Touch watches add tap/pan/swipe recognizers in the C
  SDK, gated with `PBL_TOUCH`:
  https://developer.repebble.com/guides/events-and-services/touch/
- Scrollable reply text is a built-in pattern: a `TextLayer` inside a
  `ScrollLayer`, content size from `text_layer_get_content_size()`, paging enabled
  so each button press moves a screenful. On round watches,
  `text_layer_enable_screen_text_flow_and_paging()` flows text around the display
  curve and avoids partially clipped lines at page breaks:
  https://developer.rebble.io/guides/user-interfaces/round-app-ui/
- Watch ↔ phone messaging uses AppMessage from C plus PebbleKit JS in
  `src/pkjs/index.js`; message keys are declared in `package.json` and must match
  on both sides. Reply buffers must be capped per platform (Aplite's total app
  memory is ~24 KB, Basalt-era 64 KB, Emery/Gabbro up to 128 KB).
- PebbleKit JS has internet access via `XMLHttpRequest` and WebSocket, and can
  invoke actions on a plugin bundled in the same `.pbw`:
  https://developer.repebble.com/guides/plugins/preview/
- Plugins can use `Pebble.secureStorage` (encrypted by the phone keystore);
  PKJS cannot. Plugin actions are time-limited (~20 s), which is fine for token
  refresh + VM lookup but not for waiting on a reply — hence PKJS holds the chat
  session.
- Gadget pairing/refresh, from Meta's SDK source: BLE provisioning once, then
  direct internet access; token refresh is an HTTPS call returning a rotated pair
  (the server accepts each refresh token once, plus the one just before it).

## Open questions

1. Reply length policy: full text chunked, or ask Muse for a watch-length answer
   (the gadget protocol has a wearable device hint for short replies)?
2. Conversation continuity: one-shot prompts, main chat, or a dedicated side chat?
3. Pairing import UX: can the plugin settings page scan a QR code, or is
   paste-the-JSON the reliable route?
4. Windows pairing without a published-source helper.
5. Aplite (no microphone): exclude it, or a read-only / preset-prompt mode?

## Milestones

1. Compose + history UI on the Round 2: dictate chunks into a draft (append,
   undo, send) → PKJS echoes the sent draft back as a reply → both messages in
   the history, each full-screen scrollable with boundary crossing. Proves
   dictation, the compose/history interactions, both message directions, and
   round-screen text layout.
2. Plugin imports a pairing bundle into secure storage, refreshes tokens, and
   returns a VM session token to PKJS.
3. PKJS opens the Noise session, sends a dictated message, subscribes for the
   reply, and the watch shows it.
4. Polish: status states, reply chunking/scrolling, error and re-pair handling.
