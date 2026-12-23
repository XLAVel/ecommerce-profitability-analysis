# E-commerce Profitability Analysis (Excel)

![Overview of results](screenshots/overview.jpg)

An Excel analysis of 2,000 online orders after product costs, shipping, fees, discounts and returns: which sales actually make money, and where to cut 20% of the marketing budget.

> **Sample data.** This is a practice case with a sample dataset covering January 2024 to January 2026. It shows the method, not a real company's results.

Full write-up: [case study on my portfolio](https://xavierveloso.com/projects/ecommerce-profitability/)

## Findings

- **Every category makes a profit before marketing.** Overall, $236,318 of net revenue leaves $56,334, a 23.8% margin.
- **Shipping holds Books back.** Electronics keeps 31.1% of net revenue and Books keeps 11.9%. Shipping takes 27.9% of the list price on Books, against 13.5% on Electronics.
- **Fees turn Marketplace from second best to last.** It earns $34.37 an order before the platform fee and $15.40 after it.
- **Orders under $50 lose money.** They are a quarter of all orders and lose $3.54 each on average.
- **The marketing numbers don't match the orders.** The ad platforms together claim 29 times the sales in the order file, so that needs settling before any big cut.

## Recommendations

1. **Start the marketing cut with Email.** It is the only platform where the saving is bigger than the profit given up.
2. **Cap discounts at 10%.** Deeper discounts went to 526 orders whose baskets were no bigger.
3. **Charge shipping on orders under $50.**

## The workbook

The Excel workbook runs on live formulas, so changing the discount cap, shipping fee or depth of the cut updates every sheet.

| Budget cut | Summary |
|---|---|
| ![Budget Cut sheet](screenshots/budget-cut.jpg) | ![Summary sheet](screenshots/workbook-summary.jpg) |

## Files

| File | What it is |
|---|---|
| `orders.csv` | The 2,000 orders, with revenue, costs, fees, refunds and profit |
| `marketing_spend.csv` | Monthly spend and reported revenue for six ad platforms, 2024 and 2025 |
| `screenshots/` | The results overview and two sheets from the workbook |

## Author

**Xavier Veloso** · [Portfolio](https://xavierveloso.com/) · [LinkedIn](https://www.linkedin.com/in/xavierveloso/)
