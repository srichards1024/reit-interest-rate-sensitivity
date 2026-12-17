# How Interest Rates Hit Different Types of Real Estate

When the 10-year Treasury yield rises, which property types get hurt most: industrial, office, apartments, retail, or data centers?

**Short answer:** rising rates hurt all five, by roughly similar amounts. From 2022 on, no two property types are statistically different.

![Estimated return when the 10-year yield rises 0.10 points, by property type and time period](images/rate_effect.png)

## What I found

Estimated move when the 10-year yield rises 0.10 points, after accounting for the stock market:

| Property type | All weeks | Without COVID | 2022 onward |
|---|---|---|---|
| Data centers | -0.72% | -0.74% | -0.55% |
| Industrial | -0.69% | -0.72% | -0.63% |
| Apartments | -0.64% | -0.67% | -0.52% |
| Office | -0.45% | -0.52% | -0.50% |
| Retail | -0.36% | -0.53% | -0.48% |

- **My hypothesis was wrong.** I expected retail to be hurt most and apartments least.
- **Retail's low sensitivity was partly a COVID effect.** Without those weeks, the gap between retail and apartments is no longer statistically significant.
- **Offices fell the most in 2022-23 (about 51%) without being the most rate-sensitive.** Something else, probably remote work, explains much of that drop.

## How it works

- **Data:** 18 REITs and SPY from Yahoo Finance, and the 10-year Treasury yield (DGS10) from FRED, January 2015 to December 2026
- **Method:** regress weekly returns for each property type on the stock market and the change in the 10-year yield, with Newey-West standard errors
- **Checks:** without COVID, before and after 2022, and pairwise tests between property types

## Limitations

This shows a pattern, not proof that rates caused the moves. It only includes REITs that still trade today, data centers have just two companies, and REIT stock prices aren't the same as building values.

## Run it

```
pip install -r requirements.txt
```

Then open `reit_rate_sensitivity.ipynb` and run all cells. It downloads the data itself.
