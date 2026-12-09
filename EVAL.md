# LOCAL EVAL — Late Again (u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

Label: LOCAL EVAL (judge proxy by the builder). NOT a DEV/server score —
the bounty runs blind rounds; no live dev score exists before submit.

## Method
- 14 candidates from 5 humour mechanisms: alarm twisted into a negotiation
  (L1, L5, L11, L13), object rebellion (L3, L6, L7, L12), stock transport
  twisted new (L2, L4, L8), deadpan confession (L10), chain of small sabotage
  (L3, L9, L14).
- Rubric screen: 1–5 on the judge brief's 5 criteria in order, weights
  5,4,3,2,1 (max 75). Top 5 to round-robin.
- Round-robin pairwise, both orders (symmetric assumption — text judge),
  margin 1–5, game score 0.5 + margin/10 for the winner. Win share = mean.
- Iteration: 3 new mechanisms per iteration vs incumbent; adopt only if a
  challenger wins head-to-head. Stop after 2 iterations with no improvement.

## Rubric (max 75)
| id | score | line |
|----|-------|------|
| L1 | 69 | My alarm went off, I turned it off, and then I negotiated with myself until noon. |
| L11 | 69 | My alarm worked perfectly — I just negotiated a snooze treaty with it until ten. |
| L4 | 68 | The bus came, the bus left, and I was still arguing with the ticket machine. |
| L5 | 66 | I set three alarms; all three conspired to let me sleep in. |
| L10 | 66 | I woke up on time, got dressed, then sat down 'for one minute' and lost an hour. |
| L7 | 65 | Traffic didn't stop me — my own front door did, when the lock took the day off. |
| L3 | 64 | I left on time, but my keys hid, my shoes vanished, and my door forgot how to lock. |
| L2 | 63 | Traffic was fine; my neighbour's parrot held me hostage at the door. |
| L6 | 63 | I was ready at eight, then my cat sat on my shoes and refused all negotiations. |
| L8 | 63 | My Uber driver went to the wrong city, and honestly, so did I. |
| L9 | 63 | I left early, then spent twenty minutes convincing my dog the car wasn't a trap. |
| L13 | 62 | My alarm rang, I snoozed it once, and woke up in a different timezone of my own making. |
| L12 | 61 | The bus was on time; I was not, because my shoelaces tied themselves into a protest. |
| L14 | 56 | The elevator broke, the stairs were shut, and gravity filed a complaint. |

## Round-robin top 5 (win share)
- L11: **0.625** — beats L1 m1, L4 m2, L5 m1, L10 m1
- L1: 0.575 — beats L4 m2, L5 m1, L10 m1
- L4: 0.450 — beats L5 m1, L10 m1
- L10: 0.450 — beats L5 m1
- L5: 0.400

v1 pool winner: **L11 @ 0.625**. "Snooze treaty" is the sharpest turn of
phrase in the pool — it twists the stock alarm excuse into something new
while staying perfectly sayable by someone walking in late.

## Iteration 1 vs L11 (0/3 won)
- M1 (front door's lock jammed, locksmith was later than I was): loses m1 — second-hand twist.
- M2 (woke at seven, left at eight, arrived at ten because my couch filed for custody): loses m1 — "bed won't let me leave" trope.
- M3 (traffic moving; my street closed for a parade nobody told me about): loses m1 — less sharp than "snooze treaty".

## Iteration 2 vs L11 (0/3 won)
- N1 (alarm and I had a rematch; it won on points): loses m1 — close, but "treaty" is more specific to snoozing.
- N2 (morning went exactly as planned, just two hours later than planned): loses m2 — deadpan, mild laugh.
- N3 (keys in yesterday's coat, coat in the car, car locked): loses m1 — charming chain, single sharp phrase wins.

## Freeze
Two consecutive iterations with no improvement → **final line = L11** (80 chars).
v1 (0.625) vs final (0.625): same line; the maximise loop confirmed it against
6 further mechanisms. Reproduce: `python3 ../local-eval.py`.
