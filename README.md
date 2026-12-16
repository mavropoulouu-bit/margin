# Margin

[Try the sample ledger](https://mavropoulouu-bit.github.io/margin/)

Margin is a monthly spending tracker built with HTML, CSS and vanilla JavaScript. Pick a month in the chart, then click **Food** to see how much went on groceries and coffee.

The sample ledger has six months of fictional entries. **My ledger** starts empty. Both are stored in the current browser. Clearing site data removes saved entries, so use fictional data for the demo.

## How it works

- Amounts are stored as integer cents. Monthly net is income minus expenses.
- The chart shows the selected month and the previous five months. Category filters narrow the entry list while the chart keeps the full monthly totals.
- **Export ledger** creates a SQL script for the selected ledger, including a table, the entries and two queries for monthly net and spending by category. Run it in an empty SQLite database. The export contains the ledger entries in plain text.

To run locally, open `index.html` in a browser. No build step is needed.
