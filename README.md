# Supply Chain Analytics Dashboard

![Supply Chain Analytics Dashboard](Supply_Chain_Dashboard.png)

## What I wanted to find out
Why are so many orders delivered late, and which products bring in the most profit?

## The data
I used the DataCo Smart Supply Chain dataset. It's a public practice dataset with about 180,520 rows and 54 columns, covering orders, shipping modes, regions, product categories, sales and profit. Since it's practice data, the numbers aren't from a real company.

## Tool
Tableau Public

## What I did
- Loaded the data and made a Late Delivery Rate field from the "Late delivery risk" column (1 means late or at risk of being late, 0 means on time).
- Built 4 KPIs: late delivery rate, total sales, total profit and total orders.
- Built 4 charts: late delivery by shipping mode, late delivery by region, profit by category, and the sales trend by month.
- Put everything together in one dashboard.

## What I found
- About 54.8% of orders are late or at risk of being late. That's more than half.
- First Class shipping is the worst. Almost every First Class order is flagged as late, and Second Class is also high, at around 80%. Standard Class and Same Day are lower.
- The late rate is almost the same in every region, so the problem looks like it comes from the shipping mode, not the location.
- Fishing is the most profitable category (about 756K), followed by Cleats and Camping & Hiking.
- Sales stay steady at roughly 1M a month. They drop sharply at the very end of the data (late 2017), but this is most likely because the last months are incomplete, so I don't treat it as a real sales drop.
- Overall numbers: 36.8M in sales, 3.97M in profit and 65,752 orders.

## What I would suggest
- Look at why First Class and Second Class are late so often. Either the delivery promise is too short or the carrier isn't keeping up.
- Give customers more realistic delivery estimates for the fast options.
- Keep a close eye on the top profit categories so late deliveries don't hurt them.

## Files
- `Supply_Chain_Dashboard.png`: screenshot of the dashboard
- the Tableau workbook
- Dataset: DataCo Smart Supply Chain on Kaggle (not uploaded here because the file is large)

## Live dashboard
https://public.tableau.com/app/profile/kommu.sri.lakshmi/viz/SupplyChainAnalyticsDashboard_17979303784870/Supply-ChainAnalyticsDashboard
