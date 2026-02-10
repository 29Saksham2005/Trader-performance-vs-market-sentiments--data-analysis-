### Trader behavior & market sentiment analysis

**Purpose**  
This project analyzes how market sentiment (Fear vs. Greed, from a Fear & Greed index) affects aggregate trader performance and behavior on the platform.  
The goal is to uncover **system-level patterns**, not to evaluate individual traders.  
Outputs are intended to support **risk management**, **strategy design**, and **behavioral insights**.

### Questions answered

- **Does performance change under different sentiment regimes?**  
  - Profit & Loss (PnL)  
  - Win rate  
  - Drawdown (risk proxy)

- **Do traders behave differently during Fear vs. Greed?**  
  - Trade frequency  
  - Leverage usage  
  - Position sizing  
  - Directional (long/short) bias

- **Are some trader segments affected more than others?**  
  - High vs. low leverage traders  
  - Frequent vs. infrequent traders  
  - Consistent vs. inconsistent performers

### Data used (all aggregated & anonymized)

- **Account‑day dataset** (one row per account per trading day):  
  - Daily PnL  
  - Number of trades  
  - Wins and win rate  
  - Average position size  
  - Average leverage  
  - Intraday drawdown proxy  
  - Market sentiment label

- **Platform‑day dataset** (one row per platform day):  
  - Total platform PnL  
  - Total trades  
  - Active accounts  
  - Average trader metrics  
  - Market sentiment label

- **Sentiment classification**  
  - Fear regime: Fear + Extreme Fear  
  - Greed regime: Greed + Extreme Greed  
  This binning simplifies the analysis while preserving meaningful behavioral differences.

### Methodology (high level)

1. Load raw trade history and Fear & Greed index data.  
2. Normalize timestamps and map trades to UTC trade dates.  
3. Engineer per‑trade features and aggregate to:
   - **Account‑day** level (PnL, win rate, leverage, drawdown proxy, etc.).  
   - **Platform‑day** level (total PnL, trades, leverage, activity).
4. Join both aggregate tables to daily sentiment labels (Fear vs. Greed).  
5. Compare performance (PnL, win rate, drawdown) and behavior (frequency, leverage, sizing, bias) across sentiment regimes and trader segments.  
6. Translate empirical differences into **risk controls** and **strategy recommendations**.

### Key findings

- **Performance is higher during Fear markets**  
  - Average PnL and win rates are **higher on Fear days** than on Greed days, despite higher volatility and larger drawdowns.  
  - Fear regimes show **fatter upside tails** (more large positive PnL days).

- **Trader behavior shifts with sentiment**  
  - During Fear, traders **increase trade frequency, leverage, and average position size**.  
  - Greed regimes are **quieter and lower‑risk**, with reduced activity and more conservative risk usage.

- **Skill dispersion widens during Fear**  
  - **Consistent / experienced traders** capture most of the Fear‑day edge.  
  - **Inconsistent traders** experience disproportionately large drawdowns when volatility and leverage both increase.

### Strategy & risk recommendations

- **Sentiment‑aware risk controls**  
  - In **Fear** regimes, allow higher leverage and activity only for traders with **proven consistency and drawdown control**; cap leverage aggressively for low‑consistency accounts.  
  - In **Greed** regimes, keep leverage caps tighter across the board, as incremental edge from extra risk is smaller.

- **Sentiment‑ and segment‑conditioned activity**  
  - In **Fear** regimes, encourage higher activity only from **frequent, experienced traders**; avoid nudging inactive/new traders to scale up just because volatility is high.  
  - In **Greed** regimes, steer behavior toward **higher‑conviction, lower‑frequency** setups instead of chasing volume.

All analysis is done on **anonymized, aggregated data**, and all insights are at the **system level**, not for individual evaluation.