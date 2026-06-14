# Sales & Revenue Analysis Dashboard

An interactive, single-page dashboard for exploring sales and revenue data — built with plain HTML, CSS, and JavaScript using [Chart.js](https://www.chartjs.org/) and [PapaParse](https://www.papaparse.com/). No build step, no backend, no dependencies to install.

## Features

- **KPI cards** — Total Revenue, Units Sold, Orders, and Average Order Value, each with a sparkline and a trend indicator vs. the prior period
- **Revenue & Units trend chart** — combo line/bar chart, switchable between daily, weekly, and monthly views
- **Top Performing Products** — horizontal bar chart of best sellers by revenue
- **Revenue by Category** — donut chart showing category mix
- **Revenue by Region** — bar chart comparing regional performance
- **Product Leaderboard** — ranked table with revenue share
- **Filters / slicers** — date range, category, and region, all updating the dashboard live
- **CSV import** — load your own sales data; column names are matched flexibly (e.g. `date`, `product`, `category`, `region`, `units`/`quantity`, `revenue`/`sales`/`amount`)
- **Sample dataset** — ~18 months of generated sample data loads automatically so the dashboard works out of the box

All data processing happens in your browser. Nothing is uploaded anywhere.

## Getting started

### Option 1 — Open locally
Just open `index.html` in any modern web browser.

### Option 2 — Host with GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`, choose the `main` branch and `/ (root)` folder.
4. Save — your dashboard will be live at `https://<your-username>.github.io/<repo-name>/`.

## Using your own data

Click **Import CSV** and upload a file with columns similar to:

| date       | product             | category    | region | units | revenue |
|------------|---------------------|-------------|--------|-------|---------|
| 2026-01-05 | Aurora Desk Lamp    | Electronics | North  | 2     | 84      |
| 2026-01-07 | Nimbus Backpack     | Lifestyle   | West   | 1     | 58      |

A ready-to-edit template is included as [`sample_data_template.csv`](./sample_data_template.csv), or click **Download CSV template** inside the dashboard.

Notes:
- `date` and `product` columns are required; `category`, `region`, `units`, and `revenue` are optional.
- If `revenue` isn't provided but `price` (unit price) is, revenue is calculated as `price × units`.
- Column names are matched case-insensitively against common variants (`order date`, `sales`, `qty`, `amount`, etc.).

## Project structure

```
.
├── index.html                  # the dashboard (HTML + CSS + JS, single file)
├── sample_data_template.csv    # example CSV in the expected format
└── README.md
```

## Tech stack

- HTML5 / CSS3 / vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) (via CDN) for charts
- [PapaParse](https://www.papaparse.com/) (via CDN) for CSV parsing

## License

MIT — feel free to use, modify, and share.
