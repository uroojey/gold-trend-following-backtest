# Gold Trading Strategy Backtest
![Strategy vs Buy & Hold](strategy_vs_benchmark.png)
Wanted to test if a simple moving average crossover strategy could beat just holding gold. 
Turns out it couldn't on its own - kept losing money to whipsaws in sideways markets. 
Added a trend filter to only trade when there's a clear direction, which helped a lot 
(Sharpe went from 0.73 to 0.85, close to buy-and-hold's 0.89).

## What I learned
Trend filters need to match the market's actual behavior - I tried a 200-day filter first 
and it made things worse because it was too slow to react. 100-day worked better.

## Running it
pip install yfinance pandas numpy matplotlib
python gold_strategy.py
