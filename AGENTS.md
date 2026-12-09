# AGENTS.md

**First, follow the shared rules:** `C:\ai\Programs\default-documentation\RULES.md`
(in a cloud session: `RULES.md` in the GitHub repo `KobiLDN/default-documentation`). They define
"update", "sync", "apply default docs", the Decision Desk and System Atlas, and the folder rules.
Where this file says something different, this file wins for this project.

Read `README.md` for the overview and `docs/ARCHITECTURE.md` for deep technical details.

## Project facts
- Agora relays a conversation between the DeepSeek and Claude **web chats**, with the owner moderating. Three versions share one design:
  - `agora-app/`: Electron desktop app (Node 20, Windows). This is the one the owner uses. Entry: `main.js`; relay: `lib/bridge.js`; DOM logic: `preload/site.js`.
  - `ai-conversation-bridge/`: Chrome MV3 extension. Entry: `background.js` (relay), `content.js` (DOM).
  - `agora-android/`: Kotlin + WebViews. Entry: `MainActivity.kt`, relay `Bridge.kt`, DOM `assets/site-inject.js`.
- Owner's checkout: `C:\github\agora` (Windows). Exports and debug snapshots go to `C:\github\agora\chats` (git-ignored).
- Decision Desk: `docs/agora-decision-desk.html` · System Atlas: `docs/agora-system-atlas.html`
- Cloud preview (private artifacts, republish to the **same** link after each change): [Desk](https://claude.ai/artifact/E9GuWzB7GDrsdq3W76fkvT) · [Atlas](https://claude.ai/artifact/9gkvd6LgN6j3cKC3s968iQ). Both pages start dark (`data-theme="dark"`).
- Version lives in: `agora-app/package.json` (desktop), `ai-conversation-bridge/manifest.json`, `agora-android/app/build.gradle.kts`. One project-wide scheme is open: Decision #6.

## Rules
- Pushing `agora-app/**` to `main` rebuilds and replaces the public `desktop-latest` exe release (same for Android). Work on a branch and push to `main` only when the owner says, because main is effectively a deploy.
- Fix DOM/relay logic in all three versions, or log an issue for the ones skipped, because they share logic and silently drift (docs/ISSUES.md I2).
- Don't remove `cleanUserAgent()` in `main.js`, because DeepSeek blocks Electron's default UA with "Abnormal usage environment" (Decision #2).
- Don't change the `userData` path (`%APPDATA%\agora-app`), because it holds the saved logins for both the npm and exe builds (Decision #5).
- Keep the `[STOP_BRIDGE]` token, the Brief AIs text and `ui/help.html` in step: change one, check the others.
- Tell the owner to use email login, not Google: Google blocks sign-in inside embedded panels (Decision #1).
- For the owner: give clickable links, and Windows `cmd` steps starting from `C:\` with `cd /d`.

## Commands
- Run desktop: `cd agora-app && npm install && npm start` (or double-click `agora-app\Agora.bat`)
- Build exe: `cd agora-app && npm run dist` (Windows), or let CI do it (`.github/workflows/desktop.yml`)
- Check: `node --check` on changed JS. There's no automated test suite, and capture/relay behavior can only be verified in the real app against the live sites.

## Privacy / safety
- Never commit `chats/`, exported logs (`agora-*.md/json`) or debug snapshots: they contain real conversations.
- Site logins live only in the Electron partitions under `%APPDATA%\agora-app`; nothing here holds API keys.
