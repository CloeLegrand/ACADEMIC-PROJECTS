# Option Pricer: Binomial and Trinomial Trees

Python pricer for European and American options, with Doryan Lochet. Quantitative computing course, Master 272, October 2026.

[Report](report.pdf) and [slides](slides.pdf), in French.

![Binomial tree drawn by the pricer](figures/tree.png)

## What it does

- Binomial and trinomial recombining trees
- Discrete dividends and early exercise
- Greeks by finite differences, with a study of the best shock size
- Black-Scholes on the last step (BBS), to smooth convergence
- Branch pruning by probability or number of standard deviations
- Two builds: forward (faster) and backward (lighter)
- Inputs and results in Excel

## Results

European call, S = K = 100, r = 3%, volatility 25%, one year.

| Question | Finding |
|---|---|
| Precision | Trinomial BBS error below €0.001 with only 20 steps |
| Speed | Pruning makes pricing 4 to 5 times faster at 500 steps |
| Memory | Backward build peaks at about 1 MB, against 80 MB forward, at 500 steps |
| Trade-off | Forward runs 1.5 to 2 times faster than backward |

![Pricing error by strike, with and without BBS](figures/error-vs-strike.png)

## One design choice

The backward build needs to know which nodes were pruned on the way forward. We store this as a single integer per column, one bit per node. Reading a node's state takes one operation, with no list to search.

## Limitations

- BBS brings almost nothing for American options: it corrects the last step only, while early exercise matters at every date.
- The binomial tree gives an unreliable vomma. Use the trinomial tree.
- Volatility and interest rate are constant.

## Run it

```bash
pip install -r requirements.txt
python tests_tree.py
```

The tests check five properties: zero-strike call, put-call parity, convergence to Black-Scholes, early-exercise premium and dividend effect.

To price from Excel, fill in the yellow cells of `parametres_pricer.xlsx`, save and close the file, then run `main.ipynb`.

| File | Role |
|---|---|
| `tree.py` | Trees, Black-Scholes and Greeks |
| `excel_interface.py` | Reads inputs from Excel, writes results |
| `visualisation.py` | Draws the tree |
| `etudes.py` | Speed, memory and precision studies |
| `tests_tree.py` | Unit tests |
