# PLP Data Analytics - Assignment 4: Student Performance EDA and Duka Board Visual Report

Two engagements in one repository: finding the story (EDA) and telling it (board report).

## Engagements
**1. County Education Office - student performance EDA.** 1,200 students (seed 55). Identifies which learners are most at risk and what is associated with better results. See `student_eda.ipynb`.

**2. Duka Electronics - H1 2026 board report.** 1,000 orders across five branches (seed 2026). A one-page visual report and live dashboard for a non-technical board. See `board_report.ipynb`, `reports/duka_board_report.png` and `dashboard.md`.

## How to run
```bash
pip install -r requirements.txt jupyter
python generate_data.py          # creates student_performance.csv and duka_sales.csv
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace board_report.ipynb
```
Run from the repository root so that `figures/` and `reports/` paths resolve.

## Five key EDA insights (Engagement 1)
1. **Study hours are the strongest real driver of scores.** r = 0.70 with average score; the trend line gives about +2.1 points per weekly study hour (R² = 0.50).
2. **Attendance matters, less strongly.** r = 0.36; the share of At Risk learners falls from about 24% (attendance below 70%) to about 3% (above 85%).
3. **Low study time is the sharpest risk marker.** About 21% of the lowest study-hour quartile are At Risk, versus under 1% of the highest.
4. **Public-school learners carry the risk.** 10.9% of Public learners are At Risk versus 1.5% of Private; the Private advantage (about 5.5 points) persists in every attendance band and study quartile.
5. **County and gender explain little.** County averages range 71-73 and At Risk shares 6-9% (Nairobi highest at 9.2%); gender averages differ by under 0.3 points.

*These are associations, not proven causes; see the Limitations section of the notebook.*

## Final one-page board report
![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary
Duka Electronics sold KES 71.8 million in the first half of 2026, but momentum is fading. Monthly sales peaked at KES 13.5 million in April and fell 19% to KES 10.9 million in June, the lowest month of the half.

The reason is laptops. They are only 22% of orders but bring in 58% of revenue, and a drop in laptop sales since April accounts for almost all of the decline. Tablets are our second-biggest line at 27% of revenue. Nairobi delivers 36% of sales, while Eldoret delivers 12%.

For the second half, we recommend three steps. First, protect and rebuild laptop sales through stock and targeted offers. Second, grow tablets so we depend less on one product. Third, help the smaller branches catch up with Nairobi. Online is a third of sales, so it is worth testing there first. The one-page report has the details.

## Repository contents
| Path | Purpose |
|---|---|
| `generate_data.py` | Student generator (seed 55) and Duka generator (seed 2026), unchanged |
| `student_eda.ipynb` | Engagement 1 EDA |
| `board_report.ipynb` | Storyboard, chart code, makeover and one-page report |
| `figures/` | EDA charts, plus `before.png` and `after.png` |
| `reports/duka_board_report.png` | Final one-page report |
| `dashboard.md` | Looker Studio link and screenshots |
| `requirements.txt` | Libraries used |
