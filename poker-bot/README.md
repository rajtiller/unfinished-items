# Poker Bot

**Status on 2026-12-27: unfinished.** The unpushed work is saved in this folder as two patch files; it still needs to be pushed to the Poker-Bot repo.

- Code: https://github.com/johnhawver/Poker-Bot (a teammate's repo)
- Original chat: "Poker Bot branch setup"

## Do this first

- [ ] **Raj:** apply and push the two patches saved in this folder, [`raj.patch`](raj.patch) and [`raj-2.patch`](raj-2.patch), by following [APPLY.md](APPLY.md). GitHub has no `Raj` branch yet, and the interface proposal (`docs/proposals/interface_v2.md`) isn't on `main`. Until the branch is pushed, these two files are the only copy of that work on GitHub.

## What's left

- [ ] **Raj and the team:** review the interface proposal and its open questions in section 10.
- [ ] **Raj and the team:** confirm the arena rules: history format, pot definition, time limits, and where bots can write files.
- [ ] **Claude, after that:** update the adaptive bot, measure how exploitable the bots are, and run the known-opponent experiments.
