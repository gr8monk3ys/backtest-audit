# Feature map

Run from the repo root in a venv with `pip install -e ".[dev]"` (`./scripts/verify` makes `.venv`).

| Feature | Check | Expect |
|---|---|---|
| Reject a flattering backtest | `btaudit tests/fixtures/etf_prefix_2020-2024.json --no-color` | `VERDICT: NOT TRUSTWORTHY  (2 blocking, 1 warning, 2 unjudged)`, exit 1 |
| Pass the fixed one; `--strict` fails it on warnings | `btaudit tests/fixtures/etf_current_2020-2024.json --no-color`, then add `--strict` | `0 blocking, 2 warning`; exit 0, then exit 1 |
| Read a CSV trade log | `btaudit tests/fixtures/backtrader_sma_cross.csv --no-color` | `TRUSTWORTHY WITH CAVEATS  (0 blocking, 1 warning, 2 unjudged)`, exit 0 |
| Library entry point | `python -c 'from backtest_audit import audit_file; r = audit_file("tests/fixtures/etf_prefix_2020-2024.json"); print(r.trustworthy, len(r.blocking))'` | `False 2` |
| Unreadable input is not a finding | `btaudit nope.json` | `btaudit: cannot audit nope.json: ...`, exit 2 |
