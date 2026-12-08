# Business Brief – E-commerce Sales Trend Analysis

## Context
This analysis explores 2,000 simulated e-commerce orders generated with NumPy for the InternCircle Project 03 task. The data covers 2025, four product categories, and customer IDs from a pool of 300. It is synthetic practice data, not real customer or business data.

## Key Findings
- **Best revenue month:** 2025-02 with 232,027.20 in simulated revenue.
- **Lowest revenue month:** 2025-08 with 179,783.75 in simulated revenue.
- **Top category by total revenue:** Fashion (853,984.93).
- **Top category order count:** 700; average order value: 1,219.98.
- **Customer concentration:** the top 10% of customers (30 of 300) account for 18.94% of simulated revenue.
- **Highest-spending customer:** customer ID 226, with 18,140.15 in simulated spend.

## Recommendations
1. **Plan around monthly variation.** Review the best and lowest revenue months and plan inventory and promotional tests before weaker periods. Track the next month's revenue to measure impact.
2. **Use category-level evidence for allocation.** Give the leading category a focused stock and marketing review, while comparing average order value and order count so decisions are not based on revenue alone.
3. **Test a retention programme for valuable customers.** Pilot a loyalty or repeat-purchase offer for high-spending customers and measure repeat orders and revenue contribution before scaling.

## Next Steps
Validate these patterns with an approved real transaction dataset, check for returns/discounts and customer identity consistency, and repeat the analysis over multiple years before making operational decisions.

## Data Note
**Generated / simulated data was used.** The sample generator follows the structure in the InternCircle Project 03 learner guide and uses a fixed random seed (`42`) for reproducibility. All monetary values are in the dataset's simulated units; no currency was specified by the guide.
