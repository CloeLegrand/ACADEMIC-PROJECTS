# Academic Projects

Welcome to my academic projects repository. Here you'll find extracts from projects I worked on during my studies in Economics and Quantitative Finance.

Code scripts and econometric routines are available upon request. Some datasets come from licensed sources (Bloomberg, WRDS), so I can't share them. If you want to dive into the code or chat about the results, feel free to contact me via email: cloe.zoe.legrand@gmail.com.

## Projects

1. **Pairs Trading with Partial Cointegration: Replication of Clegg & Krauss (2018)** (in progress)
2. **Option Pricer: Binomial and Trinomial Trees** (Python, code coming soon)
3. **The Decline of Minimum Volatility vs. the Rise of Momentum: Smart Beta & Liquidity Cycles (2019–2025)** (R, being revised)
4. [Testing Price-Flow Feedback Loops: An Empirical Application of 'Ponzi Funds' to NVIDIA & the SMH ETF](Ponzi_Funds.ipynb) (R, notebook in French)
5. **Article 9 Climate Fund: A Global Equity Portfolio under Climate Constraints** (Python)
6. [Computational Complexity of Rationality: A General Equilibrium Approach](Computational%20Complexity%20of%20Rationality.pdf) (theory)

---

### 1. Pairs Trading with Partial Cointegration

*Master 272, in progress*

Replication of a statistical-arbitrage model that splits the spread between two stocks into a mean-reverting part and a random walk, using a state-space model and the Kalman filter.

### 2. Option Pricer: Binomial and Trinomial Trees

*Master 272, with [Doryan Lochet](https://www.linkedin.com/in/doryan-lochet/), 2026*

We built a Python pricer for European and American options, with discrete dividends, early exercise and Greeks, driven from Excel.

With a Black-Scholes last step, the trinomial tree prices a European call to within €0.001 in 20 steps. Pruning makes it 4 to 5 times faster, and the backward build cuts peak memory from 80 MB to about 1 MB.

### 3. The Decline of Minimum Volatility vs. the Rise of Momentum

*Master's thesis (M1), with [Léa Colombani](https://www.linkedin.com/in/l%C3%A9a-colombani-45527a24a), 2026*

Since both of us work in asset management, we wanted to understand why MSCI World Momentum soared after 2019 while Minimum Volatility struggled to deliver its defensive edge.

We analysed ETF holdings line by line across four macro regimes and found a "technology paradox". Technology went from 6% to 23% of the Minimum Volatility ETF, through mature software companies with stable cash flows. Momentum bought technology for another reason: past returns.

We also replicated the Betting Against Beta factor (Frazzini & Pedersen, 2014) in R. This part is being revised.

### 4. Testing Price-Flow Feedback Loops: NVIDIA & the SMH ETF

*Financial econometrics, 2025*

Can an ETF inflate its own underlying stocks just by attracting hype? Rising prices attract inflows, the fund buys more shares, and prices go up again. I wanted to see if this loop was at work during the AI rally.

Using daily data from 2022 to 2025, I ran bubble diagnostics (SADF), a VAR(4), Granger causality tests and impulse responses.

**Takeaway:** investors chase performance. When NVIDIA rises, money flows into SMH a few days later. I found no evidence of the reverse.

### 5. Article 9 Climate Fund

*Green finance, Master 272, with [Tom Nguyen Ngoc](https://www.linkedin.com/in/tom-nguyen-ngoc-27831025b/) and [Steeve Cheng](https://www.linkedin.com/in/steeve-cheng/), 2026*

An academic exercise on a fictional fund: 66 stocks, 83% fewer financed emissions than the MSCI World and a 4.3% tracking error. A stricter backtest showed no outperformance, so its case rests on climate impact.

### 6. Computational Complexity of Rationality

*General equilibrium theory, ITAM, autumn 2024, with [Patricio Arias](https://www.linkedin.com/in/patricioariaslpz/)*

We connected economic theory with computer science, starting from Cherchye, Demuynck and De Rock (2011), who test whether consumer choices are rational with a mixed-integer program. We prove that a proposed solution can be verified in polynomial time, which places the problem in the NP class.

---

**Contact:** cloe.zoe.legrand@gmail.com · [LinkedIn](https://www.linkedin.com/in/clo%C3%A9-legrand-6a239b227/)
