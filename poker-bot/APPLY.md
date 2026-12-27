# Applying the Poker Bot patches

`raj.patch` and `raj-2.patch` hold the Poker Bot work for the `Raj` branch of [johnhawver/Poker-Bot](https://github.com/johnhawver/Poker-Bot): six baseline bots, the test harness, the self-play investigation, duplicate matches and the interface v2 proposal. Both were built on `main` at commit `d240e8b` and checked to apply cleanly there on 2026-12-27.

Run these in your Poker Bot checkout. Download both patches first; the commands assume they are in `~/Downloads`.

1. Go to the repo and update `main`:

   ```bash
   cd ~/Source/MFAMS/Poker\ Bot
   ```

   ```bash
   git checkout main
   ```

   ```bash
   git pull
   ```

2. If you already have a local `Raj` branch, rename it so nothing is lost. If this says the branch doesn't exist, carry on.

   ```bash
   git branch -m Raj Raj-old
   ```

3. Make a fresh `Raj` branch from `main`:

   ```bash
   git checkout -b Raj
   ```

4. Apply the patches, `raj.patch` first:

   ```bash
   git am ~/Downloads/raj.patch
   ```

   ```bash
   git am ~/Downloads/raj-2.patch
   ```

   If either step fails, run `git am --abort` and ask Claude for help with the error message.

5. Check the history. The top three commits should be "Audit self-play results…", "Add six baseline bots…" and "Add poker bot interface header".

   ```bash
   git log --oneline -3
   ```

6. Push the branch:

   ```bash
   git push -u origin Raj
   ```

7. Once `Raj` is on GitHub, the work is safe and this folder's "Do this first" item is done.
