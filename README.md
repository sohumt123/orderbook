# Orderbook Arb Trainer

Browser-based practice for Optiver's ~15-minute **"Orderbooks"** online-assessment section —
*"find opportunities where buying and selling different combinations of items can result in a profit."*

Two self-contained, dependency-free HTML files. **No install, no build, no server** — just open them in a browser (works offline from `file://`).

## Files

- **`practice.html` — Arb Sprint ⚡** — fast, rapid-fire, mental-math-only. Each question shows clean
  integer quotes; you pick the profitable trade (or *No arbitrage*) with the mouse or keys `1`/`2`/`3`.
  Per-question timer (12s / 22s / untimed), streak-based difficulty, instant feedback. Closest to the
  likely real test feel. **Start here.**
- **`index.html` — Full Trainer** — all 9 arbitrage/order-book modes with a timed 15-minute exam and
  untimed drills, deterministic seeded puzzles, worked explanations, and localStorage stats.

## Modes (full trainer)

1. Single book — buy / sell / no-trade vs a fair value (the core spread rule)
2. Dual-listed — same asset on two venues; buy one ask below the other's bid
3. Basket vs components — replicate an ETF from parts; cheaper or richer?
4. Triangular — convert A→B→C→A; end with more than you started?
5. Walk the book — depth-limited max profit; stop where price crosses fair value
6. Best execution — route an order across venues, fees included
7. Real or mirage? — net costs against a gross gap; does the edge survive?
8. Triage — pick the best opportunity among several, fast
9. Fair value — size-weighted micro-price from an imbalanced book

## Run

```
open practice.html          # fast sprint
open index.html             # full trainer
open "index.html?test=1"    # run the built-in generator self-tests
```

## Core intuition it drills

You always **buy at the ask, sell at the bid** — never at mid. An edge exists only when the price you
can *sell* at beats the price you must *buy* at. For baskets, sum the parts (Σ weight × price) and
compare to the basket. When in doubt, the answer is often **No arbitrage**.

## Scope

This trains the combinatorial-arbitrage assessment only. It is intentionally *not* the HackerRank
order-book matching-engine coding question, nor the live two-sided-quoting interview "trading game."

---
🤖 Puzzle generators verified with ~800k automated grading checks.
