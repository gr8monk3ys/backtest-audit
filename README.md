# backtest-audit

Checks a backtest's trade log for defects that inflate its results: uncovered
shorts, missing costs, exits that never ran.

![btaudit reading a real trade log: position awareness and short accounting fail, two checks are marked unjudged, and the verdict is NOT TRUSTWORTHY](docs/audit-run.png)

The run above is a real one. It claimed +53% with a 7% max drawdown. After the
bugs behind it were fixed, the same strategy made +16% while SPY made +95%.

(Summary lines only. The full output adds an explanation and a remedy under each
finding.)

## Quick start

```bash
pip install git+https://github.com/gr8monk3ys/backtest-audit
btaudit results.json
```

Python 3.10 or newer, no dependencies. It is not on PyPI; the package of that
name there is an unrelated project.

It reads JSON or CSV from any framework that can export its fills. The minimum
is a symbol, side, quantity, price and timestamp. Column names are matched
loosely, so `Fill Price`, `fill_price` and `avg.price` all work.

| Exit code | Meaning |
|---|---|
| `0` | Nothing blocking |
| `1` | A blocking finding, or an empty log that no check could judge |
| `2` | The file could not be read or parsed |

`--strict` makes warnings fail too. `--json` prints findings for a machine.
`--html out.html` writes a one-file report you can send to someone:

![The HTML report for the same run, with a red verdict and one card per check, each failing card saying what is wrong and what to do](docs/audit-report.webp)

## What it checks

| Check | Catches |
|---|---|
| **Trade log sanity** | Fills at a price of zero or less (or not a number), zero-quantity fills, exact duplicate fills, timestamps out of order. |
| **Position awareness** | Fills that add to a position the run already held. Usually the strategy cannot see its own book, so its size and exposure are accidental. |
| **Exit reachability** | Exits that only happen on the last bar. The harness closed everything at the end, so the exit rule never ran and the backtest measured buy-and-hold. |
| **Short accounting** | Shorts opened and never covered. If the engine credits the sale and books no liability, that cash is invented. |
| **Exposure comparability** | A partly deployed book compared to a fully invested benchmark. A shallow drawdown is usually idle cash. |
| **Cost realism** | Same-day round trips at an identical price with no fees. |
| **P&L reconciliation** | An equity curve that climbs far more than the closed trades realise. |
| **Statistical significance** | A Sharpe or win rate quoted on fewer than 50 round trips. |

A check with too little to go on is reported as **unjudged**, never as a pass.
A silent skip reads as approval.

## Where the checks come from

Four defects in one real
[strategy repo](https://github.com/gr8monk3ys/trading-bot), all of them
flattering:

- A position lookup that always returned `None`, so the strategy bought names it
  already held and could never exit them.
- Naked shorts that booked no liability, inventing about $83k of cash.
- Sizing off *remaining cash*, which left the book about 25% deployed while it
  was compared to a benchmark that was 100% invested.
- Exit logic in a method the engine never called.

This tool finds two of the four from the trade log alone, and marks a third
unjudged when the file does not report exposure. The before and after files are
both in [`tests/fixtures`](tests/fixtures), and the build fails unless the first
is rejected and the second passes.

## In CI

```yaml
- uses: gr8monk3ys/backtest-audit@v1
  with:
    path: results/backtest.json
    strict: true          # optional: warnings fail too
    html: audit.html      # optional: report to upload as an artifact
```

The report goes into the run summary, and the build fails on anything blocking.

## As a library

```python
from backtest_audit import audit_file

result = audit_file("tests/fixtures/etf_prefix_2020-2024.json")
for f in result.blocking:
    print(f.title, "-", f.summary)
```

```text
Position awareness - 18 of 38 fills (47%) added to a position the run already held, across only 4 genuine entries
Short accounting - 3 short position(s) are never covered: EFA, IWM, SPY
```

<details>
<summary>Input format in full</summary>

- JSON is either `{"trades": [...]}` or a bare list. `fills`, `orders` and
  `transactions` also work as the key.
- Sides can be `BUY`, `long`, `1` and the like. A signed quantity is read as a
  size; the side column decides direction.
- `exposure.avg_gross_exposure` enables the exposure check.
- `fees` sharpens the cost check.
- `equity_curve` plus a `pnl` on each trade enables the P&L reconciliation.
- A [backtrader](https://github.com/mementum/backtrader) export with its own
  column names loads as is. One is committed as a regression fixture.

</details>

## What it cannot see

It audits the file, not your code. Look-ahead bias in a feature, survivorship
bias in a universe and parameters fitted on the test set are all invisible to
it. A pass means the log is consistent with itself. It does not mean the
strategy works.

## Development

```bash
pip install -e ".[dev]"
make check    # ruff, pytest, and the run against both real files
```

## Licence

[MIT](LICENSE). Made by [Lorenzo Scaturchio](https://lscaturchio.xyz).
