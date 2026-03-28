# Trader Behavior Insights vs Market Sentiment

This repository contains the technical submission for the **Junior Data Scientist – Trader Behavior Insights** assignment. 

## Objective
To explore the relationship between trader performance (gross volume, win rate, net PnL) on Hyperliquid and varying macro market sentiment states defined by the Bitcoin Fear and Greed Index.

## Project Structure
- `analysis.py`: The core Python data pipeline for loading, cleaning, merging, analyzing, and plotting the datasets.
- `historical_data.csv`: Hyperliquid historical trader transactions.
- `fear_greed_index.csv`: Historical daily Fear & Greed Index values.
- `Insights_Report.md`: A comprehensive breakdown of the methodology, automated analysis findings, and key strategic recommendations.
- `*.png`: Correlation matrices and bar plots visualizing volume, PnL, and Win Rates across sentiment categories.

## Insights Overview
By merging the datasets on aligned dates and grouping by FGI Classifications (Extreme Fear to Extreme Greed), the script uncovers actionable operational behaviors regarding how standard trading systems or manual traders handle capital under emotional market extremes. Please see `Insights_Report.md` for in-depth numerical discoveries.

## How to Run
1. Ensure you have Python 3.8+ installed along with `pandas`, `numpy`, `matplotlib`, and `seaborn`.
2. Place the datasets in the root directory.
3. Execute `python analysis.py`. The script will output statistical prints into the terminal and generate all visualizations and the markdown report autonomously.
