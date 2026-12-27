# Chess

**Status on 2026-12-27: engine PR #5 built and Codex-approved, blocked on CI test-count regex.**

A zero-dependency browser Chess game (ES modules + Node test runner, 2-player local and vs Alpha-Beta bot) built as the first real M6 project under Antigravity Project Factory.

- Code: https://github.com/rajtiller/chess (private) and `~/Antigravity Projects/Chess`

## What's left

- [ ] **Raj (or AI with approval):** approve updating `scripts/factory_gate.py` (`NODE_TEST_PATTERN` to match both `# pass` and Node spec reporter `ℹ pass`) or `factory.json` (`--test-reporter=tap`) on `main` in `rajtiller/chess`.
- [ ] **AI:** push the fix to `main`, re-run the `Factory Deterministic Gate` check on PR `#5`, and merge PR `#5` (`#1 [CHESS-001]`).
- [ ] **AI (Claude + Codex cloud):** automatically build, test, and review `#2 [CHESS-002]` (full rules/undo/draws), `#3 [CHESS-003]` (bot), and `#4 [CHESS-004]` (browser UI) sequentially as each PR merges (`Depends-on` gates are already wired).
- [ ] **Raj / AI:** merge PRs `#2`–`#4` (or authorize AI to merge clean PRs) and playtest `app/index.html` in the browser.

## What's done

- Project scaffolded with `lightweight` profile (`node --test`, 12-file PR cap, `Depends-on` + PR-merge auto-close dispatcher) and pushed to `rajtiller/chess` (`main` at `3ee4987`).
- Claude Code cloud routine (`Chess Factory Worker`) and Codex automatic PR review linked.
- Issues `#1`–`#4` created; `#1 [CHESS-001]` was picked up automatically by Claude Cloud in PR `#5` (`src/board.mjs`, `src/moves.mjs`, `tests/moves.test.mjs`).
- All 23 unit/perft tests in PR `#5` passed and Codex review completed with zero findings, but CI reported `Tests executed: 0` because Node on GitHub Actions prints `ℹ pass 23` instead of `# pass 23`. Issue `#1` was flagged `state:stale` + `needs:human`.

## Decisions already made

- Zero-dependency vanilla ES modules (`.mjs` in `src/`, browser UI in `app/`, tests in `tests/`) so the same code runs in browsers and `node --test` without `npm install`.
- Sequential `Depends-on` chaining (`#1` -> `#2` -> `#3` -> `#4`) so each task starts only after its dependency merges to `main`.

## Uncommitted or unpushed work

- None locally (`~/Antigravity Projects/Chess` is clean on `main` at `3ee4987`, synced with `origin/main`).
- Pending PR `#5` (`[CHESS-001]`) is open on GitHub awaiting the CI reporter regex fix on `main`.

## Pick it up again

> Read the chess folder in rajtiller/unfinished-items. Fix the Node test-count regex (`ℹ pass` vs `# pass`) in rajtiller/chess (`main`), re-run CI on PR #5, merge it if green, and continue letting #2-#4 run through Project Factory.
