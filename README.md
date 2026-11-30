# Options Allocation Optimizer

A client-side tool for sizing options positions across multiple brokerage accounts. It recommends how many contracts of each ticker to sell, sizing each position to a target band of the account value (8–12%) and preferring fewer, properly-sized positions over many tiny ones.

## How to Use

1. **Add accounts** — Name each brokerage account and enter its available cash. Each account is optimized independently against the same set of tickers. The 8–12% position size hint updates automatically per account.

2. **Enter positions** — For each ticker, enter the type (put/call), strike price, and premium. The cost per contract updates in real time. Use the **On** toggle at the start of each row to include or exclude that ticker from the optimization without deleting it — handy for quickly comparing scenarios. Excluded rows are dimmed and get no contract suggestions.

   The **Premium %** column shows the net premium (after commissions and fees in Enhanced mode) as a percentage of the collateral (`strike × 100`). For example, a $10 strike collecting $0.10 premium yields `($10.00 − $0.66) / $1,000 = 0.93%` — a touch under 1% because the per-contract fee is deducted. In Basic mode no fees are subtracted, so the same position reads a clean 1.00%.

   Puts and calls are color-coded: puts get a violet stripe and Type pill, calls get teal. Rows without a ticker stay neutral.

   If the same ticker and type are entered on more than one row (easy to do when pulling from multiple watchlists), those rows are highlighted and a warning banner appears. Duplicate rows would let the optimizer size the same ticker twice, so remove or disable the extras. A duplicate means the same ticker and the same type (put or call), so a put and a call on one ticker are not flagged. Matching is case-insensitive and ignores empty rows.

3. **Read results** — The table shows recommended contracts, total cost, and percentage of cash per ticker for each account. Summary cards below the table show allocation, remaining cash, and utilization percentage.

   Cost-per-contract cells update instantly as you type. The heavier optimizer solve is debounced (~300 ms after you stop typing), so the app stays responsive even with many tickers and accounts. Discrete actions like adding a row, adding an account, or toggling modes recalculate immediately.

4. **Funds needed** — Below the summaries, click **Calculate** to find the minimum dollar amount you'd need to add to each account to reach full utilization (where remaining cash can't buy another contract). It re-runs the optimizer at the higher budget and shows the resulting allocation change. This runs on demand (not on every edit) since transferred funds often take days to settle — and because the sweep is the heaviest computation in the app. If you change any inputs after calculating, the results dim and the button relabels to **Recalculate** to signal they may be stale.

### Modes

- **Enhanced** (default) — Cost per contract accounts for premium received and trading fees: `(strike × 100) - (premium × 100) + $0.66` for puts, `-(premium × 100) + $0.66` for calls.
- **Basic** — Puts cost `strike × 100`; calls cost $0 (no premium offset).

## Solver Logic

The optimizer sizes each position to a **target band of the account value** and prefers fewer, properly-sized positions over many small ones.

### Target Band

The band is derived from the account **value** (the Value field, not available cash — some of that value may be locked in rolled contracts, but positions are still sized against the full account):

```
targetLow  = value × 0.08
targetMid  = value × 0.10
targetHigh = value × 0.12
```

Sizing is absolute (against account value), so a ticker that ends up with **0 contracts never influences the sizing of any other ticker**. Toggling an unfunded ticker on or off leaves the rest of the allocation unchanged.

### Algorithm (per account)

1. **Free rows** — Tickers with non-positive cost (e.g. premium-inflow calls in Enhanced mode) are excluded from sizing since they don't consume cash. They default to 1 contract, and you can raise or lower the count per account with the **− / +** buttons in the contracts column (minimum 1). Each account keeps its own count, since you may hold the shares in only one. The premium from these contracts is added to the account's available cash and counts toward its totals.

2. **Band count** — For each remaining ticker, find the contract count whose dollar allocation lands closest to `targetMid`. A ticker is *oversized* if even a single contract exceeds `targetHigh` (funding it would create a concentrated position).

3. **Pass 1 — disciplined sizing (one ticker at a time)** — Each round, every unfunded, non-oversized ticker is judged by the position it could **actually afford with the cash left right now** (its band count, capped by what fits), not by its ideal size. The best one is funded, cash is updated, and the ranking is redone. Preference order: affordable position lands in the 8–12% band; otherwise the one closest to the band; then higher net premium yield; then closer to the midpoint; then cheaper. Capped at **one target-band position per ticker**, so cash isn't concentrated by doubling up.

   This matters when cash is tight. A ticker whose ideal position is 2 contracts but can only afford 1 is treated as the underweight 1-contract position it would really be, so a slightly lower-yielding ticker that fits the band properly will win.

4. **Pass 2 — use leftover cash (diversify, then widen)** — If cash remains after the disciplined pass, it's put to work in order:
   - **Diversify first** — start new positions for any unfunded, non-oversized ticker that fits.
   - **Then widen** — grow existing positions through rising ceilings (**12% → 15% → 20% → 25%**). At each ceiling, a contract is added to the **lowest-weighted** eligible position first ("spread before deepen"), so weight is distributed rather than piled onto one ticker. No position ever exceeds the **25% hard cap**.
   - **Last resort** — if cash still can't be used (e.g. only an oversized unfunded ticker remains), fund one oversized position rather than leaving the cash idle, still within the 25% cap.

This delivers the intended behavior on two fronts:

- Given two tickers that would each only reach ~4% of value at one contract, the higher-yielding one is funded with two contracts to reach ~8% (in-band) and the other is skipped — a properly-sized position beats two underweight halves.
- When there's leftover cash but no room for a new properly-sized position (e.g. the remaining tickers are too expensive), existing positions are widened evenly. Three positions near 12–18% are preferred over one concentrated 24% position. Positions stay in the 8–12% band generally and only drift higher when idle cash would otherwise be wasted.

### Ranking by Yield

Among tickers that are equally well sized, net premium % (`(premium × 100 − fees) ÷ cost` in Enhanced mode) decides: the higher-yielding ticker is funded first, so selection is meaningful and deterministic rather than arbitrary. Yield never outranks sizing, so a tiny yield edge can't push a badly underweight position ahead of a properly sized one.

### Funds Needed Calculation

For each account, the app finds the minimum additional cash where:

1. Utilization improves over the current allocation, AND
2. Remaining cash after optimization is less than the cheapest available contract (the optimizer literally can't do better)

It generates candidate amounts from both single-row cost thresholds and a dense $1 sweep, evaluates them in ascending order, and stops at the first qualifying result. This sweep runs only when you click **Calculate** (or **Recalculate**), keeping the main allocation solve fast.

## Deployment

The app is a single `index.html` file with no build step and no external dependencies. Host it anywhere that serves static files — GitHub Pages, Netlify, or just open the file locally in a browser.

## Fees

Built-in constants:
- Commission: $0.65 per contract
- Exchange fee: $0.01 per contract
- Total fee: $0.66 per contract (applied in Enhanced mode only)
