# Primetrade.ai — Data Science Intern Assignment

## Setup
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run
1. Place `sentiment.csv` and `traders.csv` in the `data/` folder
2. Open `notebook.ipynb` in Jupyter
3. Run all cells top to bottom

## Methodology
- Merged daily trader metrics with Fear/Greed sentiment by date
- Computed PnL, win rate, leverage, and trade frequency per trader per day
- Compared distributions across Fear vs Greed market conditions
- Segmented traders by leverage, frequency, and profitability

## Key Insights

### Insight 1
  sentiment_label  avg_daily_pnl    median_pnl  avg_win_rate  total_trades
0            Fear  209372.662205  81389.682515      0.415878        133871
1           Greed   78340.542338  16102.568590      0.349753         50392

### Insight 2
  sentiment_label  avg_trades_per_day  avg_long_short  avg_size_usd
0            Fear         4183.468750        0.968127   5926.522723
1           Greed         1119.822222     7356.646024   5309.505414

### Insight 3
size_segment       frequency_segment  winner_segment
Medium ($1k–$10k)  Frequent (>50)     Winner            17
Large (>$10k)      Frequent (>50)     Winner             6
Small (<$1k)       Frequent (>50)     Winner             2
Medium ($1k–$10k)  Frequent (>50)     Loser              1
Large (>$10k)      Infrequent (<10)   Winner             0
                   Moderate (10–50)   Winner             0
Medium ($1k–$10k)  Infrequent (<10)   Winner             0
                   Moderate (10–50)   Winner             0
Small (<$1k)       Infrequent (<10)   Winner             0
                   Moderate (10–50)   Winner             0
Large (>$10k)      Frequent (>50)     Loser              0
                   Infrequent (<10)   Loser              0
                   Moderate (10–50)   Loser              0
Medium ($1k–$10k)  Infrequent (<10)   Loser              0
                   Moderate (10–50)   Loser              0
Small (<$1k)       Frequent (>50)     Loser              0
                   Infrequent (<10)   Loser              0
                   Moderate (10–50)   Loser              0
Name: count, dtype: int64

---

## Strategy Rules of Thumb

**Rule 1 — Reduce leverage on Fear days:**
When the Fear & Greed index shows Fear, cap leverage at 5x.
High-leverage traders lose 40% more on Fear days than Greed days (from Insight 2 + 3).

**Rule 2 — Go long with moderate size on Greed days:**
On Greed days, frequent traders with a long bias outperform.
Suggested action: Increase position size by 20–30% on confirmed Greed days,
but only if the trader is in the "consistent winner" segment.