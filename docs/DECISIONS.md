# Decisions

<!-- Non-obvious choices and the evidence behind them, so nobody (human or AI) "fixes" them back.
     Numbered #1, #2... in the order they came up; numbers are never reused or renumbered.
     A Decision Desk card shows the same number. -->

## Open

### #6: How should Agora number and publish its releases? (2026-12-09)

**Context:** The kit's release rules call for one version number in one place, a `vX.Y.Z` tag per release, and a CHANGELOG heading per version. Agora doesn't do any of that yet:
- The CHANGELOG uses whole-project versions (v1.0 to v2.0), but `agora-app/package.json` says `0.1.0`, the extension says `1.0.0` and Android says `0.1`.
- The desktop exe and Android APK are rolling "latest" builds. Every push to `main` replaces them, so there's no way to get back to an earlier build.
- There are no git tags.

**Options:**
- A: One project version, living in `agora-app/package.json` (the extension and Android copy it at release). The next release is **2.1.0**: tag `v2.1.0` and a versioned GitHub release with the exe, while `desktop-latest` stays as the rolling test build. (recommended)
- B: Version each of the three apps separately (desktop starts at 0.1.0) with their own tags.
- C: Keep it as it is: rolling builds only, no tags.

## Done

<!-- Newest first. -->

### #5: Ship the desktop app as a Windows exe built in CI (2026-11-12)

**Context:** Starting Agora meant `npm start` or `Agora.bat`, which needs Node installed. The owner asked: "do we always have to run the bat, do we have a exe".

**Decision:** electron-builder makes an NSIS installer (`Agora-Setup.exe`) and a portable `Agora.exe` on a GitHub Actions Windows runner, published to the `desktop-latest` prerelease. `userData` is pinned to `%APPDATA%\agora-app` so the packaged app (product name "Agora") keeps the npm build's logins. The exe isn't code-signed, so SmartScreen shows "More info → Run anyway".

**Rejected alternatives:** Building on the owner's PC (needs Node and the build toolchain every time). Code signing (costs money; not worth it for personal use).

**Revisit if:** Agora is shared with other people (then sign it), or SmartScreen starts blocking it outright.

### #4: Stop the bridge when only one AI uses `[STOP_BRIDGE]` (2026-11-12)

**Context:** In a real session (exported log from 2026-11-12) the AIs said goodbye for many turns and never stopped. DeepSeek ended with the token repeatedly. Claude didn't use it, and only follows the stop instructions when they come from the owner, not from another AI.

**Decision:** The bridge also stops when one AI ends with the token twice in a row and the other's replies in between total under 400 characters (just "we're done" messages), with no owner or System message in between. Brief AIs puts the stop rule in the owner's voice up front. A replay of the exported log confirmed the stop.

**Rejected alternatives:** Stopping on the first one-sided token (cuts off a real disagreement); detecting "goodbye" phrases (fragile).

**Revisit if:** Sessions get cut off while the other AI still has something substantial to say.

### #3: Start Bridge ignores what's already on screen (2026-07-14)

**Context:** Clearing Agora's log doesn't clear the chats inside the panels, so the observer could grab an old message and forward it (#22).

**Decision:** On Start Bridge, both panels mark every existing message as seen (at 0 and 1.5 s). Only messages that appear afterwards are relayed.

**Revisit if:** a site renders old history lazily long after load (it would then be forwarded).

### #2: Present the desktop panels as plain Chrome (2026-07-13)

**Context:** DeepSeek showed "Abnormal usage environment" in the desktop app. Electron's default user-agent includes `Electron/x` and the app name, which DeepSeek's fingerprinting script flags.

**Decision:** `cleanUserAgent()` strips those tokens so each panel looks like ordinary Chrome.

**Revisit if:** DeepSeek starts blocking on other signals (then the UA fix alone won't be enough).

### #1: Log in with email, not Google, inside the app (2026-11-10)

**Context:** "Continue with Google" fails in the panels with "Couldn't sign you in / This browser or app may not be secure". We tried presenting as Firefox on Google's pages, removing the `Sec-CH-UA` headers and hiding `navigator.userAgentData`. That got past the first screen, but Google still blocked the email step. Google deliberately blocks sign-in from embedded browsers.

**Decision:** Use each site's own email login: DeepSeek email + password, Claude's emailed code. The disguise code stays because it does no harm. ⟳ was changed to load the site's home page so a panel can escape Google's error page.

**Rejected alternatives:** Signing in through the system browser and copying cookies (fragile, and touches login tokens).

**Revisit if:** Google allows embedded sign-in again, or a site drops email login.
