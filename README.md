# Anti-Fraud SQL Analysis — Video Games

Exploratory analysis of cheating patterns across 8 countries (2010–2024)
using SQL (DuckDB) and Python, oriented toward fraud monitoring use cases.

## Skills practicing
- SELECT, WHERE, ORDER BY, GROUP BY
- Aggregations: SUM, AVG, COUNT, MAX
- Metric design: ban rate, repeat offender tracking
- Executive dashboard with matplotlib

## Dataset
1,000 records · 8 countries · 2010–2024  
Columns: year, country, cheater_reports, confirmed_bans,
estimated_cheater_percentage, suspended_accounts, repeat_offenders
Kaggle link (https://www.kaggle.com/datasets/paquitogarcia/cheaters-in-videogames?select=video_game_cheaters_dataset_en.csv)

## Key findings
- 2019 had the highest confirmed bans (99,259 total)
- Colombia leads historically in cheater reports
- Ban rate and cheat percentage remain structurally stable across years,
  suggesting a systemic problem rather than isolated incidents