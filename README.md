# Expense Ledger

This small demo exists solely to test how Fusion Harness takes a feature from a GitHub issue to a reviewed pull request.

Serve this directory with a static web server and open `index.html` in a browser. Enter an expense name and a USD amount, then select **Add expense**. Entries are saved in the browser's `localStorage` for that origin. No backend or build step is required.

## Browser check

1. Open the page in a fresh browser profile. The expense list should be empty and the total should be **$0.00**.
2. Add **Lunch** for **28.50** and **Transit** for **4.00**. Confirm both names and amounts appear and the total is **$32.50**.
3. Refresh the same page. Confirm both entries and the **$32.50** total remain.
