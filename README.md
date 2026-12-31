<img width="760" height="168" alt="City Market Co." src="https://github.com/user-attachments/assets/505a986e-df1d-4041-8764-ef999a9a0220" />

# City Market Co. | Sales & Performance Analysis

**Tableau Dashboard:** [Download Tableau Workbook (.twbx)](City_Market_Dashboard.twbx?raw=true)

## Tools Used

**Excel** – Data Profiling, Cleaning, Validation, Calculations

**Tableau** – Data Modeling, Calculated Fields, Data Visualization, Interactive Dashboard

## Project Overview & Objectives

City Market Co. is a fictional retailer seeking to understand sales and profitability across its 20 store locations. Management needs greater visibility into revenue growth, seasonal trends, product category performance, and return rates to identify opportunities for improving profitability.

This project analyzes five years of retail sales data (2021–2025) to identify performance trends and support data-driven business decisions.

The analysis aims to address the following business questions:

- What does the long-term revenue trend indicate about company growth?
- How consistent are seasonal sales patterns across years?
- Which product categories generate above-average profit and profit margins?
- How do average order values and return rates vary across product categories?
- Which areas present the greatest opportunities for improving profitability?

# Dashboard Overview

## Executive Sales & Performance Dashboard

Examines revenue growth, seasonal sales trends, category profitability, average order values, and product return rates.

<img src="Images/Sales_&_Performance_Dashboard.png" width="900" alt="City Market Co. Executive Sales and Performance Dashboard">

## Key Findings

The following findings address the business questions established at the beginning of the analysis.

**What does the long-term revenue trend indicate about company growth?**

The linear revenue trend increased from approximately $1 million to $1.4 million in monthly revenue between 2021 and 2025, indicating sustained long-term growth alongside recurring seasonal fluctuations.

**How consistent are seasonal sales patterns across years?**

November and December consistently generated the highest monthly revenue, reaching approximately $2.1 million during peak periods. January and February were consistently among the lowest-performing months, demonstrating a recurring annual sales pattern.

**Which product categories generate above-average profit and profit margins?**

Toys and Electronics exceeded both the average profit margin of 20.7% and average category profit of $1.91 million. Home also exceeded both benchmarks and recorded the highest profit margin at approximately 29%. Sports maintained a strong margin of approximately 25% but generated below-average total profit.

**How do average order values and return rates vary across product categories?**

Toys recorded the highest average order value at $960.30, followed by Beauty at $797.48. Home recorded the lowest at $361.76. Beauty (8.5%), Apparel (7.6%), and Electronics (5.0%) exceeded the company-wide return rate of 4.0%, highlighting opportunities to investigate product returns.

**Which areas present the greatest opportunities for improving profitability?**

Reducing returns within Beauty and Apparel, increasing sales volume within high-margin categories such as Home and Sports, and maintaining strong performance within Toys and Electronics present the clearest opportunities for improving profitability.

## Business Recommendations

Based on these findings, City Market Co. could consider the following recommendations:

- **Prioritize high-performing categories.** Maintain and expand Toys and Electronics performance, as both categories generate above-average profit and profit margins.
- **Investigate elevated return rates.** Review product quality, sizing, and product descriptions within Beauty and Apparel to identify potential contributors to returns.
- **Increase sales within high-margin categories.** Evaluate targeted marketing and promotional strategies to increase sales volume within Home and Sports.
- **Optimize seasonal planning.** Align inventory, staffing, and marketing resources with peak demand in November and December while exploring promotional opportunities during slower months.
- **Monitor sales and profitability together.** Track revenue, profit margins, average order values, and return rates to evaluate whether sales growth translates into improved profitability.

## Conclusion

The City Market Co. analysis identified sustained revenue growth, consistent seasonal sales patterns, and opportunities to improve category-level profitability.

By combining Excel data preparation with interactive Tableau reporting, this project establishes a foundation for ongoing retail performance monitoring and data-driven decision-making aimed at improving sales and profitability.

# Data Overview

The project uses a synthetic retail sales dataset covering five years of transactions across 20 store locations. Raw transactional records were cleaned and validated in Excel before being prepared for analysis in Tableau.

## Dataset Structure

| Data Group | Description |
|---|---|
| Order Information | Transaction identifiers, order dates, sales channels, and customer segments |
| Store Information | Store identifiers and geographic regions |
| Product Information | Product categories and subcategories |
| Financial Information | Sales, costs, quantities, and profit |
| Performance Information | Product returns, shipping times, and customer satisfaction |

## Data Cleaning & Quality Log

**Financial Calculations:** Calculated missing profit values using net sales and cost, and resolved 3,498 missing cost records using available net sales and profit values.

**Formatting & Standardization:** Standardized text fields and converted numeric strings into appropriate numerical data types.

**Data Validation:** Identified and addressed negative values within return flags.

**Data Completeness:** Created a financial completeness flag to classify records as Complete, Incomplete, or Not Usable.

## Key Data Attributes

- **Order Information:** order_id, order_date, order_time, channel, customer_segment
- **Store Information:** store_id, region
- **Product Information:** category, subcategory
- **Financial Metrics:** unit_price, quantity, gross_sales, net_sales, cost, profit
- **Performance & Data Quality:** shipping_days, satisfaction score, return_flag, financial_completeness_flag

**Figure 1: Data Cleaning & Transformation Log Sample**

<img width="1146" height="131" alt="Data Cleaning and Transformation Log" src="https://github.com/user-attachments/assets/2b1717a0-1537-4deb-a702-27310b6ad591" />

**Figure 2: Cleaned Dataset Sample**

<img width="1218" height="203" alt="Cleaned Dataset Sample" src="https://github.com/user-attachments/assets/bfc55982-0e41-4d05-9d20-3640045e3dbe" />

<img width="1288" height="120" alt="Cleaned Dataset Sample" src="https://github.com/user-attachments/assets/84798493-6f01-49f5-b85b-80e0f72f5d4a" />

## Limitations

- **Synthetic Data:** The analysis uses simulated retail sales data and does not represent an actual organization's performance.
- **Financial Completeness:** Some missing cost and profit values were calculated using available financial information, which may influence profitability metrics.
- **Return Data:** Return reason codes were unavailable, limiting the ability to identify the causes of elevated return rates.
- **Trend Analysis:** The linear trend line illustrates overall revenue direction but does not formally adjust for seasonality.



