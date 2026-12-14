# Predicting Microsoft (MSFT) Stock Prices — 6BUIS017W Coursework 2, Task A

Student ID: 20521398 · Module: 6BUIS017W CRM & CM with Business Intelligence · University of Westminster (via IIT)

## What this project is
A Python notebook that downloads five complete years of daily Microsoft (MSFT) prices,
builds technical-indicator features (MA20, EMA20, MA50, 14-day RSI), and predicts the
**next trading day's adjusted closing price** with a linear regression and a random forest.
Both models are evaluated on the same chronological test period and compared with a simple
"tomorrow's price = today's price" baseline.

## Repository contents
| Path | What it is |
|---|---|
| `CRM_CWK2_20521398.ipynb` | The main notebook (run top to bottom) |
| `data/msft_daily_2021_2025.csv` | Saved daily MSFT data used by the notebook |
| `data/data_info.json` | Data source and extraction date |
| `figures/` | Charts saved by the notebook (300 dpi PNG) |
| `requirements.txt` | Pinned package versions |

## How to run
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Then open `CRM_CWK2_20521398.ipynb` in VS Code (or Jupyter), select the `.venv` kernel, and
**Run All** from top to bottom. Or from the terminal:
```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace CRM_CWK2_20521398.ipynb
```
If `data/msft_daily_2021_2025.csv` already exists, the download step is skipped, so the
notebook reruns without contacting Yahoo Finance and gives the same results.

## Environment
- Python 3.10.2
- numpy 2.2.6, pandas 2.3.3, matplotlib 3.10.9, scikit-learn 1.7.2, yfinance 1.8.0
  (full pins in `requirements.txt`; the notebook's first cell prints the versions it ran with)
- Random seed: `SEED = 42`, used for every model and any randomness

## Data
- Source: Yahoo Finance via the `yfinance` library,
  `yfinance.Ticker("MSFT").history(start="2021-01-01", end="2026-01-01", auto_adjust=False)`
- Date range: 4 January 2021 to 31 December 2025 (trading days only; the end date is exclusive)
- Price field: adjusted close (`Adj Close`, renamed `Adj_Close`)
- Extraction date: recorded in `data/data_info.json`

## AI assistance declaration
_To be completed by the student._
