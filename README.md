# skill or luck?

Does "buy last week's best-performing stock" actually work, or does it just look like it does?

## What I found

The rule made money, but random picking made more.

- My rule: 0.195% per week on average
- Picking at random: 0.281% per week on average
- About 80% of 1,000 random pickers matched or beat my rule

I found no evidence that the rule has skill.

## How it works

1. Download prices for 10 large US companies, 2015 to 2025
2. Each week, pick the stock that rose the most
3. Hold it for the next week and record the return (573 trades)
4. Compare the average with 1,000 random pickers

To count as interesting, 5% or fewer of the random pickers should match the rule.

## Limits

- I chose companies already known to be successful, which raises all the returns
- Trading fees are not included
- I tested one rule on 10 stocks

## Tools
Python, pandas, yfinance

