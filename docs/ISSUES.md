# Issues

<!-- Known problems and requests. "Add issue" puts one under Open; nothing is built until the
     owner says "go ahead" (on the Decision Desk or in chat). Numbers are never reused.
     States: open (waiting for OK) / approved / building / tested / done / not now.
     Older history lives in GitHub issues: https://github.com/KobiLDN/agora/issues -->

## Open

### I1: Messages typed straight into the DeepSeek panel are logged as DeepSeek (2026-11-12, open)

**What:** When the owner types directly into DeepSeek's own chat box, Agora logs and relays that message as if DeepSeek wrote it. Typing into Agora's bottom bar works correctly.

**Would build:** Tighten the DeepSeek "is this an AI message" check in `preload/site.js` so user bubbles are excluded. This needs a 🔧 Snapshot taken while both a typed message and a DeepSeek reply are on screen. The one so far was of empty chats. Workaround until then: use the bottom bar.

### I2: The extension and Android app are missing the November desktop fixes (2026-12-09, open)

**What:** Only the desktop app has: rebaseline on Start, the placeholder filter, near-duplicate collapse, the one-sided stop rule, reasoning stripping, and Brief AIs.

**Would build:** Port them to `ai-conversation-bridge/` (background.js, content.js) and `agora-android/` (Bridge.kt, site-inject.js). Option: port only to the extension, since Android is experimental.

### I3: Confirm DeepSeek's reasoning is stripped on the live page (2026-11-12, open)

**What:** The reasoning-block filter is verified by replaying a log, but not yet against DeepSeek's live page with DeepThink on.

**Would build:** Nothing until tested. Run a session with DeepThink on and check that the log holds only the answers. If reasoning still leaks, take a 🔧 Snapshot.

## Done

<!-- Newest first. Earlier fixes are in CHANGELOG.md and GitHub issues #1 to #22. -->
