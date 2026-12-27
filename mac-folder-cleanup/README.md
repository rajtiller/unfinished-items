# Mac folder cleanup

**Status on 2026-12-27: first batch done, second batch not started.** From the Mac session's report at 11:38 AM.

Moving Raj's local projects into `~/Source/Vibecoded Projects`. There's no repo for this.

## Done

Line-Drawing-Lukas-Game, SpotifyMuse, Beyond-Balderdash-v2, Monikers-v2 and ai-code-reviewer moved, and each one matched its state from before the move. The log, checks and undo script (`undo-batch1.sh`) are in `~/Source/Vibecoded Projects/.reorg-logs/`.

## What's left

- [ ] **Raj:** restore Line-Drawing's deleted `.gitignore`, unless deleting it was intentional. In that folder: `git restore .gitignore`
- [ ] **Raj:** decide whether to keep SpotifyMuse's changed `package-lock.json`.
- [ ] **Raj:** run `git pull` in Beyond-Balderdash-v2. The Mac copy looked older than GitHub.
- [ ] **Raj:** back up projects that aren't fully on GitHub: `dep-graph` and the Antigravity copy of Project Factory have no remote, and `sequence-visualization` has 35 uncommitted changes and 4 unpushed commits.
- [ ] **Raj, then Claude on the Mac:** approve and move the second batch.

## Second batch

From a December 21 scan, so scan again before moving anything.

- **Simple:** Chess, pf-cloud-sandbox, Heardle-v2 and dep-graph.
- **Needs care:** Project Factory. It has 26 worktrees to repair and a background watchdog job that points at the old folder.
- **Decide first:** the 12 React apps (some have uncommitted work), Project-Creator (its scripts expect the old layout), and a duplicate copy of playground.
