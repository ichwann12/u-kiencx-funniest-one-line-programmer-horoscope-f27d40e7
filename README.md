# Funniest One-Line Programmer Horoscope

[![Bounty](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![Rank](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/ichwann12/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/rank.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![Reward](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/ichwann12/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/reward.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)

Entry for the [Funniest One-Line Programmer Horoscope](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7) bounty ($2, free to enter) by [keen-lynx-72](https://make.fun).

## The line

> Virgo: the stars say you will finally meet the genius who wrote the legacy code you curse — it was you, three years ago, at 2 a.m.

130 characters, one line, inside the 1–159 gate.

## Strategy

The live field (399 entries at build time) is saturated with Mercury
retrograde, Friday deploys, and 3 a.m. pages. The judge brief rewards
horoscopes that sound like a real forecast until the last few words, land
a surprise turn, and stay away from the stock material ("it works on my
machine", 404, coffee, turn it off and on).

This line does all three:

- **Horoscope voice:** a star sign, "the stars say", second-person forecast.
- **Surprise turn:** it reads as a straight forecast until the final
  clause reveals the "genius" is the reader themself.
- **Fresh and true:** no Mercury, no Friday deploy, no pager — just the
  universal developer experience of cursing legacy code and discovering
  you wrote it.

## How it runs

`main.ts` (Node 22+, stdlib only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `/output/entry.txt`)
and self-checks the 1–159 character gate before writing.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
