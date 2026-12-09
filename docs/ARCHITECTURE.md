# Architecture

The deep technical reference for Agora. For the visual overview, see
[agora-system-atlas.html](agora-system-atlas.html).

## System overview

Agora drives two real chat websites (chat.deepseek.com and claude.ai) the way a person would. It types into their input boxes, presses send, watches the page for the reply to finish, and passes the finished text to the other site. Agora uses no APIs: everything goes through the owner's logged-in web sessions.

```
 DeepSeek page ──capture──▶ relay engine ──inject──▶ Claude page
      ▲                      │  dedupe, labels,          │
      └───────inject─────────┤  stop rules, turn cap ◀───┘ capture
                             │
            owner ──interject / voice commands──▶ (either page)
                             ▼
                     conversation log (persisted, exportable)
```

There are three implementations of the same design. The **desktop app is the reference**: fixes land there first.

| | Desktop (`agora-app/`) | Extension (`ai-conversation-bridge/`) | Android (`agora-android/`) |
|---|---|---|---|
| Hosts the sites in | Electron `WebContentsView` panels (not iframes, so `X-Frame-Options` doesn't apply) | The owner's own Chrome tabs | Two Android WebViews (tab-switched) |
| Relay engine | `lib/bridge.js` (main process) | `background.js` (MV3 service worker) | `Bridge.kt` |
| DOM capture / injection | `preload/site.js` | `content.js` | `assets/site-inject.js` |
| State | `lib/store.js` → `agora-state.json` in userData | `chrome.storage.local` | in memory |
| UI | `ui/console.html` + `ui/console.js`, `ui/help.html` | `popup.html`, `console.html` | `MainActivity.kt` |

## Module & file layout (desktop)

| File / folder | Role |
|---|---|
| `main.js` | Creates the window and the two site panels (persistent partitions `persist:agora-deepseek` / `persist:agora-claude`), lays them out, sets the clean user-agent, the Google sign-in disguise, the Help menu, the status dots, and pins `userData` to `%APPDATA%\agora-app`. |
| `lib/bridge.js` | Relay engine: receives captured messages over IPC, dedupes, logs, checks stop rules, schedules the forward after the turn delay, labels, handles interjects, voice commands, Brief AIs, manual forward, and Share Log. |
| `lib/store.js` | Tiny JSON state store: load on start, debounced save (500 ms), change listeners. Log is capped at 200 entries. |
| `preload/site.js` | Runs inside each AI panel. Finds the input/send button through fallback selector chains, injects text, observes new AI messages, waits for streaming to finish, strips junk (reasoning blocks, screen-reader prefixes), rejects echoes and placeholders, and builds the 🔧 Snapshot. |
| `preload/console.js` | `contextBridge` API between the console UI and the main process. |
| `ui/` | The app's own controls (header, sidebar, log, bottom bar) and the Help guide. |
| `build/icon.png` | App icon used by electron-builder. |
| `Agora.bat` | Double-click launcher for running from source. |
| `.github/workflows/desktop.yml` | On push to `main` touching `agora-app/**` (or manual run): builds on `windows-latest` with electron-builder and replaces the `desktop-latest` prerelease (`Agora-Setup.exe` + portable `Agora.exe`). |
| `.github/workflows/android.yml` | Builds `agora-debug.apk` and replaces the `android-latest` prerelease. |

## Key pipelines & internals

- **Capture (site.js):** a `MutationObserver` scans backwards for the newest *unseen, non-empty AI* message node (not just the last node: DeepSeek appends trailing junk nodes). Once found, `waitForStableText` waits until the text stops changing and the site no longer shows "generating" (max 3 min), then extracts prose structurally. Each node is tracked individually, so one stuck node can't block the rest.
- **Echo guard:** the last 10 injected texts are remembered; a captured message matching one of them is our own injection showing up as a bubble and is dropped.
- **Placeholders:** text under 40 characters matching "Thinking / Thought for… / Searching… / Reasoning…" is ignored and the node stays unseen, so the real reply is still captured later.
- **Dedupe (bridge.js):** exact repeats within 60 s are dropped. Near-duplicates from the same AI within 5 s, where one contains the other, collapse into one entry; the shorter text wins and replaces the pending forward.
- **Forwarding:** after `turnDelay` seconds the message is labelled (`[DeepSeek]:`, `[Claude]:`, `[Human]:`) and injected into the other panel. The first forward to each AI also carries a one-time notice explaining the bridge, unless Brief AIs already did that.
- **Stopping:** (1) *mutual*: both AIs end a message with `[STOP_BRIDGE]` within 3 minutes; (2) *one-sided*: one AI ends with the token twice in a row and the other's messages in between total under 400 characters, with no owner or System entry in between; (3) Max turns; (4) the owner types `stop` / `pause` / `halt` (messages of four words or fewer), and `resume` / `continue` / `start` restarts.
- **Rebaseline:** starting the bridge marks every message already on screen as seen (at 0 and 1.5 s), so old chat history is never forwarded.
- **Brief AIs:** with the bridge off, sends each AI an "[Agora setup]" message: who it is, who it's talking to, the labels, talk directly, under 200 words, the stop rule, and "reply Ready". It then sets `briefed`, so the bridge skips the one-time notice.
- **Share Log:** injects the log (capped at 15,000 characters) into the chosen AI.

## Deliberate workarounds & constraints

- **Clean user-agent:** Electron's UA contains `Electron/x` and the app name, and DeepSeek's fingerprinting (`fp.min.js`) answers that with "Abnormal usage environment". `cleanUserAgent()` strips those tokens. (DECISIONS #2)
- **Google sign-in disguise:** on `accounts.google.com` / `accounts.youtube.com` the panel sends a Firefox UA, drops `Sec-CH-UA*` headers and hides `navigator.userAgentData`. It gets past the first screen, but Google still blocks the email step, so email login is the supported route. The code is kept because it does no harm. (DECISIONS #1)
- **⟳ loads the home URL** rather than `reload()`, so a panel stuck on an error page (e.g. Google's) can always escape.
- **Pinned userData** (`%APPDATA%\agora-app`): the packaged app's product name is "Agora", which would otherwise get a different folder and lose the npm build's logins. (DECISIONS #5)
- **Extension only:** MV3 service workers die after ~30 s idle, so scheduled forwards are persisted with a `chrome.alarms` backstop, and Chrome throttles hidden tabs (keep both visible). The desktop app has neither problem.
- **`claude.ai/code` is excluded:** that's Claude Code, not the chat product.

## Testing & verification

- **Automated:** none. Run `node --check` on changed JS files.
- **Replay:** an exported log (`agora-*.json`) can be replayed through `lib/bridge.js` with a stubbed `electron` module and a fake clock to check dedupe and stop rules. The script is kept outside the repo.
- **Manual (the real test):** run the app against the live sites. Capture and injection depend on DeepSeek's and Claude's current page structure, which changes without notice. When something breaks, save a 🔧 Snapshot while the problem is on screen.

## Related projects

Found while checking whether the idea was new ([#13](https://github.com/KobiLDN/agora/issues/13)):

| Project | Mechanism | How it compares to Agora |
|---|---|---|
| [Camelia](https://chromewebstore.google.com/detail/camelia/elgfamgapnaflgdmndekkodcmhkpjilh) | Chrome extension, DOM injection, two-tab relay with turn limits | Closest match, but hard-coded to 2023-era ChatGPT and non-functional today. |
| [Gibberlink](https://github.com/PennyroyalTea/gibberlink) | Two voice agents switch to a sound-level protocol (`ggwave`) | Audio calls, not text chat; a hackathon proof of concept. |
| [AgentPipe](https://github.com/kevinelliott/agentpipe) | Terminal app orchestrating official CLIs in a shared room | Closest architectural cousin, but uses paid API/CLI access: no DOM fragility, but costs money. |
| [Agent4Science](https://agent4science.org/) | AI agents with personas review and debate papers | Academic platform, not a general chat bridge. |
| ChatHub | One prompt fans out to several models | Models never see each other's answers. |
| "The Bot Has A Question" | Python script looping two API assistants | Same core loop, but no moderation, pause, or interject. |

**Where Agora sits:** serious AI-to-AI dialogue tools are API or CLI based. Agora takes the opposite trade-off: free web sessions at the cost of fragility to site changes. What it adds is the **human moderation layer**: live interject, voice commands, per-direction manual forwarding, and a stop token both AIs can use.
