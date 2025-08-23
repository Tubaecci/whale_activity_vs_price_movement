# Whale Activity vs. Price Movement

## Project Overview
This project investigates the impact of large Ethereum transfers ("whale activity") on ETH price movements. By combining historical price data from Coingecko and whale transaction data from Dune Analytics, the analysis aims to answer the question: **Do whales move the market?**

## Objectives
- Analyze whether spikes in whale activity precede or correlate with significant ETH price changes.
- Visualize relationships using time series, scatter plots, rolling correlations, heatmaps, and lagged correlation analysis.

## Data Sources
- **Coingecko API:** Historical Ethereum price data.
- **Dune Analytics API:** Daily whale transfer amounts and counts.

## Methods & Visualizations
- Dual-axis time series charts for price and whale activity.
- Scatter plots to show direct correlation.
- Rolling/windowed correlation charts.
- Correlation heatmaps for ETH price, transfer amount, and whale count.
- Lagged correlation analysis to explore predictive relationships.

## Usage
1. Install required Python packages (`pandas`, `matplotlib`, `seaborn`, `joblib`, etc.).
2. Add your API keys to the `.env` file.
3. Run the Jupyter notebook to fetch, process, and visualize the data.

## License
MIT License

---
*Mini-Capstone: “Do Whales Move the Market?” — Analyzing Large Transfers