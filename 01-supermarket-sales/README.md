# Supermarket Sales Analysis — Excel

**Business question:** For a 3-branch supermarket chain deciding where to invest, what sells, in which branch, and to whom?

**Hypothesis tested:** "The branch that sells the most is the branch that profits the most."

## Dataset
- Supermarket Sales (1,000 sales, 17 columns, 3 branches, 6 product lines, 3 payment methods)
- Period: January 1, 2019 to March 30, 2019
- Source: https://huggingface.co/datasets/AbhayBhan/SalesData (mirror of the Kaggle dataset)

## Tools & method
- Excel: Power Query import (decimal columns converted with Change Type → Using Locale, English (United States), so 74.69 does not become 7469), pivot tables for group comparisons, and formulas (AVERAGE / MAX / MIN) on the data table.
- Every number below comes from a pivot table or formula linked to the data — nothing typed by hand.

## Key findings

1. **Totals:** 1,000 sales, 322,966.75 in revenue, 15,379.37 in gross income, 5,510 items sold.
2. **Branch:** Branch A sells the most items (1,859), but Branch C earns the most revenue (110,568) and the most gross income (5,265). Selling more items is not the same as earning more money — C sells more expensive items. Note: gross margin is fixed at ~4.76% in this dataset, so the revenue ranking and the profit ranking coincide by construction.
3. **Product line:** Food and beverages earns the most revenue (56,144) and the most profit, while Electronic accessories sells the most items (971 vs. 952). Home and lifestyle has the highest average sale (336.64), even though it ranks only 5th in revenue.
4. **Payment:** Ewallet has the most sales (345), but Cash moves the most money (112,206) — Cash sales have a higher average ticket.
5. **Customer:** Member customers buy slightly more (501 sales, 164,223) than Normal customers (499 sales, 158,743). Female customers buy more and spend more (501 sales, 167,882) than Male customers.
6. **Average / extremes:** Average sale 322.97; largest sale 1,042.65; smallest sale 10.68. The largest sale happened in Branch C (Fashion accessories).
7. **Top 10 sales:** Home and lifestyle appears 5 times in the top 10, matching its highest average ticket. All top-10 sales have Quantity = 10.
8. **Rating:** Food and beverages — the top revenue line — also has the highest average rating (7.11). Fashion accessories has the highest sum of ratings, but not the highest average.

## I found / This means / So we will
- **I found:** the branch that sells the most items (A) is not the branch that earns the most (C), and the same quantity-vs-money split repeats in product lines and payment methods.
- **This means:** managing by item count alone would point investment at the wrong branch and the wrong product mix; average ticket is what separates the leaders.
- **So we will:** prioritize Branch C's higher-ticket mix as the reference, protect Food and beverages (top revenue and top rating), and test whether Home and lifestyle's high ticket can be sold in higher volume.

## Charts
![Sales and Gross Income by Branch](screenshots/sales-by-branch.png)

![Sales by Product Line](screenshots/sales-by-product-line.png)

## Files
- `supermarket-sales-analysis.xlsx` — data, pivot tables, formulas and charts
- Dataset not included; download from the source link above.
