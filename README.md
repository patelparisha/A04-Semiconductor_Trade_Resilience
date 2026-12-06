# Global Semiconductor Supply Chains: Trade Flows, Risks and Resilience

A data-driven look at global semiconductor trade and the structural weak points of the chip supply chain. We combined **UN Comtrade** trade flows with **ETO** (Emerging Technology Observatory) supply-chain provider networks and economic indicators to map dependencies, measure concentration and identify chokepoints.

**Course:** BA780 Introduction to Data Analytics, Boston University (Fall 2025)
**Team project** (Team 7): Bruce Liu, Kush Vyas, Liyang Peng, Mika Ismayilli, Parisha Patel.
**My part:** data cleaning, trade-flow visualizations and the risk/scenario analysis, together with the team.

![Top 5 net exporters vs. net importers of semiconductors, 2024](figures/net_exporters_importers_2024.png)

## Problem
Which countries and companies does the world depend on for semiconductors, how have those dependencies shifted since COVID and recent geopolitical tensions, and where are the chokepoints that make the system fragile?

## Data
Three main sources were integrated (details and links in [data/README.md](data/README.md)):
- **UN Comtrade:** semiconductor and equipment trade flows by country.
- **ETO / Georgetown CSET:** production stages, inputs and provider networks.
- **Economic indicators:** semiconductor shortage index, prices, employment and the SOXX ETF.

## Method
- Cleaning logs for each dataset (standardized names, aligned flow/reporter labels, filled missing trade values, mapped countries to continents).
- Trade-balance and re-export analysis by country and continent over time.
- Market concentration with the **Herfindahl–Hirschman Index (HHI)** by production stage.
- **Network analysis** (NetworkX): company co-supply network with eigenvector centrality, and the most interconnected production stages.
- Correlation analysis of economic indicators and **Prophet** time-series forecasts (producer, export and import price indices; industry employment).

## Key findings (from the notebook)
- By **2018**, Asian economies together surpassed the United States and Europe in semiconductor trade volume.
- Japan and the USA led equipment re-exports for most of the decade, but the **Netherlands and Singapore** closed the gap quickly between 2020 and 2023.
- Capabilities are geographically concentrated (Taiwan, the U.S., South Korea, Japan, the Netherlands), which creates strategic chokepoints.
- Equipment providers (Lam Research, Applied Materials, Tokyo Electron) hold the most network power upstream.
- Recommendations: diversify suppliers, build capacity, and form strategic trade partnerships.

![Co-supply network of the top 25 companies](figures/co_supply_network.png)

## Repository
```
notebooks/A04-Semiconductor-Supply-Chain-Analysis.ipynb   cleaning, analysis, visualizations, forecasts
report/semiconductor_supply_chains_presentation.pdf       short presentation
data/                                                     raw + cleaned datasets (see data/README.md)
figures/                                                  charts exported from the notebook
requirements.txt
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, NetworkX, Prophet, squarify, Google Colab.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/A04-Semiconductor-Supply-Chain-Analysis.ipynb
```

---
Part of [Parisha Patel's portfolio](https://patelparisha.github.io) · [GitHub](https://github.com/patelparisha)
