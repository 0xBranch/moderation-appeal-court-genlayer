# Moderation Appeal Court

Community moderation appeals ruled against frozen community rules by
GenLayer validator consensus, with searchable on-chain precedent.

**Live contract (Studio Next, chain 61997):** `0xf7e41BC7E4D41bF7Ac4E35e3f72adb90eB289fEB`
([explorer](https://explorer-studio-dev.genlayer.com/address/0xf7e41BC7E4D41bF7Ac4E35e3f72adb90eB289fEB))
**Demo:** https://0xbranch.github.io/moderation-appeal-court-genlayer/

## Problem
When a post is removed, the appeal goes back to the same moderators who
removed it, against rules that may have been edited since. There is no
neutral record and no precedent the next appellant can cite.

## How it works
1. **Register a community** — rules, one per line, frozen on-chain.
2. **File an appeal** — post URL, moderator's stated reason, appellant
   statement. Validators fetch the post live and rule UPHOLD / OVERTURN /
   UNCLEAR, citing the single rule that decides it.
3. **Challenge once** with new evidence, then **finalize**. Finalized
   rulings form a paginated precedent list per community.

Validators must agree on the ruling label; the cited rule and reasoning
are stored as evidence. Post content is fenced as untrusted data.

## Verified on-chain
- Deploy tx `0xbd431e95763cab3406b20bb34aeb3733f7adf0e0c4fc8dc129e8f6d749a3479f` (ACCEPTED)
- Community #1 registered; appeal #1 ruled **OVERTURN** citing rule 3, finalized as precedent

## Run locally
No build step: `python3 -m http.server`, open `index.html`. Reads call the
Studio Next RPC (`gen_call`) from the browser; writes connect an EVM
wallet, switch to chain 61997, and submit through the ConsensusMain
`addTransaction` entrypoint with a test-GEN fee deposit.

## Files
- `contract.py` — intelligent contract (one class, pinned runner)
- `index.html` — single-page app, hand-written GenLayer RPC + wallet client
