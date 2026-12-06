# Goalwise web planner

This is a dependency-free static website version of `Financial_Goal_Planner.xlsx`.

## Run it locally

Open `index.html` in a browser. If the browser blocks local scripts, run any static file server from this folder, for example:

```text
npx serve .
```

## Publish it

The simplest options are:

1. Create a GitHub repository, upload `index.html`, `styles.css`, and `app.js`, then enable **Settings → Pages**.
2. Drag this folder into Netlify Drop.
3. Upload the three files to any normal web host.

No database or backend is required for this version. User entries are stored in that user’s browser with `localStorage`; the Reset demo button restores the sample data.

## Workbook behavior carried over

- Goals: today’s cost, target date, inflation, years remaining, and future target.
- Retirement calculator: career end, full retirement, life expectancy, expenses, inflation, semi-retirement income, and post-retirement return.
- Investments: lump sum, monthly SIP, return assumption, investment type, and allocation across goals.
- Allocation status: no goals, under 100%, 100%, or over 100%.
- Dashboard: future target, current fund value, projected funding, gap, status, progress bars, and a suggested additional SIP.

The projections are illustrative and should not be treated as financial advice. Before using this publicly, validate the calculation rules with a qualified financial professional and consider adding a privacy notice and an export/import feature.
