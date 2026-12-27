# Letter Rip

**Status on 2026-12-27: built and pushed, not online.**

A live party game for 2 to 10 phones. Say a word that fits the category out loud, rip off its first letter, and beat the clock. It's an original game inspired by Tapple, with its own name, look and categories.

- Code: https://github.com/rajtiller/letter-rip
- Original chat: https://claude.ai/code/session_01NWYWeTjgxnvqo5N4NLJ6JL (opens only for Raj)

## What's left

- [ ] **Raj:** add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` on the [Actions secrets page](https://github.com/rajtiller/letter-rip/settings/secrets/actions). They're the same two that Beyond Balderdash uses. GitHub won't show old values, so if the token wasn't saved, make a new one in Cloudflare from the **Edit Cloudflare Workers** template.
- [ ] **Raj or Claude:** run the [Deploy game server](https://github.com/rajtiller/letter-rip/actions/workflows/deploy-server.yml) workflow. The first run shows as a success, but it **skipped the deploy** because the secrets were missing.
- [ ] **Claude:** check that the address in the deploy log matches `NEXT_PUBLIC_PARTYKIT_HOST` in `netlify.toml`. It's set to `letter-rip.raj-tiller-0f6.workers.dev`, a guess based on the Balderdash address.
- [ ] **Raj:** import the repo at https://app.netlify.com/start and leave the build settings as they are. Rooms won't work until the game server is up.
- [ ] **Raj:** play a real game on real phones. So far it has only been tested in desktop browsers at phone sizes.

## What's done

- Rules, room server, lobby (3-letter code, QR code, share link), game screens, sounds and host settings.
- 19 rules tests pass, locally and on GitHub.
- A full four-player game was played locally against the real server code, including a challenge, a refresh mid-turn, a rematch and the host leaving. No browser errors.

## Decisions already made

- Players say the word and tap its letter. There's no typing.
- Bad answers are settled by a group vote. A tie means the answer counts.
- Hosting matches Beyond Balderdash: website on Netlify, game server on Cloudflare.
- No bots, since the game relies on saying answers out loud.
- The 10-second timer is our own default. The original game's timer length was never confirmed.

## Pick it up again

Once the secrets are in, tell Claude:

> Read the letter-rip folder in rajtiller/unfinished-items. The Cloudflare secrets are added. Deploy the game server, check its address, and help me finish the rest of the list.
