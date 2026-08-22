Welcome to my academic projects repository. 
Here you’ll find extracts from projects I worked on during my studies in Economics and Quantitative Finance. 

Full replication packages (including code scripts, econometric routines, and cleaned datasets) are available upon request. 
If you want to dive into the code or chat about the results, feel free to contact me via email: **[cloe.zoe.legrand@gmail.com](mailto:cloe.zoe.legrand@gmail.com)**.

---

# Academic Projects
1. [Computational Complexity of Rationality: A General Equilibrium Approach](https://github.com/CloeLegrand/ACADEMIC-PROJECTS/blob/e978b06e1417717d4b8fd39afa79b887da51fbfb/Computational%20Complexity%20of%20Rationality.pdf)
2. [Testing Price-Flow Feedback Loops: An Empirical Application of 'Ponzi Funds' to NVIDIA & the SMH ETF](https://github.com/CloeLegrand/ACADEMIC-PROJECTS/blob/2ec7e3d9322a88596d56dbded8485f55274a8dd0/Ponzi_Funds.ipynb)
3. [The Decline of Minimum Volatility vs. the Rise of Momentum: Smart Beta & Liquidity Cycles (2019–2025)](#3-the-decline-of-minimum-volatility-vs-the-rise-of-momentum-smart-beta--liquidity-cycles-20192025)

---
## 1. Computational Complexity of Rationality: A General Equilibrium Approach
* Undergraduate Research Project - *General Equilibrium Theory* (ITAM, Fall 2024)

In this open-topic project, with Patricio Arias, we decided to connect economic theory with theoretical computer science.
We took a deep dive into a paper by **Cherchye et al. (2011)**, which proposes a Mixed-Integer Programming (MIP) formulation to test whether real-world consumer behavior is truly "rational" (i.e., whether choices can be backed up by utility maximization).
Our main contribution was writing a formal mathematical proof showing that their verification algorithm runs in polynomial time.
In computer science terms, this proves that verifying rationality belongs to the $\mathcal{NP}$ class, helping complete the bigger picture of why general equilibrium testing is $\mathcal{NP}$-complete.

---

## 2. Testing Price-Flow Feedback Loops: An Empirical Application of 'Ponzi Funds' to NVIDIA & the SMH ETF

Can an ETF inflate its own underlying stocks just by attracting hype? That’s the "Ponzi Fund" paradox: rising stock prices attract investor inflows into funds, 
which then mechanically buy more shares and push prices even higher.
I wanted to see if this self-fulfilling loop was actually happening in the middle of the recent AI hype. 
I pulled high-frequency market data for **NVIDIA (NVDA)** and the semiconductor ETF **VanEck (SMH)** (2022–2025). 
After cleaning the series and running bubble diagnostics (SADF tests), I estimated a $VAR(4)$ model, tested Granger causality, and looked at impulse-response dynamics.  


**Project Conclusive Thaught:** Investors definitely chase performance (when NVIDIA surges, money floods into SMH a few days later).
However, the reverse wasn't true in the long run: there was no feedback loop pumping NVIDIA back up. 
The AI rally was mostly driven by big news and tech events, rather than a self-sustaining Ponzi loop.

Note on implementation: In accordance with the academic assignment constraints, the project was delivered as an R-powered Google Colab / Jupyter notebook rather than a standalone R package/script.

---

## 3. The Decline of Minimum Volatility vs. the Rise of Momentum: Smart Beta & Liquidity Cycles (2019–2025)
* Master's Thesis (*Mémoire M1*)

Earlier that semester, Léa Colombani and I built a complete Python backtesting pipeline exploring Momentum and Minimum Volatility strategies. 
However, the academic dataset we used stopped back in 2010. Since both of us work in Asset Management, 
we knew from day-to-day market reality that the post-2010 era—and particularly the 2019–2025 cycle—told a completely different story: 
**MSCI World Momentum** was soaring with the mega-cap tech and AI rally, while **MSCI World Minimum Volatility** was struggling to deliver its historical defensive edge.

We decided to investigate what was really happening under the hood by bridging real-world index construction with asset pricing theory:

1. **Passive Smart Beta & Empirical Decoupling:** We started from real market implementation, analyzing line-by-line ETF holdings from Bloomberg (Xtrackers: XDEB, XDEM, XDWD)
across four macroeconomic regimes (post-COVID stimulus, aggressive rate hikes, non-bank leverage spikes, and trade tariff shocks).
We tracked their rolling CAPM betas ($3M, 6M, 1Y$) and performed GICS level 2/3 sector breakdowns.
This revealed a structural "technology paradox": while Momentum loaded into high-beta, hyper-growth names (like NVIDIA),
the Min-Vol covariance optimizer heavily added mature, cash-generative software giants (like Microsoft)
simply because their recurring revenue model decoupled them from traditional macroeconomic cyclicality.

2. **From Index Strategies to Theoretical Arbitrage (BAB):** To examine if this anomaly stemmed from fundamental leverage and funding frictions,
we moved beyond long-only passive indices and reconstructed the theoretical **Betting Against Beta (BAB)** factor from **Frazzini & Pedersen (2014)**.
Using the top 50 global market caps, we estimated 1Y/5Y rolling betas stabilized via Vasicek shrinkage and built the self-financing, market-neutral (zero-beta) long/short portfolio.

3. **Disentangling the Three Approaches:** In our research, we formally distinguish the underlying mechanics:
   - *MSCI Minimum Volatility:* A constrained, long-only portfolio minimizing portfolio variance via a covariance matrix (Barra optimizer) to capture an idiosyncratic isolation premium.
   - *MSCI Momentum:* A rule-based index sorting and weighting securities on past risk-adjusted price momentum to exploit trend persistence.
   - *BAB Factor:* A market-neutral, leveraged long (low-beta) / deleveraged short (high-beta) arbitrage strategy explicitly targeting the systematic beta anomaly.

Low-volatility is not an unconditional anomaly; its premium is dynamically conditioned by macro liquidity and funding constraints. 
Moreover, while beta compression occurs during market stress, high operational turnover (~11.25% monthly) and execution costs during 
turning points severely erode the real-world performance of unconstrained BAB arbitrage.
