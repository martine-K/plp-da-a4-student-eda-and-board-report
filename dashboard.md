# Duka Electronics - Looker Studio Dashboard

**Live dashboard (public link):** PASTE_YOUR_LOOKER_STUDIO_LINK_HERE

## Screenshots
![Scorecards and trend](figures/dashboard_1.png)
![Breakdowns and filters](figures/dashboard_2.png)

## What the dashboard shows
- **Scorecards:** total revenue, orders, average order value
- **Trend:** monthly revenue (line)
- **Breakdowns:** revenue by product, branch and channel
- **Filter controls:** date range, branch, product, channel

## Build notes
1. Upload `duka_sales.csv` to Google Sheets and add a calculated field `revenue = quantity * unit_price`.
2. In Looker Studio, connect the sheet as a data source and set `order_date` as a Date type.
3. Add the scorecards, line chart and bar charts above, then add the filter controls.
4. Share > Manage access > "Anyone with the link can view", and paste the link above.
