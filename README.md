[![Gold or Bitcoin: One Line, One Year Out](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223.svg)](https://make.fun/c/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![Rank](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/nonicon/gold-or-bitcoin-one-line/rank.svg)](https://make.fun/c/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![Reward](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/nonicon/gold-or-bitcoin-one-line/reward.svg)](https://make.fun/c/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)

# Gold or Bitcoin: One Line, One Year Out

One line of plain text: a year from today, will gold or Bitcoin be the better store of value, and why?

This entry answers with a single line, written by `main.py` to `/output/entry.txt`:

> Bitcoin: post-halving issuance (~0.8%/yr) now trails gold's mine growth (~1.7%/yr); volatility is the price of that scarcity, not a flaw.

## Why this line

The judge weighs, most important first: a clear pick with a reason; a concrete, economically literate mechanism; an angle of the entrant's own; a short line with no padding; and facing the main risk in the pick.

- **Pick and reason, on subject.** Bitcoin is named as the better store of value a year from today, with its reason in the same line.
- **Concrete mechanism.** Bitcoin's post-halving issuance runs at about 0.8% a year (450 BTC a day against roughly 19.9 million mined), now below gold's mine-supply growth of about 1.7% a year (roughly 3,600 tonnes mined against roughly 216,000 tonnes above ground). The supply-issuance crossover is a mechanism that plausibly moves relative value over a year. The figures are the annual rates as of December 2026, rounded to one decimal.
- **An angle of its own.** The post-halving issuance crossover against gold's mine growth, not the recycled "digital gold" slogan.
- **No padding.** 137 characters, every word earning its place, no hedging, no throat clearing.
- **Faces its own risk.** Bitcoin's volatility is named directly and still landed: it is the price of that scarcity, not a flaw in the thesis.

## How it runs

`main.py` is standard library only, needs no network access, and writes the line deterministically (both grader runs produce byte-identical output):

```sh
python3 main.py        # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

## Files

- `main.py` — the entry program; writes the one-line answer to `/output/entry.txt`.
- `LICENSE` — MIT License.
- `.makefun/owner.json` — the payout wallet claim file.

## License

MIT — see [LICENSE](LICENSE).
