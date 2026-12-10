# MarketPulse - Team G03-T99

MarketPulse compares one instrument with its benchmark over the same period and frequency,
and shows the same result in the terminal and in a Dash dashboard.

## Market configuration

| Field      | Value                              |
|------------|------------------------------------|
| Instrument | AAPL - Apple Inc.                  |
| Benchmark  | SP500 - S&P 500                    |
| Lookback   | 1 month                            |
| Interval   | Daily                              |
| Provider   | Bloomberg stage - APPROVED_SAMPLE  |

**APPROVED_SAMPLE is not LIVE Bloomberg.** Data comes from the instructor-approved sample
`data/sample/bloomberg_reference_sample.json`. These are teaching values, not real market data.

Other providers available via the `PROVIDER` constant in `src/main.py`:
`yahoo` (Yahoo Finance via yfinance, needs internet) and `csv` (`data/sample/prices.csv`).

## Installation

Python 3.10+ required.

```bash
git clone https://github.com/HugoYahh/esilv-marketpulse-g03-t99.git
cd esilv-marketpulse-g03-t99
python3 -m venv .venv          # macOS/Linux: use python3 to create the venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

## Run

From the repository root, with the venv activated:

```bash
python src/main.py        # terminal
python src/dashboard.py   # dashboard on http://127.0.0.1:8050
```

Expected result:

```text
Provider             : Bloomberg stage - APPROVED_SAMPLE
AAPL period return   : +6.48%
SP500 period return  : +2.15%
Relative performance : +4.33 percentage points
```

## Architecture

```text
src/
├── main.py                   build_market_snapshot() + terminal
├── analytics.py              alignment, period return, base 100, relative performance
├── dashboard.py              Dash presentation only
└── providers/
    ├── yahoo_provider.py     Yahoo Finance -> canonical rows
    └── bloomberg_provider.py Bloomberg stage -> canonical rows
```

```text
providers -> canonical rows -> analytics.py -> build_market_snapshot() -> terminal / Dash
```

`dashboard.py` never calls a provider and never recomputes a result: it only reads the snapshot.

## Environment constraints

- LIVE Bloomberg needs the instructor-approved environment: not configured here.
- The `yahoo` provider needs internet access.
- On macOS, `python` only exists inside the venv: create it with `python3`.
- The dashboard is a local dev server, not a deployment.

## Evidence

One folder per TD in `evidence/docs/` (e.g. `TD11_EVIDENCE_HugoYahh/`, `TD12_EVIDENCE_HugoYahh/`).
Bloomberg field mapping (TD09): `evidence/docs/BLOOMBERG_FIELD_MAPPING.md`.

## Team

See [TEAM.md](TEAM.md).