# Olist E-Commerce Business Intelligence Dashboard

An end-to-end e-commerce analytics project using **Python, Pandas and Tableau** to explore sales performance, freight costs, delivery operations and customer satisfaction from the Brazilian E-Commerce Public Dataset by Olist.

## Project Overview

E-commerce businesses need to understand more than total sales. Revenue, shipping costs, delivery performance and customer reviews are connected: expensive freight can reduce margins, while late deliveries can damage customer satisfaction.

This project combines eight Olist data tables into a cleaned master dataset and uses Tableau dashboards and a story to help explore these business questions.

## Business Questions

- How does revenue change month by month?
- Which product categories contribute most to revenue?
- Which categories have the highest freight burden?
- Where are customers concentrated?
- Which states and months experience more delivery delays?
- How do delivery outcomes relate to customer review scores?

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The project uses these source tables:

| Table | Information used |
|---|---|
| `olist_orders` | Order status and timestamps |
| `olist_order_items` | Price, freight, seller and product |
| `olist_order_payments` | Payment type, value and installments |
| `olist_order_reviews` | Review scores and comments |
| `olist_customers` | Customer city and state |
| `olist_products` | Product category, dimensions and weight |
| `olist_sellers` | Seller city and state |
| `olist_geolocation` | ZIP-code coordinates |
| `category_translation` | Portuguese-to-English category names |

The presentation reports a cleaned master dataset of **113,425 rows and 67 columns**, representing **99,441 orders** and **3,095 sellers**.

## Tools & Technologies

- **Python:** data preparation and feature engineering
- **Pandas / NumPy:** cleaning, aggregation and joins
- **Matplotlib / Seaborn:** exploratory visualisation
- **Google Colab / Jupyter Notebook:** Python workflow
- **Tableau:** calculated fields, worksheets, dashboards, filters and story

## Workflow

1. **Load** — Read the eight source CSV tables.
2. **Clean** — Remove duplicates, standardise text, handle missing values and convert date fields.
3. **Aggregate and merge** — Summarise payment and review information at order level, then join the tables using their relevant keys.
4. **Engineer features** — Create revenue, freight and delivery-related fields.
5. **Export** — Save the prepared data as `master_dataset_cleaned.csv`.
6. **Visualise** — Connect the cleaned dataset to Tableau and build KPI views, worksheets, dashboards and a story.

### Feature Engineering

The presentation describes the creation of fields including:

- `product_revenue`
- `freight_revenue`
- `delivery_days`
- `delivery_delay_days`
- `delivery_performance`
- `delivery_status`
- `review_status`

## Data Quality Checks

The documented preparation included:

- Duplicate removal (zero duplicates reported after cleaning).
- 3,229 rows (2.85%) without a delivery date.
- 2,402 rows without a product category, assigned to `Unknown`.
- Date columns converted to datetime.
- Misspelt column names renamed.

## Dashboard Highlights

The Tableau work includes KPI and analysis dashboards covering:

- **Executive KPIs:** revenue, orders, average order value, freight percentage, average review score and late-delivery rate.
- **Sales and delivery:** monthly revenue trends, category contribution/Pareto analysis, and delivery-delay patterns by state and month.
- **Operational and financial analysis:** seller revenue, category freight burden, state revenue and delivery-time distribution.
- **Customer and order insights:** customer distribution, order status, review distribution and delivery performance.
- **Insights and recommendations:** key findings translated into suggested business actions.

Interactive elements described in the presentation include month, category, state, order-status and review-score filters, along with measure switching.

## Key Results

| KPI | Reported result |
|---|---:|
| Total revenue | **$13.59M** |
| Orders | **99,441** |
| Average order value | **$136.68** |
| Freight as a share of product revenue | **16.57%** |
| Average customer review | **4.02 / 5** |
| Late-delivery rate | **6.59%** |
| Items sold | **112,650** |

## Business Insights

The presentation highlights the following findings:

1. **Revenue concentration:** Around 15 categories account for 80% of revenue; four leading categories contribute approximately 33%.
2. **Customer concentration:** São Paulo (SP) is a major customer market and accounts for a substantial share of orders and revenue.
3. **Freight burden:** Freight represents 16.57% overall, with some categories carrying a much higher freight share.
4. **Localised delivery delays:** Delay rates vary by state and month, with certain regions showing notable peaks.
5. **Delivery and reviews:** The analysis indicates lower average review scores for late orders than for on-time orders.
6. **Seller concentration:** The top 10 sellers account for approximately 12–13% of revenue.

## Recommendations

- Review carrier performance and logistics capacity in states with higher delay rates, especially ahead of seasonal peaks.
- Investigate packaging, shipping and fulfilment options for categories with high freight burdens.
- Communicate proactively with customers when delivery delays are expected.
- Protect high-performing categories while developing sales in other regions and onboarding additional sellers.

## Repository Contents

Update this section to match the files you publish:

```text
olist-ecommerce-business-intelligence/
├── README.md
├── notebooks/
│   └── data_cleaning_and_analysis.ipynb
├── data/
│   └── README.md
├── tableau/
│   └── README.md
├── presentation/
│   └── project_presentation.pdf
└── requirements.txt
```

The folder names above are a suggested organisation. Add the actual notebook, Tableau workbook, presentation and dependency file only if you are publishing them. Do not upload the full raw dataset if its licence or size makes that unsuitable; link to the Kaggle source instead.

## How to Reproduce

The presentation documents the workflow and the output filename `master_dataset_cleaned.csv`. The source notebook, Tableau workbook and dependency list were not included with the presentation supplied for this README, so the commands below are a suggested setup rather than verified project-specific run commands.

1. Download the Olist dataset from the Kaggle link above.
2. Place the source CSV files in your project data folder.
3. Run your data-preparation notebook or Python script to create `master_dataset_cleaned.csv`.
4. Open Tableau and connect to the cleaned CSV.
5. Open or recreate the worksheets and dashboards described above.

If you publish a `requirements.txt`, install dependencies with:

```bash
pip install -r requirements.txt
```

## Limitations

- The results describe the dataset and preparation documented in the project presentation.
- Rows without delivery dates cannot contribute to delivery-duration calculations in the same way as completed deliveries.
- The findings are descriptive and indicate relationships; they do not by themselves establish that delivery delays cause lower review scores.
- Exact reproduction requires the original cleaning notebook/script, the cleaned dataset and the Tableau workbook.

## Acknowledgements

Thanks to Olist for making the Brazilian E-Commerce Public Dataset available for learning and analysis.

---

*Built as an academic business-intelligence and data-visualisation project.*
