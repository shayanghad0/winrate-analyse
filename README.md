# Winrate Analyse

A small command-line tool that exports your MetaTrader 5 trade history, tags
trades with trading strategies and psychology notes, computes performance
statistics, and generates a self-contained HTML report.

> **Disclaimer:** This tool is for personal trade-journaling and analysis only.
> It does not place trades, does not provide financial advice, and is not
> affiliated with MetaQuotes or any broker. Trading involves risk.

## Features

- **MT5 export** — reads closed deals, order history (SL/TP), and open positions
  from a running MetaTrader 5 terminal and groups deals into trades by
  `position_id`.
- **Strategy tagging** — maintains a strategy database and auto-matches
  strategies from deal comments, with an interactive prompt to tag any trades
  that could not be matched.
- **Psychology journal** — optional per-trade questionnaire (mood, focus,
  stress, market fit, rule adherence) producing psychology and discipline
  scores.
- **Statistics** — overall, per-symbol, and per-strategy win rates, net profit,
  profit factor, average win/loss, and more.
- **Automated analysis** — heuristic scoring that produces a grade (A+ to F),
  insights, and recommendations from your stats and psychology data.
- **HTML report** — a single `report.html` with tables, an equity curve, and
  per-strategy/symbol breakdowns. The report can be regenerated from saved data
  without MT5.
- **Local-first** — all data stays on your machine. The tool makes no network
  calls; MT5 account credentials are handled entirely by the terminal.

## Requirements

- **Windows** (the `MetaTrader5` Python package is Windows-only).
- **Python 3.8+**
- **MetaTrader 5 terminal** installed, running, and logged into the account you
  want to analyse.
- The Python `MetaTrader5` package:

  ```powershell
  pip install MetaTrader5
  ```

## Installation

```powershell
git clone <repository-url>
cd winrate-analyse
pip install MetaTrader5
```

No other third-party dependencies are required — everything else uses the
Python standard library.

## Usage

Run the script from this directory:

```powershell
python main.py
```

You will be guided through two steps:

1. **Strategy database setup** — if `strategies.json` exists, you can choose to
   modify it; otherwise you are prompted to enter your strategies one per line
   (empty line to finish).
2. **Trade export** — if `trades.json` already exists, you can reuse the saved
   data or re-export fresh data from MT5. On a fresh export the tool connects to
   MT5, groups the deals, lets you tag strategies and answer the psychology
   questionnaire, then writes the data and renders the report.

If the `MetaTrader5` package is missing, the tool detects this and prints
install instructions instead of failing.

### Output files

| File | Description |
| --- | --- |
| `strategies.json` | Saved strategy list (created automatically). |
| `trades.json` | Full exported payload: account summary, stats, trade history, open positions, psychology data. |
| `report.html` | The generated HTML report — open it in any browser. |

The generated `strategies.json` and `trades.json` are ignored by git (see
`.gitignore`) because they contain personal trading/account data. `report.html`
is generated output too — do not commit or share it for the same reason (you may
want to add it to `.gitignore`). Template examples are provided in
`strategies-example.json` and `trades-example.json`.

## Data format

`trades.json` contains an `account` object (login, server, name, currency,
balance, equity, leverage), a `summary`, `stats` (overall / by symbol / by
strategy / psychology averages), a `history` list of closed trades, and a list
of `open_positions`. See `trades-example.json` for a representative structure.

## Security

Do not commit or share your real `trades.json` or `report.html` — they expose
account identifiers and financial information. To report a security issue, see
[SECURITY.md](SECURITY.md).

## License

Released under the [MIT License](LICENSE).
