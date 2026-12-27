# ApnoMart Q2 2026 Executive Dashboard

**Hafsa Fathima** · ApnoAI Data Analytics Internship, final project (The Insight Board)

![Dashboard](dashboard.png)

**Tool used:** Python (pandas) and Plotly, built as an interactive HTML dashboard.

**Data:** 1,200 ApnoMart orders from 1 May to 28 October 2026. The project brief uses the title "Q2 2026"; all figures cover the full dataset.

## Key numbers

| Total sales | Total profit | Orders | Profit margin |
|---|---|---|---|
| ₹162.6 L | ₹44.2 L | 1,200 | 27.2% |

## Three insights

1. **Revenue is evenly spread.** Furniture leads with ₹35.2 L (21.6% of sales) and Electronics is last with ₹29.6 L (18.2%). Growth has to come from pricing and margin.
2. **Electronics is the weak spot for profit.** Its margin is 18.9%, against 34.8% for Office Supplies. It stays low even at full price, so costs and list prices need attention.
3. **Discounts barely change what customers buy.** Orders at 25% off averaged 5.9 units, against 5.7 at full price. Discounts cost ₹24.3 L in total.

**Recommendation:** Cap discounts at 10% next quarter, starting with a one-month test in one region. If order volumes hold, this is worth about ₹5 L a quarter.

The full write-up is in [insights.pdf](insights.pdf).

## Interactive dashboard

Download [dashboard.html](dashboard.html) and open it in a browser.

- Filters for region, category and month range that update every KPI and chart
- Three pages: Revenue overview, Profitability, Customers
- Calculated field: Profit Margin % = SUM(Profit) ÷ SUM(Sales)
- Heatmaps, a discount vs profit scatter plot, a payment donut chart and custom tooltips

## AI usage

Claude (AI) was used to build the dashboard code, analyse the data and draft the insights.
