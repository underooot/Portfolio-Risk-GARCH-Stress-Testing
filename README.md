# Portfolio Risk: GARCH Volatility and Stress Testing

How risky is a portfolio of 20 Indian stocks, and how much would it lose in a crisis? Built in Excel on 10 years of daily NSE prices.

## Business problem

Most risk reports give one volatility number for a portfolio. Real risk is not constant. It stays low for months, then jumps in a crisis, when the losses happen.

**Question:** how much could this portfolio lose in a crisis, and can a volatility model warn the manager early?

**Who uses the answer:** portfolio managers and risk teams, when setting limits and deciding when to hedge.

## Result

**The volatility alert came on 28 February 2020. The portfolio had fallen 11% by then, and fell another 29% by 23 March.**

![Portfolio value and volatility](images/portfolio_and_volatility.png)

### Crisis losses on a Rs 100 crore portfolio

| | Demonetisation (Nov-Dec 2016) | COVID-19 (Feb-Mar 2020) |
|---|---|---|
| Portfolio loss | Rs 5.0 crore | Rs 26.0 crore |
| Nifty 50 loss on the same amount | Rs 5.1 crore | Rs 28.1 crore |
| Largest fall from peak | 8.0% | 34.9% |
| Volatility, normal to crisis (a year) | 15.8% to 15.9% | 14.5% to 55.2% |
| Stocks that fell | 15 of 20 | 18 of 20 |

### Portfolio against the Nifty 50, 2016 to 2025

| | Portfolio | Nifty 50 |
|---|---|---|
| Return a year (CAGR) | 18.4% | 13.3% |
| Volatility a year | 16.0% | 16.1% |
| Sharpe ratio | 0.87 | 0.55 |

## Key findings

- **Diversification works in normal times, not in a crash.** It cut risk by 42% on average, but in COVID-19 almost every stock fell together.
- **The type of crisis matters.** Demonetisation hurt cement, jewellery and car companies. COVID-19 hurt metals, cars, engineering and banks.
- **One average number hides the danger.** In March 2020, actual risk was about 3.5 times the long-run level.

## Recommendations

1. Review or hedge the portfolio when GARCH volatility goes above 1.5 times its long-run level.
2. Add bonds and gold, since holding more Indian stocks did not protect the portfolio in a crash.
3. Keep some consumer goods stocks. They lost the least in COVID-19.
4. Repeat the stress test regularly and set a maximum loss limit.

## Method

1. Took daily prices for 20 stocks from 11 sectors and the Nifty 50: 2,478 trading days.
2. Adjusted prices for 18 corporate actions (bonuses, splits and demergers). Without this, a 1:1 bonus looks like a 50% crash.
3. Built an equal-weighted portfolio, 5% in each stock.
4. Estimated GARCH(1,1) for every stock and the portfolio with Excel Solver.
5. Measured losses, drawdown and volatility in both crises.

## Limitations

- The alert crossed its level 13 times in 10 years, and most were not followed by a crash. It is a signal to review, not to sell.
- GARCH settings were estimated on the full 10 years, so the 2020 alert is a look back, not a live forecast.
- The 20 stocks are today's large companies, which makes past returns look better than they would have been.
- Dividends are not included.

## Files

```
Portfolio_GARCH_Stress_Test.xlsx    Prices, returns, GARCH, stress tests and comparison
images/                             Chart
```

## Tools

Excel (formulas, Solver), GARCH(1,1), stress testing

## Contact

Utkarsh Suman | [LinkedIn](https://linkedin.com/in/utkarsh372)
