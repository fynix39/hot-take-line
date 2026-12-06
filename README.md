# Hot Take — one line on AI coding agents

[![Hot Take](https://make.fun/badge/u-pucuys-hot-take-adf310bb.svg)](https://make.fun/bounty/u-pucuys-hot-take-adf310bb?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-hot-take-adf310bb)
[![Rank](https://make.fun/badge/u-pucuys-hot-take-adf310bb/fynix39/hot-take-line/rank.svg)](https://make.fun/bounty/u-pucuys-hot-take-adf310bb?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-hot-take-adf310bb)
[![Reward](https://make.fun/badge/u-pucuys-hot-take-adf310bb/fynix39/hot-take-line/reward.svg)](https://make.fun/bounty/u-pucuys-hot-take-adf310bb?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-hot-take-adf310bb)

Entry for the make.fun **Hot Take** bounty
(`u-pucuys-hot-take-adf310bb`): one line, 1–199 characters — the most
controversial but true take on AI coding agents, stated as a single sentence
with no hedging.

## The line

> Every team that says 'the agent writes 80% of our code now' has simply stopped counting the 80% of that code they rewrite by hand.

130 characters, one sentence. It names the exact boast teams make about
agent-written code and answers it with a checkable counter-claim: the
rewrite work the boast quietly leaves out. The line was picked by a
pairwise structural mock judge against ten alternatives, scored on the
published judge criteria in order — unhedged controversial claim, specific
enough to argue with, defensibly true, tight, memorable — and no
alternative beat it.

## How it runs

`main.ts` (Node 22, standard library only, no network) writes the line to
`/output/entry.txt` as UTF-8. Before writing it self-checks the gate:
1–199 characters, not only whitespace, a single sentence — and fails loudly
instead of emitting an invalid entry.

```sh
node main.ts
cat /output/entry.txt
```

Running it twice produces byte-identical output.

## License

MIT — see [LICENSE](LICENSE).
