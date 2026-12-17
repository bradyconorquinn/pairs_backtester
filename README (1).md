# Pairs Trading Backtest: Visa (V) and Mastercard (MA)

I tested whether a pairs trading strategy built on 2018-2022 data would make money from 2023 onward. **It did not: it returned -6.06% after costs.**

## Method

1. **Pair selection from 2018-2022.** Tested these five pairs for cointegration (Engle-Granger).

   | Pair | p-value |
   |---|---|
   | V-MA | 0.003 |
   | KO-PEP | 0.056 |
   | HD-LOW | 0.068 |
   | XOM-CVX | 0.382 |
   | UPS-FDX | 0.898 |

   Only V-MA passed at 0.05. It also passed a stricter 0.01 cutoff that accounts for testing five pairs.

2. **Spread.** Regressed log V on log MA (beta = 0.813, alpha = 0.594). The half-life of the spread was 15 days.
3. **Rules, fixed before the test.** Enter when the z-score goes beyond +/-2, exit when it returns to 0, no stop-loss.
4. **Backtest (January 2023 to November 2026).** Beta, alpha, mean and standard deviation were frozen from training. Trades execute at the close one day after the signal. Positions total $1 across both stocks and are rebalanced daily.
5. **Costs (assumed).** 5 basis points per dollar traded and 0.5% per year to borrow shorted stock.

## Results

| | Before costs | After costs |
|---|---|---|
| Total return | -5.20% | -6.06% |
| Sharpe ratio | -0.27 | -0.32 |
| Max drawdown | -8.43% | -8.99% |

The strategy made 2 trades and held a position on 695 of 981 days. The first trade closed with a gain. The second was still open at the end of the test and more than erased that gain.

![Growth of $1 after costs](equity.png)

## Why it failed

This analysis was done after seeing the results.

- The cointegration p-value from 2023 onward was 0.164, so the test no longer finds good evidence that the pair is cointegrated.
- The z-score reached about 7.5. V became roughly 20% more expensive relative to MA than the training relationship predicted, and the gap had not closed.

![Z-score from 2023 onward](zscore_test.png)

## Limitations

- Two trades are far too few to judge pairs trading in general.
- One pair and one train/test split.
- Sharpe ratios do not subtract a risk-free rate, and interest on cash is ignored.
- Price data is from Yahoo Finance, which can revise adjusted prices.

## Possible next steps

These are untested, and since I have now seen 2023-2026, any results on that period would not be a clean out-of-sample test.

- Re-estimate beta on a rolling window.
- Add a stop-loss or a maximum holding period.
- Test more pairs across several train/test windows.

## Tools

Python, NumPy, pandas, statsmodels, yfinance, Matplotlib
