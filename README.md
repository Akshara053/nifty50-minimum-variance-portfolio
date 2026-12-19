# Minimum-Variance Portfolio Analysis of NIFTY 50 Stocks

A quantitative-finance project on 49 NIFTY 50 stocks: a long-only minimum-variance portfolio, a study of how the stocks co-move using network science, random matrix theory and clustering, and an out-of-sample test of whether any of it helps.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/nifty50-minimum-variance-portfolio/blob/main/notebooks/NIFTY50_MinVariance_Project.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

> **Academic project. Not investment advice.** All results describe historical data and do not predict future returns.

## Questions the project asks
1. Does a minimum-variance portfolio reduce risk compared with equal-weight, both in sample and out of sample?
2. Do correlation-based communities match NSE industry sectors, or do some stocks form cross-sector groups?
3. Do correlations rise when volatility is high, and how much does the correlation network depend on a few well-connected stocks?
4. How much of the correlation matrix is signal and how much is sampling noise?
5. Does clustering stocks by risk behaviour help diversification?

## Key findings
Numbers come from one run of the notebook in mid-December 2026 (data to 14 Dec 2026, 49 stocks, 1,234 return days). Re-running may give slightly different values.

| Question | Finding |
|---|---|
| Risk reduction of minimum-variance versus equal-weight | 22.4% in sample; **16.7%** in a 60/40 chronological split; **19.6%** in a walk-forward test (47 monthly rebalances, past 252 days only) |
| Cost of that risk reduction | Lower return and Sharpe ratio, and a deeper maximum drawdown (-22.9% vs -15.9% walk-forward) |
| Few stocks, little to diversify | With only 3 stocks the risk reduction was about 0% in sample and negative out of sample |
| Sectors vs communities | IT, pharma, auto, FMCG, metals, oil and gas and power are largely recovered; financials combine with autos; Healthcare splits into pharma and hospitals. ARI with sectors about 0.3, modularity about 0.21 (soft boundaries) |
| Correlation and volatility | Average correlation ranged 0.13 to 0.38 across rolling windows and was higher in more volatile windows (correlation 0.78; descriptive, overlapping windows) |
| Network dependence on hubs | Removing the most-connected stocks shrinks the connected core faster than random removal (58.6% vs 78.5% of remaining stocks after 20 removals), without a collapse |
| Random matrix theory | 4 eigenvalues exceed the noise band; the largest explains 28.7% of variance (a market-wide mode) |
| Clustering for diversification | A cluster-aware portfolio had **higher** volatility than equal-weight (+32% in the walk-forward test); it did not reduce risk |

Full tables, methodology, limitations and an interview guide are in [`docs/NIFTY50_Project_Report.pdf`](docs/NIFTY50_Project_Report.pdf).

## Figures
After running Cell 28 of the notebook, the figures below are saved in `figures/`.

![Prices and returns](figures/fig1_prices_returns.png)
![Correlation and covariance heatmaps](figures/fig3_heatmaps.png)
![Minimum-variance weights](figures/fig4_weights.png)
![Centrality comparison](figures/fig5_centrality.png)
![Network communities](figures/fig6_communities.png)

## Repository structure
```
nifty50-minimum-variance-portfolio/
├── README.md
├── requirements.txt
├── LICENSE
├── notebooks/
│   └── NIFTY50_MinVariance_Project.ipynb   # the full analysis (28 cells)
├── docs/
│   └── NIFTY50_Project_Report.pdf          # methodology, results, limitations, interview guide
└── figures/                                # saved by Cell 28
```

## How to run
**Google Colab (easiest):** click the *Open in Colab* badge above, then *Runtime → Run all*. The walk-forward cell takes about a minute.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/NIFTY50_MinVariance_Project.ipynb
```
The notebook downloads prices from Yahoo Finance and the official NIFTY 50 constituents file from NSE India. It needs an internet connection. If the NSE file cannot be loaded, a backup ticker list is used and a message is printed.

## Methods in brief
| Part | What it does | Notebook cells |
|---|---|---|
| I. Portfolio optimisation | Adjusted prices, daily returns, covariance validation, long-only minimum-variance weights (SciPy SLSQP), equal-weight benchmark, efficient frontier, chronological train/test split | 1–9 |
| II. Network science | Correlation network (threshold 0.30), degree, strength, betweenness, closeness, clustering, Louvain and greedy communities, graph Laplacian, spectral clustering, threshold robustness | 10–18 |
| III. Complex systems | Rolling-window correlation and density, targeted vs random node removal, random matrix theory (Marchenko-Pastur band and shuffle benchmark) | 19–22 |
| IV. Machine learning | Risk features, PCA, K-Means, Ward hierarchical clustering, cluster-aware portfolio | 23–26 |
| V. Evaluation | Walk-forward backtest with 5 and 10 basis point transaction costs | 27 |

Design rules followed throughout: no forward-filling of prices; weights, clusters and scalers estimated only from past data in every backtest; fixed random seeds; every optimiser result checked; no number typed by hand.

## Limitations
- **Survivorship bias:** today's index members are applied to past years, so absolute returns are overstated. Compare strategies with each other, not with real-world returns.
- **One five-year sample** in a mostly strong market; results may differ in other periods.
- **Estimation error:** in-sample risk reduction exceeds out-of-sample risk reduction.
- Variance treats gains and losses alike; minimum-variance had the deepest drawdown in the walk-forward test.
- Correlation links are **not** exposures or contagion channels, so network connectivity is only a proxy for systemic risk.
- Community and cluster structure is weak (modularity about 0.21, silhouette 0.25 to 0.31); some stocks change group between methods.
- Transaction costs are assumed rates; the Sharpe ratio uses a risk-free rate of 0.

## Development note
Developed step by step in Google Colab with guidance from an AI assistant (Claude). All results are produced by running the code in the notebook. *(Edit this line to describe your own contribution.)*

## References
Markowitz (1952); DeMiguel, Garlappi and Uppal (2009); Ledoit and Wolf (2004); Mantegna (1999); Newman (2006); Blondel et al. (2008); von Luxburg (2007); Marchenko and Pastur (1967); Laloux et al. (1999). Full list in the report.

## Author
Akshara Goyal, IISER Tirupati (BS-MS Physics) and IIT Madras (BS Data Science).
