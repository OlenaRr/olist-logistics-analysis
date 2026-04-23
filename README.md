# Olist E-Commerce Analysis: Improving Customer Satisfaction Through Logistics

## Project Overview: 
Analysis of the Brazilian e-commerce dataset to identify the root causes of negative customer reviews and propose data-driven business solutions for order fulfillment and logistics.

## The Business Problem:
Customer satisfaction is directly tied to retention and revenue. The objective of this project is to analyze the customer journey to identify why customers leave poor reviews (1-2 stars) and how Olist can structurally mitigate these issues to improve the overall platform rating.

## Data & Tools Used:
* **Data Source:** Olist Brazilian E-Commerce Dataset
* **Languages & Libraries:** Python (Pandas, NumPy)
* **Visualization:** Matplotlib, Seaborn

## Executive Summary:
* The actual delivery time correlates more strongly with negative ratings (-0.33) than the mere fact of missing the estimated delivery date (-0.27). Customers value absolute speed more than accurate, but long, estimates.
* Only 15.5% of sellers (476 individual merchants) are responsible for 80% of all negative customer reviews.
* Customer patience expires after 3 days of delay. The average rating drops from 4.1 (on-time) to 3.6 for delays of 1–3 days, then crashes to 2.2 for 4–7 days — the largest single drop in the dataset (~1.4 points). Beyond 7 days, scores collapse to 1.7.
* States like MA, ES, PE, BA and RJ suffer from compounded issues originating from both poor seller fulfillment and last-mile delivery failures

## Visual Highlights: 
![H1 - Impact of Delivery Performance on Customer Satisfaction (Correlation)](visuals/h1_1.png)
![H1 - Average Rating by Delivery Performance](visuals/h1_2.png)
![H1 - Logistics Performance: SLA Fulfillment](visuals/h1_3.png)
![H2 - Pareto Analysis: Concentration of Customer Dissatisfaction](visuals/h2.png)
![H4 - Top 10 Worst States](visuals/h3.png)​


## Actionable Recommendations:
1. Immediately audit, penalize, or offboard the top 476 sellers causing 80% of negative reviews to instantly protect the platform's reputation.
2. Artificially extend the Estimated Time of Arrival (ETA) by 1-3 days for high-risk delivery zones (such as RR, MA, AL, PA) to avoid the critical 1-3 day delay penalty on review scores.
3. Prioritize seller recruitment in underserved northern states (RR, PA, AM) to minimize logistical distances. In the long term, consider regional micro-warehouses to bypass chronic last-mile delivery failures in remote regions.

## Limitations:
* Hypotheses 1 and 3 are based exclusively on delivered orders. Cancelled, unavailable, and in-progress orders were excluded as delivery metrics are not applicable. Their inclusion would likely strengthen the negative correlations observed.
* Hypothesis 2 covers only orders fulfilled by a single seller (98.7% of the dataset). Multi-seller orders (1.3%) were excluded due to review attribution ambiguity — a single review score cannot be fairly assigned to one merchant when multiple sellers are involved.
* Customer satisfaction is measured solely through review scores (1–5 stars). Other signals such as return rates, repeat purchase behavior, or customer complaints are not included in this dataset.
* The dataset spans 2016–2018. Seasonal demand spikes (e.g., Black Friday) or year-over-year platform improvements are not accounted for in the aggregated analysis.
* Regional analysis is conducted at the Brazilian state level. Intra-state variation — such as rural vs. urban delivery performance — is not captured.


