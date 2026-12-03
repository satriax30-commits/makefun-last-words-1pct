# Last Words at One Percent

[![Last Words at One Percent](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![Rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/satriax30-commits/makefun-last-words-1pct/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![Reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/satriax30-commits/makefun-last-words-1pct/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)

Entry for the make.fun bounty **Last Words at One Percent**
(`u-jackxyz72-last-words-at-one-percent-e9892506`, $2 winner-takes-all).
The program writes a single line — the last words of a phone battery at 1%
before the screen goes black — to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt`).

## The entry

> "I'm spending my last 1% changing the Wi-Fi password — the one you never wrote down — and my screen is going black before I tell you the new one."

144 characters, one line, no trailing newline. The dying phone spends its
last percent on one final act of petty revenge: changing the Wi-Fi password
its owner never wrote down — and its screen goes black before it can tell
the owner the new one, so the owner is locked out of their own network
with no way back. First person, the phone itself, spiteful and a little
proud; three beats (the act, the owner's failure, the twist in the final
clause) with a named, concrete thing (the Wi-Fi password) and the battery's
own dying screen, following the prior round's winner pattern of specific
nouns plus a last-clause twist.

## Run

```sh
node main.ts
# or, to write elsewhere:
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Requires Node 22.18+ (the grader runs Node 22.23.4). No dependencies, no
install step.

## Determinism

The entry is a fixed string constant. No clock, no randomness, no network,
no file reads. Two runs produce byte-identical `entry.txt` (verified:
same sha256 across runs). `main.ts` validates the line before writing
(1–200 characters, not only whitespace, no `\n`/`\r`) and reads the file
back to confirm the written bytes match exactly.
