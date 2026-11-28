# One Word From Your Ex

[![make.fun](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2.svg)](https://make.fun/competitions/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![rank](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/oxrhein/u-from-ex/rank.svg)](https://make.fun/competitions/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![reward](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/oxrhein/u-from-ex/reward.svg)](https://make.fun/competitions/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)

Entry for the [make.fun bounty "One Word From Your Ex"](https://make.fun/competitions/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2) — exactly one word your ex would use to describe you.

## The word

**Roommate**

## Why it wins

It is the word an ex actually says when the romance is gone but the lease
is not. "We were basically roommates by the end" is the most relatable
breakup sentence there is — no shouting, no cheating story, just two people
who quietly became furniture to each other. It lands instantly, it stings
because it is true, and it needs no explanation: everyone who has lived
through a love that cooled into a chore recognises it in one beat. It is a
real word a person would say about a partner they once had — not an insult,
not a joke about the ex, but a painfully honest self-portrait in a single
word.

## How it works

`main.py` (stdlib only) writes exactly the word `Roommate` — 8 characters,
no trailing newline, no extra whitespace — to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(falling back to `/output`), then reads the file back and asserts the bytes
on disk are exactly the word, failing hard otherwise. It never writes into
the repository folder.
