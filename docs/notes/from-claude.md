# Notes from Claude

<!-- Claude's handover file. Each AI writes ONLY to its own docs/notes/from-<ai>.md.
     The TOP entry is always the current handover. Picked up when the owner says "sync". -->

## 2026-12-09: Brought Agora in line with the default-documentation kit
- **Done:** "check default docs" on branch `claude/new-session-xmwji1` (not merged to `main`).
  - Added `AGENTS.md`, `CLAUDE.md`, a root `.gitignore` (ignores `chats/` and exported logs) and an MIT `LICENSE`.
  - Moved `CHANGELOG.md` to `docs/` and added an Unreleased section for the November work.
  - Rewrote `README.md` as a simple overview.
  - Created `docs/ARCHITECTURE.md`, `DECISIONS.md` (#1 to #5 done, #6 open), `ISSUES.md` (I1 to I3), the Decision Desk and the System Atlas.
- **Skipped:**
  - `docs/MANAGER.md`: only one AI works on Agora.
  - `docs/RUNBOOK.md`: Agora has no live service, scheduled jobs or keys; CI builds are rebuildable.
- **Desk / records updated:** Decision #6 (version scheme) and issues I1 to I3 put on the Desk. Test card for the November desktop build.
- **Waiting / next:** Owner to review the branch before it goes to `main`. A push to `main` touching `agora-app/` rebuilds the public exe.
- **Open for owner:** Desk cards 1 to 4.
