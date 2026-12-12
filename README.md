# Supply Chain Analytics & Performance Power BI Dashboard

**This is a Business Intelligence solution designed for a B2B/B2C retail and distribution enterprise to monitor order fulfillment efficiency, audit regional product profitability, and eliminate margin erosion across its supply chain. By transforming raw transactional order logs ($2.30M across 793 accounts) into an interactive Star Schema model, this project empowers operations and commercial leadership to track delivery lead times, pinpoint loss-making SKU categories, simulate discount ceiling policies, and retain high-value accounts before churn occurs.**

**Executive Summary**
While the retail business generated $2.30M in total sales and $286K in net profit (an overall 12.47% net margin) across 793 active customers, bottom-line profitability is heavily constrained by unstructured discounting and regional product losses.
This Power BI Star Schema dashboard uncovered $125.0K in direct profit leakage from aggressive (>30%) discounting and isolated 203 At-Risk customer accounts representing $638.45K in revenue exposure.

<img width="1742" height="892" alt="Screenshot 2026-12-12 193039" src="https://github.com/user-attachments/assets/fa98a51f-843d-431d-8925-eebe8ce30bf3" />

**Business Questions Answered**

1. At what exact discount percentage does promotional pricing stop driving profitable volume and begin eroding unit economics?
2. Which sub-categories are acting as high-revenue "Revenue Traps" (generating strong sales while draining net profit)?
3. Are profit losses uniform across the country, or are specific regions and product categories driving the margin drag?
4. How do monthly sales and profit trend across the 4-year cycle (2014–2017), and do holiday promotions compress Q4 margins?
5. Which high-value customers are slipping toward churn (At-Risk), and how much historical revenue is exposed if we fail to re-engage them?

**Analytical Insights**

1. Orders sold at full price (0% Discount) generate $0.32M ($320K) in profit at a healthy 29.51% weighted net margin. Margins compress gradually across 1–15% (12.75%) and 16–30% (9.21%), before collapsing into a -$0.13M (-$125.0K) net loss and a -48.16% weighted net margin once discounts exceed 30%.

<img width="522" height="287" alt="Screenshot 2026-12-12 193131" src="https://github.com/user-attachments/assets/8b80582b-0cb5-4a9d-93ef-25c2c51e6877" />

2. Profit is highly concentrated in Technology and core Office Supplies—led by Copiers ($56K), Phones ($45K), and Accessories ($42K). Conversely, three sub-categories operate as structural drains: Tables (-$18K), Bookcases (-$3K), and Supplies (-$1K).
Plotting Total Sales against Total Profit sized by Avg Discount % proves that Tables (~$206K sales) and Bookcases (~$115K sales) generate substantial top-line volume but sit below the $0K breakeven line due to oversized average discounts and high fulfillment overhead.

<img width="525" height="292" alt="Screenshot 2026-12-12 193111" src="https://github.com/user-attachments/assets/25630c27-bceb-401c-8f23-7321ecd493d2" />

<img width="382" height="288" alt="Screenshot 2026-12-12 193143" src="https://github.com/user-attachments/assets/8b4a1f74-55d3-4868-bb19-c9bfa65dbd98" />

3. Breaking down Net Margin % by Region and Category reveals that overall Furniture margin is just 2.49% (compared to 17.04% in Office Supplies and 17.40% in Technology). This drag is driven primarily by the Central Region, which posts a -1.75% net margin in Furniture and only 5.32% in Office Supplies (bringing Central's overall margin down to 7.92%, nearly half of the West Region's 14.94%).

<img width="370" height="288" alt="Screenshot 2026-12-12 193215" src="https://github.com/user-attachments/assets/f5782ddb-a1c8-4f0e-897e-e8f4a2044c72" />

4. Seasonality is seen in Monthly trend analysis (2014–2017). This confirms strong Q4 revenue spikes (peaking around $0.07M–$0.08M in November–December), alongside isolated loss-making months (2014-07 and 2015-01) caused by heavy off-peak clearance discounting.

<img width="525" height="290" alt="Screenshot 2026-12-12 193121" src="https://github.com/user-attachments/assets/1af357cc-42b5-487b-ad78-0acf04ba025b" />

5. RFM quintile scoring across all 793 customers reveals a solid core of 185 Champions and 210 Loyal Customers, alongside 47 Recent / Promising buyers and 148 Hibernating / Low-Value accounts. However, 203 customers (25.6% of the entire customer base) sit in the At-Risk segment—representing $638.45K in historical revenue exposure that is slipping toward churn.

<img width="402" height="290" alt="Screenshot 2026-12-12 193157" src="https://github.com/user-attachments/assets/65aaa6dd-4db1-41d8-9b80-a034622baa33" />

**Recommendations for Business**

**Implement approval guardrails preventing sales reps from issuing >20% discounts without manager sign-off, particularly in the Central Region.**

**Audit shipping costs and vendor pricing on bulky Furniture SKUs, bundle Tables with high-margin Chairs ($27K profit) or Furnishings ($13K profit), and restrict clearance markdowns on Bookcases.
This will shift Furniture out of negative territory in the Central Region (-1.75%) and convert high-revenue volume into positive net profit.**

**Use the dashboard's Customer Cohort Directory (sorted by Lifetime Sales) to export the top 203 At-Risk accounts and trigger targeted 10–15% loyalty vouchers (staying safely within the profitable 1–15% discount tier).**
**Expected Impact: Protects up to $638.45K in at-risk revenue while preserving positive order-level margins.**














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
