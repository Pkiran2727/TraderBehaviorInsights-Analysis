# Trader Behavior Insights & Market Sentiment Analysis

## Executive Summary
This report analyzes the relationship between trader performance on Hyperliquid and general Bitcoin Market Sentiment, quantified by the Fear & Greed Index (FGI).
We merged historical trader logs with the daily FGI to uncover hidden patterns that can drive smarter trading strategies in Web3.

## Methodology
1. Data was merged on calendar dates (IST).
2. Trader data was aggregated on a daily level to compute True PnL, Gross Trading Volume, and Win Rates.
3. The Fear & Greed Index was binned into its 5 distinct classifications to observe categorical macroeconomic behavioral shifts.

## Key Findings
### 1. Profitability Across Sentiment States
- **Max Profitability:** The trader generated the highest average daily Net PnL during **Extreme Fear** market conditions.
- **Max Drawdowns:** Conversely, the lowest average Net PnL (or largest losses) occurred during **Greed**.

### 2. Trading Activity & Volume Patterns
- **Volume Peaks:** Daily trading volume peaked significantly during **Extreme Fear**.
- **Behavioral Insight:** Traders tend to over-commit capital when the market leans heavily in a certain direction, suggesting emotional scaling of leverage and size.

### 3. Win Rate Variations
- **Win Rate Optimization:** The win rate was structurally higher during **Extreme Greed**, indicating that system strategies are more attuned to these specific market regimes.

## Strategic Recommendations for Smart Routing
- **Adaptive Sizing:** Decrease capital allocation and scale back leverage during emotional market extremes (like Extreme Greed/Extreme Fear) if historical Win Rates drastically drop.
- **Regime Tuning:** Capitalize heavily on **Extreme Fear** environments, as this is where the trader's edge is most statistically significant.
- **Counter-Trade Emotion:** If volume spikes during 'Extreme Greed' but PnL diverges downward, implementing an automated cooling-off trigger when FGI > 75 can preserve capital.
 
---
*Visualizations have been exported as PNGs in the source directory for slide deck integration.*