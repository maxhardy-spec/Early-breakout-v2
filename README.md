# Breakout Scout

A Streamlit pre-breakout swing-trading research scanner for a 2–20 trading-day horizon. It ranks tightening bases, relative-strength leaders, improving volume structure, and stocks approaching resistance. It also includes a historical event-study backtest.

## Run locally

1. Install Python 3.10 or newer.
2. In this folder run: `python -m pip install -r requirements.txt`
3. Run: `python -m streamlit run app.py`
4. Open the local Streamlit URL.

## Deploy on Streamlit Community Cloud

1. Create or open a GitHub repository.
2. Upload `app.py`, `requirements.txt`, and `README.md` to the repository root.
3. In Streamlit Community Cloud, deploy the repository and select `app.py` as the main file.
4. After pushing changes, the deployed app should rebuild automatically.

## Scanner logic

The 100-point score is composed of volatility contraction (25), relative strength vs SPY (20), price structure / proximity to resistance (15), volume / accumulation (15), trend alignment (10), momentum (10), and liquidity (5). The score is a ranking heuristic, not a probability.

A pre-breakout watch requires a score at or above the selected threshold, price at or below the prior 20-session high, and within 5% of that resistance. A confirmed breakout requires a close above prior 20-session resistance, volume at least 1.5 times the prior 20-session average, and a close in the top 30% of the daily range.

## Backtest assumptions and limitations

The historical test calculates signals after the close and enters at the next session's open, provided the open is no more than one signal-day ATR above the signal close. Stop and target are simulated using daily OHLC. If both stop and target are touched in one bar, the stop is assumed first. A maximum holding period of 2–20 sessions is supported, and estimated round-trip costs are deducted.

This is a simplified event study, not a portfolio-grade, point-in-time backtest. Yahoo Finance data may be revised or incomplete and may contain survivorship bias. It does not model market impact, taxes, borrowing costs, or exact bid/ask execution. Out-of-sample validation and paper trading are necessary before considering real capital.

## Safety / scope

Signals and research only. No broker connection, account access, order execution, or guaranteed performance.
