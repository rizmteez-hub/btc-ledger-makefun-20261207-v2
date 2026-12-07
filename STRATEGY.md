# STRATEGY.md — BTC Ledger bot v2

## How the bot decides

The bot trades ETH, SOL and RAY against BTC on 15-minute candles, one line per
candle, answering each line with exactly one decision (`hold`, `buy` or `sell`,
whole percent 20–100).

**Trend entry (slow, per asset).** Each asset keeps its last 48 closes (12 hours).
When an asset's close is above its 48-close simple moving average and the bot
holds none of it, it buys 50% of total holdings. The 12-hour window is slow on
purpose: the kit's one-candle momentum baseline trades ~440 times on the practice
window and scores 0.62, because 15-minute noise plus the 0.3% fee per trade eats
every small move.

**Sizing is the v2 change (v1 used 33%).** At 50%, the first two assets to confirm
the trend take all the capital and the third sits out. That is deliberate: the
SMA-cross order is itself a momentum filter — the assets rising fastest cross
their SMA first. On the practice window the first two crossers were RAY and ETH,
the two strongest assets of the window (+9.9% and +9.5% vs BTC; SOL +7.1%), so
concentration bought the leaders, not a random pair.

**Trend exit (with hysteresis).** When an asset's close falls 3% below its
48-close SMA, the bot sells 100% of that position. The 3% gap stops the bot
from being shaken out by ordinary noise, and the exit is what protects the
score's drawdown term: in a falling market the bot sits in BTC instead of
riding the assets down.

**No other trading.** No mean reversion, no dip-buying, no trailing stop, no
rotation, no starter position: each was tested on the practice window and
rejected (see below). No leverage, no shorting, no randomness, no network
calls. Every decision is a deterministic integer function of the candles seen
so far, so two runs give identical decisions.

## Ledger mirror

The bot mirrors the replay ledger exactly, in integers (pBTC): it knows its BTC
balance, each position's quantity, and each position's latest close, so it
always knows its total holdings. A buy's spend is checked against the BTC
balance minus other buys still waiting to fill, so it never issues an order
the replay would reject for insufficient BTC. An order decided on a line fills
at that asset's next candle open (0.3% fee); the bot resolves it when the
asset's next line arrives (only when it is exactly one step later, otherwise
the order was rejected and nothing changed).

## What was tested and rejected

All numbers are practice-window scores (exact replay of the ledger rules),
with robustness sets: first half, second half, and a synthetic bearish window
(practice prices reversed, timestamps kept increasing).

- **Faster SMAs (6–32 closes):** full 1.049–1.073, but bearish-window scores
  fall to 0.83–0.94 (fast windows buy every dip on noise). The 48-close window
  keeps the bear score at 0.984.
- **Momentum rotation (hold only the top-1/top-2 assets by 24/48-close
  momentum):** full 0.75–0.88, 57–98 trades. The three assets move together,
  so ranks flip constantly and fees eat the edge.
- **Donchian breakout entries:** full 1.045–1.059, no better than the SMA rule.
- **Equity trailing stop:** re-enters immediately after exiting (price still
  above its SMA) and whipsaws into 130–420 trades; scores collapse to 0.30–0.75
  on the half windows.
- **Starter position (buy 20–25% on the first candle) + top-ups:** full
  1.04–1.057, bear 0.89–0.91. The practice window's rally came late, so the
  starter sat through early chop; in a falling market it buys the open and
  bleeds before any exit signal exists.
- **Two-stage exit (sell half at −2%, rest at −3%/−5%):** full 1.054–1.056,
  worse than the single 3% exit; selling half at a local low locks the dip in.

## Backtests (practice window, 1–4 Dec 2026)

Official kit verification (`grade-local --driver process`, Python 3.13):

- **This bot (v2): score 1.0677 BTC**, final 1.0946 BTC, worst drawdown 2.46%,
  2 trades (RAY 1, ETH 1), 0 of 864 decisions rejected. L1 regrade reproduced
  byte for byte.
- v1 (same rules, 33% sizing): 1.0592, final 1.0859, drawdown 2.46%, 3 trades.
- Buy-and-hold 33% each: 1.0544. Hold (never trade): 1.0000.
- Kit momentum baseline: 0.6209, 440 trades.
- Robustness of v2: first half 0.9821, second half 1.0688, synthetic bear
  0.9840 (v1 bear: 0.9782). v2 beats or ties v1 on three of the four sets.

Practice scores do not count toward the prizes; the final window (11–14 Dec
2026) is unseen. The design goal was a bot that captures a persistent
altcoin-vs-BTC uptrend while giving back little when the trend turns down.
A fixed schedule replayed from the practice window (dynamic programming) can
score ~1.43 on practice, but it is fitted to Dec 1–4 prices and has no reason
to repeat on unseen data, so it was not used.
