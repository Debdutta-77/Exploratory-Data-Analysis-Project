# Exploratory-Data-Analysis-Project

**Retail Sales Performance Evaluation -**  Top-line revenue growth can often obscure underlying margin decay. The goal of this analysis is to transition from basic descriptive metrics to actionable unit economics and risk identification.

**Project** - https://github.com/Debdutta-77/Exploratory-Data-Analysis-Project/blob/main/Retail_sales_performance_evaluation.ipynb

**Tech Stack:** Python (Pandas, NumPy, Matplotlib, Seaborn), Statistical EDA, RFM Customer Segmentation

**Executive Summary**

An exploratory data analysis of **9,994 retail transaction records** was conducted to evaluate profit margins, discount elasticity, and customer loyalty dynamics. While top-line sales reached **$2.29M**, profit margin variance revealed severe net profit erosion driven by uncontrolled promotional discounting and underperforming furniture product lines.

**Key Insights:**

**The Discount Cliff:** Orders with aggressive discounting (>30%) resulted in a cumulative loss of -$125,007 (average net margin of -91.5%), whereas non-discounted orders generated +$320,987 in profit (34.0% net margin).

**Revenue Traps:** The Tables (-$17,725) and Bookcases (-$3,472) sub-categories are primary profit drains due to heavy average discounting (21%–26%).

**High-Value Churn Exposure:** 158 At-Risk customers (representing $3,802 in historical average spend per customer) show low recent activity, posing a significant churn risk to recurring revenue.



**Strategic Recommendations**

1. Implement a strict policy limit capping promotional discounts at 20% maximum. Restricting aggressive discounting (>30%) would prevent over $125,000 in net margin erosion.
<img width="790" height="390" alt="profitdriver" src="https://github.com/user-attachments/assets/677c6998-15eb-4ac5-9712-91372e63a88f" />


2. Re-evaluate supplier pricing and shipping cost pass-throughs for Tables and Bookcases. If unit margins cannot reach positive territory, transition these items to custom order or drop-ship models.
<img width="989" height="590" alt="productperformance" src="https://github.com/user-attachments/assets/3e6d2bbb-b776-4d21-a01f-80cdb2913158" />


3. Deploy automated lifecycle marketing to re-engage the 158 At-Risk accounts. A 10% win-back rate on this high-value cohort represents over $60,000 in recovered revenue.
<img width="790" height="390" alt="rfm" src="https://github.com/user-attachments/assets/619896a5-29d3-4562-b52e-8c292d52d415" />
