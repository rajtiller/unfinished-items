# Antigravity Project Factory

**Status on 2026-12-27: M0–M5 complete and M6 tooling built; waiting on real-project onboarding and one CI template fix.**

An independent, Mac-off autonomous software development factory built around GitHub Actions deterministic gates, Claude Code Cloud Routines, Codex Cloud PR Review, and local Antigravity tooling (`~/Antigravity Projects`). Distinct from the older legacy `rajtiller/project-factory` repo.

- Code: `~/Antigravity Projects/Project Factory` (isolated local Git repo on `master`, no remote configured)

## What's left

- [ ] **AI:** fix `NODE_TEST_PATTERN` in `templates/ci/factory_gate.py` (and/or `--test-reporter=tap` in `templates/ci/factory_init.py`) so `node --test` spec output (`ℹ pass N`) is counted accurately across M6 JS/browser projects, plus add a regression test.
- [ ] **AI:** fix `#1 [CHESS-001]` / PR `#5` in `rajtiller/chess` to validate end-to-end M6 multi-project operation on a live project.
- [ ] **Raj:** decide when/whether to onboard existing projects (such as Playground or Raj's App) into `~/Antigravity Projects/` using `factory_init.py`.
- [ ] **Raj:** decide later if you want to connect a private GitHub remote to back up `~/Antigravity Projects/Project Factory` (kept local-only by decision `D-001`).

## What's done

- **M0–M1:** Isolated workspace created; legacy repos inspected read-only; Antigravity and subscription quotas researched (`research/01`–`04`).
- **M2–M4:** Deterministic CI test/scope gates, bounded `@codex review` fix loop, and zero-touch dispatch verified on `rajtiller/pf-cloud-sandbox`.
- **M5:** Live `factory-stop` kill-switch test passed and 48-hour Mac-off reliability trial completed (`6/6` tasks merged via PRs `#22`–`#27`, `128/128` sandbox tests + `25/25` meta-tests passing, post-expiry cutoff verified). Sandbox `pf-cloud-sandbox` is finished with 0 open issues/PRs.
- **M6:** Built `lightweight`/`production` profiles, `factory_init.py`, `quota_advisor.py`, `Depends-on` gating, PR-merge chaining, and stale-review detection (`35/35` unit tests passing in `Project Factory`).

## Decisions already made

- Option C-Lite architecture (`D-003`): GitHub Actions deterministic control plane + Claude Pro cloud routines + ChatGPT Plus Codex review + local Antigravity (`$0` extra spend).
- Deterministic code enforcement (`D-002`): zero-test exits, scope boundaries, protected control-plane files, and round caps are enforced by scripts rather than prompts alone.
- Keep local `~/Antigravity Projects/Project Factory` isolated without a Git remote until Raj explicitly approves publishing (`D-001`).

## Uncommitted or unpushed work

- Clean working tree on local branch `master` (`d18554f`), **all commits are local-only / unpushed** because no Git remote is configured by design (`~/Antigravity Projects/Project Factory`).

## Pick it up again

> Read the antigravity-project-factory and chess folders in rajtiller/unfinished-items. Fix the Node test-count regex in ~/Antigravity Projects/Project Factory/templates/ci/factory_gate.py with a unit test, apply the same fix to rajtiller/chess to unblock PR #5, and report status.
