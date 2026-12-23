# Personal Finance Analysis — Excel

**Business question:** A client with a fixed salary and rent to pay cannot save money. Where does the money actually go, and what would change if she followed her own budget?

## Dataset
- Personal Finance (806 transactions, 6 columns: Date, Description, Amount, Transaction Type, Category, Account Name) plus a monthly Budget table (19 categories)
- Period: January 1, 2018 to September 30, 2019 (21 months)
- Source: Kaggle — `bukolafatunde/personal-finance`

## Tools & method
- Excel: Power Query import (US-format CSV converted with Change Type → Using Locale, English (United States), so decimals and dates parse correctly on a Portuguese (Brazil) regional format), then formulas only — no PivotTable in this project.
- `SUMIF` / `SUMIFS` for totals by type, category and month; `UNIQUE` to list categories and months; a `YearMonth` helper column with `TEXT` to group transactions by month; `XLOOKUP` to match actual spending to the budget by category name; `AVERAGEIFS` and `COUNTIFS` for average expense and transaction counts.
- Every number below comes from a formula linked to the data — nothing typed by hand.

## Key findings

1. **Totals:** 806 transactions. Total credit (money in) 124,269.76; total debit (money out) 96,083.78; recorded balance +28,185.98. Largest single amount 9,200.00; smallest 1.75.
2. **Spending by category:** The largest debit category is Credit Card Payment (33,041), followed by Mortgage & Rent (24,754) and Home Improvement (19,092). Groceries (2,795) and Utilities (2,776) are far behind. Important: Credit Card Payment is not new spending — the purchases already sit in their own categories, so adding it on top counts the same money twice. It is excluded from the category chart for that reason.
3. **Spending by month:** Highest-spending month was June 2019 (11,999.60), followed by May 2018 (11,392.03) — both driven by large Home Improvement payments. Lowest was August 2018 (2,396.18). Income stayed comparatively stable while spending spiked.
4. **The real problem:** In a normal month she spends roughly 3,000 against roughly 5,500 of income. The damage comes from occasional large expenses — home renovation above all — not from everyday spending. Without a reserve for them, they land on the credit card and turn into months of bill payments.
5. **Actual vs. budget:** Home Improvement is the category that truly broke the plan: about 909 per month spent against 250 budgeted, almost 4× the plan. Mortgage & Rent ran about 1,179 per month against 1,100 budgeted. Groceries stayed under plan (about 133 vs. 150).
6. **Average and largest expense:** Average debit 139.66; largest single expense 9,200.00 (Home Improvement).
7. **Transaction counts:** Groceries has the most transactions (105), followed by Restaurants (81) — frequent, small spending, not where the money leaks.
8. **If she followed the budget:** Paycheck income averages about 4,464 per month (93,750 over 21 months). The full monthly budget totals 2,351. Following it would leave about **2,113 per month** to save.

## I found / This means / So we will
- **I found:** everyday categories are mostly under control; the budget breaks on large, occasional Home Improvement spending (909/month vs. 250 planned), and Credit Card Payment (33,041) is the echo of those spikes, not a separate expense.
- **This means:** cutting groceries or restaurants would not fix her savings problem. The leak is unplanned big-ticket spending with no reserve behind it.
- **So we will:** build a reserve for large occasional expenses first, cap or stage renovation spending against the 250/month plan, and keep the categories that already respect the budget as they are. On paper, the plan she already wrote would free about 2,113 per month.

## Charts
- Expenses by Category (bar chart; Credit Card Payment excluded to avoid double counting, Paycheck excluded because it is income)
- Income vs Expenses by Month (column chart)

## Files
- `personal-finance-analysis.xlsx` — data, formulas and charts
- Dataset not included; download from the source above.
