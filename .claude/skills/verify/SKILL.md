---
name: verify
description: Installs the btaudit CLI and runs it on the two committed backtest fixtures, checking the known-bad one is rejected (exit 1) and the fixed one passes (exit 0).
---

# Verify btaudit

No server: the app is the `btaudit` command (`backtest_audit.cli:main`).

1. Install into a venv (no lockfile; the package has no runtime dependencies):

   ```bash
   python -m venv .venv && . .venv/bin/activate && pip install -e ".[dev]"
   ```

   With uv: `uv venv && uv pip install -e ".[dev]" && . .venv/bin/activate`.

2. The known-bad artifact must be rejected:

   ```bash
   btaudit tests/fixtures/etf_prefix_2020-2024.json --no-color; echo "exit=$?"
   ```

   Expect `VERDICT: NOT TRUSTWORTHY  (2 blocking, 1 warning, 2 unjudged)` and `exit=1`.

3. The fixed artifact must pass:

   ```bash
   btaudit tests/fixtures/etf_current_2020-2024.json --no-color; echo "exit=$?"
   ```

   Expect `VERDICT: TRUSTWORTHY WITH CAVEATS  (0 blocking, 2 warning, 1 unjudged)` and `exit=0`.

4. Nothing to stop. Exit 2 from either run means the file could not be read
   or parsed, which is a bug in loading, not a finding.

`make dogfood` runs steps 2 and 3 without the output; `make check` adds ruff and pytest.
