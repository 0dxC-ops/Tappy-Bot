# Tappy Bot: a depth-aware crypto trading bot (fork)

A small Python bot for Kraken. It watches the order book depth, recent candles and a few
simple indicators, buys near tracked average lows, sells near tracked average highs, and
skips any trade where the order book says the slippage or liquidity is too poor.

It was built to run on a cheap Android phone inside Termux (no root needed), and it also
runs on Debian/Ubuntu/Kali, macOS and Windows through PowerShell. It makes no accounts or databases of its own: it writes a few
small files next to the script and that's it.

> **Read this first.** Putting money into any trading bot turns your dollars into "play
> bucks" until you withdraw them. It can lose money, especially in a long downtrend.
> Nothing here is financial advice. Use paper mode first, then small amounts.

## What's different in this fork

- **Paper mode is the default.** `python bot.py` watches the real market and pretends to
  trade. It sends no orders and does not even read your API keys.
- **Real trading needs `--live`**, and asks you to type `LIVE` to confirm.
- **API keys are never stored in the script.** They come from environment variables or a
  private `.env` file (see `.env.example`).
- **A safer ML failure.** If the trained ML model errors while checking a buy, that buy is
  blocked instead of quietly approved. After 5 errors in a row the ML layer switches itself
  off with a loud warning and the bot carries on with its logic rules only.
- **One script.** Everything lives in `bot.py`. Older experiments were left out on purpose.

## Quick start (paper mode)

```
python bot.py
```

That's it. No keys needed. Let it run for a few days and watch what it would have done.
Press `Ctrl+C` any time to pause: `r` resume, `q` quit, `b` buy, `s` sell, `z` refresh zones.
(In paper mode, even `b` and `s` are pretend.)

To test the strategy on past data first:

```
python bot.py --backtest --candles 10080
```

Install steps for Termux, Debian, macOS and Windows (PowerShell) are in **SETUP.md**.

## Going live (checklist)

1. Make sure you've watched paper mode for a few days and understand what it does.
2. **Create a fresh Kraken API key** in a browser. Give it only the **"Create & modify
   orders"** permission. Leave **withdraw** and everything else off.
3. Copy `.env.example` to `.env`, fill in the key and secret, then run `chmod 600 .env`.
4. Check the settings at the top of `bot.py` (see "Settings that matter" below).
5. Start small: `python bot.py --live`, type `LIVE` when asked.
   (`--yes` skips the question, for restarts on a phone you aren't watching.)

If a key was ever pasted somewhere public (a chat, a repo, a text file), delete it on
Kraken and make a new one. Removing the text afterwards doesn't un-leak it.

## Settings that matter

All settings are in the control panel at the top of `bot.py`.

- **`TRADING_PAIR`**: which market to trade.
- **`BASE_INVESTMENT`**: dollars per trade (Kraken's minimum order is about $10).
- **Zone widths (`ZONE_BUFFER`, `SELL_ZONE_EXTRA`, `BUY_ZONE_EXTRA`)** are in **dollars**,
  so they only make sense for the price range of the coin they were tuned for. If you switch
  pairs, re-tune them or the bot may never see a buy or sell zone.
- **`MAX_SLIPPAGE_PCT`, `MAX_SPREAD_PCT`**: how much price movement and gap the bot accepts.
- **`MIN_PROFIT`, `FEE_RATE`**: keep your minimum profit comfortably above the fees on both sides.
- **`TRAILING_STOP_PCT`, `TAKE_PROFIT_PCT`, `MAX_HOLD_TIME_SEC`**: when it gets out of a trade.

## How it decides (short version)

1. Builds a price "cage" from the recent median: a buy zone, a neutral zone, a sell zone.
2. Only considers buying in the buy zone near the tracked average low, and selling in the sell
   zone near the average high.
3. Checks order book depth to estimate the real fill price and slippage before sizing the order.
4. A "swing health" check wants a second low (or high) to confirm before acting.
5. An optional ML layer can veto a buy or sell once it has learned from enough of its own trades.
6. Safety exits: trailing stop, take-profit ceiling, max hold time, and a circuit breaker that
   pauses trading after repeated API failures.

## Files

- `bot.py`: the bot.
- `SETUP.md`: Termux and Debian installation.
- `.env.example`: template for your keys (copy to `.env`, which is git-ignored).
- `.gitlab-ci.yml`: GitLab secret and code scanning.
- Created at runtime: `bot_state.json` (live) or `bot_state_paper.json` (paper), `ml_models/`
  or `ml_models_paper/`, and a few `.log` files. Paper and live never share state.

## Known limits

- The bot assumes a market order filled at the price it computed. It does not yet ask Kraken
  to confirm fills or check your balance. Watch it closely when you first go live.
- The stop-loss only protects the trade it is in. There is no daily loss limit yet.
- A mean-reversion bot can keep buying into a market that just keeps falling.
- Paper mode uses the real order book to size trades but cannot know exactly how Kraken would
  have filled them.

## Dependencies and licenses

This project is licensed under GPL v3 (see LICENSE). The bot uses these third-party Python packages. They are not included in this repo. They are installed separately with `pip` or `pkg`, and each keeps its own license:

- numpy (BSD-3-Clause)
- requests (Apache 2.0)
- scikit-learn, scipy, joblib (BSD-3-Clause), optional, for the ML layer
