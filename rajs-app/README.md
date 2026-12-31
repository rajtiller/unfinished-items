# Raj's App

**Status on 2026-12-31: live and in use.** Notebook photos can be uploaded, read by Claude, checked line by line and filed into 13 directories.

An app that keeps journal entries of every kind: notes, habits, to-dos, lists and more.

- Code: https://github.com/rajtiller/rajs-app-claude (private). The live version comes from the branch `netlify-deploy-prep`, not `main`

## What's left

### High priority

- [ ] **AI, then Raj: all 13 categories in the symbol menu** on the notebook checking screen (Raj, Dec 31). Eight are missing: Story, Motivation, Goals, Questions, Ideas, Mental Models, Events and Decisions. Pick the top level first, then the sub-level, like L then A. Starts when Raj has finished checking his current pages. The plan is in the repo's issues.
- [ ] **AI, then Raj: start the AI from inside the app, with no chat needed** (Raj's idea, Dec 31). After uploading photos, he presses something like "Read now" and Claude wakes up and reads them.
  - Today it takes a chat, or a scheduled check a few times a day once that's switched on.
  - Build it for any AI job, not only photos. The fact-check checkbox needs the same thing.
  - Show what's happening in the app: waiting, reading, ready to check, or failed.
  - First idea to test: Claude's cloud scheduled tasks can also be started by an outside request, so the app's server could send one. That would use his Claude plan, not a charge per photo. Check the limits, and what happens when usage has run out.
  - Keep the key for that on the server, never in the browser. Only the signed-in owner can press it, and pressing twice must not start two jobs.

### Next

- [ ] **Raj, then Claude:** finish checking the first notebook page, then the next four. If they look good, switch on automatic reading.
- [ ] **AI:** keep the connector's tool list steady, so Raj rarely has to disconnect and reconnect it. A few general tools that new features plug into would do it.
- [ ] **AI:** turn sideways photos upright, and allow a page to be read again.
- [ ] **AI:** text typed while editing an entry is lost if another device changes that entry at the same moment.
- [ ] **Raj, then AI:** the fact-check checkbox. It needs a decision about cost.

### Older, may be out of date

- [ ] **Raj:** product decisions OD-1, 2, 3, 5 and 6 from the early design. Check whether the live version already settled them.

## Pick it up again

> Read the rajs-app folder in rajtiller/unfinished-items and the memory page in project-factory. Start with the high-priority item: open an issue with a short plan, build it with local data only, and ask Raj before anything goes live.
