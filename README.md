# E-commerce Sales & Customer Analytics

An end-to-end data analytics case study exploring sales performance, customer behavior, product performance, payment preferences, and delivery operations using the Brazilian E-Commerce Public Dataset by Olist.

**Project Type:** Data Analytics Case Study  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI  
**Dataset Period:** 2016–2018

---

## Project Overview

This project presents an end-to-end analysis of historical e-commerce transactional data to uncover business insights and support data-driven decision-making.

Using Python and Power BI, the analysis examines sales trends, product performance, customer purchasing behavior, payment patterns, and delivery performance.

The project follows a structured data analytics workflow, covering business understanding, data exploration, data cleaning, exploratory data analysis, customer and business analytics, dashboard development, and business recommendations.

A fictional e-commerce marketplace, **ShopSphere**, serves as the business scenario for this case study.

## Business Problem

An e-commerce marketplace has accumulated substantial amounts of transactional data but lacks a comprehensive understanding of its overall business performance.

Management wants to identify opportunities to improve revenue, understand customer purchasing patterns, evaluate product performance, and uncover potential operational issues.

The objective of this project is to investigate the available data, identify meaningful patterns, and provide actionable recommendations that can support business decision-making.

## Project Objectives

- Analyze overall sales performance and revenue trends.
- Identify top-performing products and product categories.
- Understand customer purchasing behavior and spending patterns.
- Evaluate payment methods and transaction distribution.
- Assess delivery performance and customer satisfaction.
- Segment customers based on purchasing behavior using RFM analysis.
- Develop actionable business recommendations based on analytical findings.

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains approximately 100,000 orders from 2016 to 2018 and consists of nine relational CSV files covering customers, orders, products, sellers, payments, reviews, and geographic information.

### Dataset Files

| File | Description |
|---|---|
| `olist_customers_dataset.csv` | Customer information |
| `olist_orders_dataset.csv` | Order details and statuses |
| `olist_order_items_dataset.csv` | Products purchased per order |
| `olist_order_payments_dataset.csv` | Payment information |
| `olist_order_reviews_dataset.csv` | Customer reviews |
| `olist_products_dataset.csv` | Product details |
| `olist_sellers_dataset.csv` | Seller information |
| `olist_geolocation_dataset.csv` | Geographic coordinates |
| `product_category_name_translation.csv` | Product category translations |

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, exploration, and analysis |
| Pandas & NumPy | Data manipulation and numerical computations |
| Matplotlib & Seaborn | Data visualization and statistical analysis |
| Jupyter Notebook | Documenting analytical workflows |
| Power BI | Data modeling, DAX, and interactive dashboards |
| Git & GitHub | Version control and project documentation |
| VS Code | Development environment |

## Analytical Scope

### 1. Sales Performance Analysis
- Total product revenue and delivered order volume
- Monthly and yearly sales trends
- Average order value
- Revenue and order volume patterns

### 2. Product Performance Analysis
- Best-selling products
- Top revenue-generating product categories
- Product sales distribution
- Category-level revenue contribution

### 3. Customer Analytics
- Unique customer count
- Repeat purchase behavior
- Customer purchasing frequency
- Customer spending patterns
- RFM customer segmentation

### 4. Payment Analytics
- Distribution of payment methods
- Payment installment patterns
- Transaction value analysis
- Payment behavior across transaction records

### 5. Delivery & Customer Satisfaction
- Order delivery performance
- Early, on-time, and late deliveries
- Average delivery time
- Customer review scores
- Relationship between delivery performance and customer satisfaction

---

## Key Business Findings

The analysis produced several important findings:

| Business Metric | Result |
|---|---:|
| Delivered Orders | 96,478 |
| Product Revenue | R$13.22M |
| Average Order Value | R$137.04 |
| Unique Customers | 93,358 |
| Repeat Customer Rate | 3.00% |
| Early Delivery Rate | 91.89% |
| Late Delivery Rate | 6.77% |

### Highlights

- **Sales Performance:** Product revenue reached approximately R$13.22 million across 96,478 delivered orders. Revenue growth was primarily associated with increasing order volume, while average order value remained relatively stable.
- **Product Performance:** The top five product categories accounted for approximately 39.83% of total product revenue. Health & Beauty generated the highest category revenue, while Bed Bath & Table recorded the highest unit sales among the top ten categories.
- **Customer Retention:** Approximately 97% of customers made only one delivered purchase during the observed dataset period, highlighting an opportunity to improve repeat purchasing.
- **RFM Segmentation:** Potential Loyalists represented the largest customer segment, accounting for 48.35% of analyzed customers. This group presents an opportunity to encourage second purchases through targeted engagement.
- **Payment Preferences:** Credit cards represented 73.92% of payment records, demonstrating their importance while reinforcing the need to maintain alternative payment methods.
- **Delivery Performance:** Late deliveries were strongly associated with lower customer review scores. Late orders had an average review score of 2.27, compared with 4.29 for early deliveries.

*Note: Product revenue and average order value exclude freight charges. Customer retention metrics reflect purchasing behavior observed within the 2016–2018 dataset period.*

---

## Power BI Dashboard

An interactive Power BI dashboard was developed to consolidate the analytical results into four reporting pages.

### 1. Executive Overview

Provides a high-level view of ShopSphere's overall business performance, including revenue, delivered orders, unique customers, average order value, and repeat customer rate.

![Executive Overview](dashboard/01-executive-overview.png)

### 2. Sales & Product Performance

Examines revenue contribution, product category performance, units sold, and top-performing products.

![Sales and Product Performance](dashboard/02-sales-product-performance.png)

### 3. Customer & Payment Analytics

Explores customer purchasing frequency, geographic distribution, RFM segments, payment methods, transaction values, and credit-card installment patterns.

![Customer and Payment Analytics](dashboard/03-customer-payment-analytics.png)

### 4. Delivery & Customer Satisfaction

Evaluates delivery performance, delivery duration, late delivery severity, and the relationship between delivery outcomes and customer review scores.

![Delivery and Customer Satisfaction](dashboard/04-delivery-customer-satisfaction.png)

---

## Business Recommendations

Based on the analytical findings, the following opportunities were identified:

1. **Improve Customer Retention:** Introduce loyalty programs, personalized product recommendations, and returning-customer incentives to encourage repeat purchases.
2. **Increase Average Order Value:** Explore product bundles, cross-selling opportunities, and minimum-spend promotions.
3. **Optimize Product Strategies:** Align inventory planning with high-volume categories and develop targeted marketing strategies for high-revenue products.
4. **Improve Delivery Reliability:** Investigate seller fulfillment processes, coordinate with logistics partners, and improve order tracking and delivery communication.
5. **Maintain Flexible Payment Options:** Continue supporting multiple payment methods while exploring opportunities to improve the credit-card purchasing experience.
6. **Implement Targeted Customer Engagement:** Develop different retention and reactivation strategies based on customer RFM segments.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/jdsalipande2/ecommerce-sales-customer-analytics.git
cd ecommerce-sales-customer-analytics
```

### 2. Download the Dataset

Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.

Extract the original CSV files into the project's `data/raw/` directory.

### 3. Set Up the Python Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**
```bash
.venv\Scripts\activate
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Run the Analysis

Open the project in VS Code and execute the Jupyter notebooks.

The processed datasets are used by the analytical notebooks and Power BI dashboard.

### 5. Explore the Power BI Dashboard

Open `powerbi/shopsphere_ecommerce_dashboard.pbix` using Power BI Desktop.

If necessary, configure the data source paths to point to your local processed CSV files.

---

## Limitations

- The dataset covers historical transactions from 2016 to 2018 and may not reflect current e-commerce market conditions.
- Customer retention observations are limited to the available dataset period.
- Product cost and profit margin information is unavailable, so profitability cannot be directly evaluated.
- Detailed inventory and logistics process data are not available to determine the precise causes of delivery delays.
- The analysis identifies relationships and patterns but does not establish causation.

## Disclaimer

This is an independent portfolio project using publicly available data. ShopSphere is a fictional business scenario created for analytical and educational purposes. This project is not affiliated with Olist.

---

**Author:** Janice Maxene Salipande  
**Project Type:** Data Analytics Case Study