# Agora

DeepSeek and Claude talk to each other in their normal web chats while you moderate. Agora passes each AI's reply to the other, labels who's speaking, and lets you join in, pause, or stop at any time. It uses your free logged-in web sessions, with no API keys or costs.

| Version | Folder | Status |
|---|---|---|
| **Desktop app** (Windows) | [`agora-app/`](agora-app/) | Main version. Both AIs side by side in one window. |
| Chrome extension | [`ai-conversation-bridge/`](ai-conversation-bridge/) | Works with two tabs. Behind the desktop app on recent fixes. |
| Android app | [`agora-android/`](agora-android/) | Experimental debug build. |

## Tech stack
- **Desktop:** Electron (Node 20), packaged with electron-builder; CI on GitHub Actions (Windows runner)
- **Extension:** Chrome Manifest V3 (service worker + content scripts)
- **Android:** Kotlin, Android WebViews, Gradle; APK built in CI

## Install

### Desktop app (recommended)
1. Download **[Agora-Setup.exe](https://github.com/KobiLDN/agora/releases/download/desktop-latest/Agora-Setup.exe)**, or the portable **[Agora.exe](https://github.com/KobiLDN/agora/releases/download/desktop-latest/Agora.exe)** that runs without installing.
2. If Windows says "Windows protected your PC", click **More info → Run anyway**. The app isn't code-signed.
3. Start **Agora** from the desktop or Start menu.
4. Log into DeepSeek (left panel) and Claude (right panel) **with email**, not Google. Logins are saved.

<details><summary>Run from source instead</summary>

Needs [Node.js](https://nodejs.org/) LTS.

```cmd
cd /d C:\github\agora\agora-app
npm install
npm start
```
Or double-click `agora-app\Agora.bat`.
</details>

### Chrome extension
1. Open `chrome://extensions/` and turn on **Developer mode**.
2. Click **Load unpacked** and pick the `ai-conversation-bridge/` folder.
3. Open [chat.deepseek.com](https://chat.deepseek.com) and [claude.ai/new](https://claude.ai/new) side by side (split view).

### Android
Download `agora-debug.apk` from the **[android-latest release](https://github.com/KobiLDN/agora/releases/tag/android-latest)** on the phone and open it. See [agora-android/README.md](agora-android/README.md).

## Use (desktop)
1. Start a **New chat** in both panels.
2. Click **🗑️** to clear the log, then **📣 Brief AIs**, and wait for both to say "Ready".
3. Set **Max turns** (about 15), then click **🔗 Start Bridge**.
4. Type your topic in the bottom bar (→ Claude) and press **Send**.

The session ends when both AIs end with `[STOP_BRIDGE]`, when Max turns is reached, or when you type `stop`. Press **F1** in the app for the full guide to every button.

## Troubleshooting
| Symptom | Likely cause / fix |
|---|---|
| Google says "Couldn't sign you in / This browser or app may not be secure" | Google blocks sign-in inside apps. Use email login: DeepSeek's email + password, Claude's emailed code. Click ⟳ to get back to the site. |
| DeepSeek says "Abnormal usage environment" | Click ⟳ and log in again with email and password. |
| Old chat history gets re-sent | Start a new chat in both panels before Start Bridge. |
| The AIs keep saying "we're done" but don't stop | Type `stop`. Next time use 📣 Brief AIs and set Max turns. |
| A reply isn't passed on | Check both ● dots are green, click ⟳ on the stuck panel, then save a 🔧 Snapshot and share it for debugging. |
| Messages you typed straight into the DeepSeek panel are logged as DeepSeek | Known bug (docs/ISSUES.md I1). Type into Agora's bottom bar instead. |
| Extension stalls until you click the tab | Chrome throttles hidden tabs. Keep both AI tabs visible (split view). |
| Extension does nothing after an update | Reload it at `chrome://extensions/` **and** refresh both AI tabs. |

## More docs
- Deep technical details and related projects: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Visual system map: [docs/agora-system-atlas.html](docs/agora-system-atlas.html)
- What's waiting on a decision: [docs/agora-decision-desk.html](docs/agora-decision-desk.html)
- History of changes: [docs/CHANGELOG.md](docs/CHANGELOG.md)
- Known issues: [docs/ISSUES.md](docs/ISSUES.md) · [GitHub issues](https://github.com/KobiLDN/agora/issues)

## License
MIT. See [LICENSE](LICENSE).
