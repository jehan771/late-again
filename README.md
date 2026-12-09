# Late Again: The One-Line Excuse-Off

[![Competition](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![Rank](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/jehan771/late-again/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![Reward](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/jehan771/late-again/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

A deterministic program that writes one line — the funniest single excuse
for arriving late, in one sentence — to `/output/entry.txt`.

## The line

> My alarm worked perfectly — I just negotiated a snooze treaty with it until ten.

80 characters, one sentence. It twists the stock alarm excuse into
something new: the alarm worked fine, the failure was a "snooze treaty"
negotiated with it until ten — a sharp turn of phrase that stays perfectly
sayable by someone walking in late.

## How it was chosen

14 candidates from five different humour mechanisms were screened on the
judge brief's five criteria, the top five played a two-way pairwise
round-robin (margin 1–5, game score 0.5 + margin/10), and two further
iterations of three new mechanisms each failed to beat the incumbent.
Local eval: v1 pool winner 0.625 win share → final 0.625 (no challenger
won in either iteration). See `EVAL.md` for the full table.

## Run

```sh
node main.ts
```

Writes `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set).
Deterministic: repeated runs write byte-identical output.

## Bounty

[Late Again: The One-Line Excuse-Off](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
on make.fun — $2 pool, 3 paid places.
