# ShopSphere E-commerce Business Analysis Report

## 1. Executive Summary

This project presents an end-to-end business analysis of ShopSphere, a fictional e-commerce marketplace, using the Brazilian E-Commerce Public Dataset by Olist, which contains historical transaction records from 2016 to 2018. The objective was to evaluate business performance, understand customer purchasing behavior, identify operational challenges, and develop data-driven recommendations using Python and Power BI.

The analysis covered sales performance, product performance, customer analytics, RFM customer segmentation, payment preferences, and delivery performance. Key findings include approximately **R$13.22 million in product revenue** from **96,478 delivered orders**, a **3.00% observed repeat customer rate**, and a strong concentration of customers within the Potential Loyalists segment. The analysis also revealed that credit cards accounted for 73.92% of payment records and that late deliveries were strongly associated with lower customer review scores.

Based on these findings, several business opportunities were identified, including encouraging repeat purchases through targeted customer engagement, increasing average order value through product bundling and promotional strategies, optimizing inventory based on product demand, maintaining flexible payment options, and improving seller fulfillment and logistics coordination.

An interactive Power BI dashboard was developed to consolidate the analytical results into four reporting areas: Executive Overview, Sales & Product Performance, Customer & Payment Analytics, and Delivery & Customer Satisfaction. These dashboards provide an accessible way to monitor key performance indicators and explore business performance across relevant dimensions.

Overall, this project demonstrates how data analytics can support business decision-making by transforming historical e-commerce data into actionable insights and recommendations for improving sales performance, customer retention, operational efficiency, and customer satisfaction.

## 2. Business Background

ShopSphere is a fictional e-commerce marketplace that connects customers with sellers across multiple product categories. As the platform grows, understanding its sales performance, customer purchasing behavior, product demand, payment preferences, and delivery operations becomes increasingly important for making informed business decisions.

Like many e-commerce businesses, ShopSphere faces several challenges, including maintaining consistent sales growth, encouraging repeat purchases, identifying high-performing products, providing convenient payment options, and ensuring timely order fulfillment.

To better understand these areas, this project conducts an end-to-end analysis of historical e-commerce transaction data. The findings are intended to help ShopSphere identify business opportunities, recognize potential operational issues, and develop data-driven recommendations to improve overall business performance and customer experience.

## 3. Business Objectives

The primary objective of this project is to evaluate ShopSphere's business performance and identify opportunities for improvement through data analytics.

The analysis focuses on the following business objectives:

1. **Evaluate Sales Performance** – Analyze revenue trends, order volume, and average order value to understand overall sales performance and identify periods of growth or decline.

2. **Assess Product Performance** – Identify top-performing products and categories based on revenue and sales volume to support inventory planning, product positioning, and marketing decisions.

3. **Understand Customer Behavior and Retention** – Examine customer purchasing patterns, order frequency, spending behavior, and repeat purchase activity to identify opportunities for improving customer retention.

4. **Analyze Payment Preferences** – Evaluate payment method distribution, transaction values, and installment usage to understand customer payment preferences and identify opportunities to improve the checkout experience.

5. **Evaluate Delivery Performance and Customer Satisfaction** – Assess delivery times, estimated versus actual delivery dates, and customer review scores to identify potential operational issues and their relationship with customer satisfaction.

## 4. Dataset Overview

### 4.1 Data Source

This project uses the **Brazilian E-Commerce Public Dataset by Olist**, publicly available on Kaggle. The dataset contains anonymized e-commerce transaction records from Olist, a Brazilian online marketplace, covering the period from 2016 to 2018.

The dataset provides information about customers, orders, products, sellers, payments, reviews, and geographic locations. These records allow the analysis of sales performance, customer behavior, product performance, payment preferences, and delivery operations.

**Dataset source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

### 4.2 Dataset Composition

The original dataset consists of nine CSV files containing the following information:

| Dataset | Description |
|---|---|
| Customers | Customer identifiers, ZIP code prefixes, city, and state. |
| Geolocation | Geographic coordinates and location information associated with ZIP code prefixes. |
| Order Items | Products purchased within each order, including price, freight value, seller, and shipping information. |
| Order Payments | Payment methods, transaction values, installment counts, and payment sequence. |
| Order Reviews | Customer review scores, comments, and review timestamps. |
| Orders | Order status and timestamps covering different stages of the order lifecycle. |
| Products | Product identifiers, categories, and physical attributes. |
| Sellers | Seller identifiers and location information. |
| Product Category Translation | Mappings between Portuguese product category names and their English translations. |

### 4.3 Data Scope and Preparation

The original datasets contain approximately 100,000 orders and cover transactions recorded between 2016 and 2018.

Before analysis, the datasets underwent data cleaning and preparation to improve consistency and reliability. This included standardizing column names, converting date columns into appropriate datetime formats, handling missing values, removing exact duplicate records where appropriate, and validating relationships between datasets.

The cleaned datasets were exported separately and used as the primary data source for the subsequent exploratory data analysis, business analytics, and Power BI dashboard development.

For certain analyses, specific subsets of records were used depending on the business question. For example, delivered orders were used for product revenue, customer purchasing behavior, and delivery performance analyses, while payment analysis considered all available payment records.

## 5. Methodology

This project follows an end-to-end data analytics workflow, covering data preparation, exploratory analysis, business analytics, and interactive dashboard development.

### 5.1 Tools and Technologies

The following tools and technologies were used throughout the project:

| Tool / Technology | Purpose |
|---|---|
| Python | Primary programming language for data analysis and preparation. |
| Pandas | Data manipulation, cleaning, transformation, and aggregation. |
| NumPy | Numerical operations and supporting analytical calculations. |
| Matplotlib | Data visualization and chart development. |
| Seaborn | Statistical data visualization. |
| Jupyter Notebook | Interactive environment for conducting and documenting analyses. |
| Power BI | Development of interactive business intelligence dashboards. |
| Git and GitHub | Version control, project documentation, and source code management. |
| Visual Studio Code | Primary development environment. |

### 5.2 Data Cleaning and Preparation

The raw CSV files were imported and processed using Python and Pandas. Data preparation activities included:

- Standardizing column names and correcting inconsistent naming conventions.
- Converting date and timestamp columns into appropriate datetime formats.
- Handling missing values based on the context and purpose of each field.
- Removing exact duplicate records where appropriate.
- Validating primary keys, composite keys, and relationships between datasets.
- Checking referential integrity across related datasets.
- Translating and standardizing product category labels for consistent analysis.

The cleaned datasets were exported into separate CSV files for use in subsequent analytical activities.

### 5.3 Exploratory Data Analysis

Exploratory Data Analysis (EDA) was conducted using Pandas, Matplotlib, and Seaborn to understand the structure, characteristics, and patterns within the datasets.

The analysis examined:

- Order status distribution and sales trends over time.
- Revenue contribution and sales volume across product categories.
- Top-performing products based on revenue and units sold.
- Customer purchasing patterns and geographic distribution.
- Payment method preferences and installment usage.
- Delivery duration, delivery performance, and customer review scores.

Descriptive statistics, aggregations, and visualizations were used to identify patterns and potential business opportunities.

### 5.4 Customer Segmentation Using RFM Analysis

RFM (Recency, Frequency, Monetary) analysis was performed to segment customers based on their purchasing behavior.

The three RFM metrics were defined as follows:

- **Recency (R):** Number of days since the customer's most recent delivered purchase. Lower recency indicates a more recent purchase.
- **Frequency (F):** Total number of delivered orders placed by the customer.
- **Monetary (M):** Total product spending across the customer's delivered orders, excluding freight charges.

Customers were assigned RFM scores and grouped into six business-defined segments: Champions, Loyal Customers, Potential Loyalists, At Risk, High-Value One-Time, and Hibernating.

The segmentation was used to identify customer retention opportunities and develop targeted marketing recommendations.

### 5.5 Power BI Dashboard Development

Power BI was used to transform the analytical results into interactive dashboards for business reporting and decision support.

The dashboard consists of four pages:

1. **Executive Overview** – Presents high-level business performance indicators, including revenue, delivered orders, unique customers, average order value, and repeat customer rate.
2. **Sales & Product Performance** – Examines revenue trends, product category contributions, and top-performing products.
3. **Customer & Payment Analytics** – Presents customer purchasing behavior, RFM segments, geographic distribution, payment methods, and installment usage.
4. **Delivery & Customer Satisfaction** – Evaluates delivery performance, delivery duration, delays, and their relationship with customer review scores.

Interactive slicers were incorporated to allow users to explore the data across relevant dimensions, including time periods, product categories, payment methods, and delivery performance.

## 6. Key Findings and Business Analysis

This section presents the key findings from the exploratory data analysis and business analytics activities. The results are interpreted in the context of ShopSphere's business objectives to identify opportunities for improving sales performance, product strategy, customer retention, payment convenience, and delivery operations.

### 6.1 Sales Performance

The sales analysis examined delivered orders to evaluate revenue performance, order volume, and average order value (AOV).

Key findings:

- ShopSphere recorded **96,478 delivered orders**, generating approximately **R$13.22 million in product revenue**.
- The average order value was approximately **R$137.04**, calculated using product revenue divided by the number of delivered orders. Freight charges were excluded.
- November 2017 recorded the highest monthly product revenue at approximately **R$987,765.37**, supported by 7,289 delivered orders.
- Monthly AOV remained relatively stable, generally ranging between R$124 and R$152.
- Revenue growth was primarily associated with increasing order volume rather than substantial increases in average order value.

**Business Interpretation:**

The results suggest that increasing order volume was a major contributor to revenue growth. However, the available data does not establish whether this increase came from newly acquired customers or existing customers making additional purchases.

The relatively stable AOV also suggests an opportunity to increase the value of individual transactions through product recommendations, complementary purchases, and promotional strategies.

### 6.2 Product Performance

Product performance was evaluated using product revenue, units sold, and category-level contributions to identify the products and categories that contributed most to overall sales.

Key findings:

- The top five product categories accounted for approximately **39.83% of total product revenue**, while the top ten contributed approximately **62.43%**.
- **Health & Beauty** generated the highest category revenue at approximately **R$1.23 million**, with 9,465 units sold.
- **Bed Bath & Table** recorded the highest sales volume among the top ten categories, with 10,953 units sold and approximately R$1.02 million in revenue.
- **Watches & Gifts** generated approximately **R$1.17 million** in revenue from 5,859 units sold, demonstrating a relatively high average selling price.
- The products generating the highest revenue were not necessarily the products with the highest sales volume.

**Business Interpretation:**

The findings demonstrate that revenue and sales volume provide different perspectives on product performance. Products with higher selling prices can generate substantial revenue despite lower sales volumes, while lower-priced products may achieve high sales volumes without contributing proportionally to revenue.

Therefore, inventory and marketing decisions should consider both revenue contribution and unit demand. Additional cost and profit-margin data would also be necessary to determine which products are the most profitable.

### 6.3 Customer Analytics and Retention

Customer analytics examined purchasing frequency, spending behavior, geographic distribution, and repeat purchase activity using delivered orders.

Key findings:

- The analysis identified **93,358 unique customers** with at least one delivered order.
- Approximately **90,557 customers (97.00%)** made only one delivered purchase.
- Only **2,801 customers (3.00%)** made more than one delivered purchase.
- The majority of customers therefore demonstrated one-time purchasing behavior within the observed dataset period.
- Customer spending varied considerably, with some customers generating substantial revenue from only one or a small number of orders.
- The registered customer distribution was concentrated in Southeast Brazil, with São Paulo, Rio de Janeiro, and Minas Gerais accounting for approximately **66.52%** of unique customer records.

**Business Interpretation:**

The low observed repeat purchase rate highlights an opportunity to strengthen customer retention. ShopSphere may benefit from encouraging existing customers to make additional purchases rather than relying solely on acquiring new customers.

Retention initiatives could include loyalty rewards, personalized product recommendations, returning-customer promotions, and complementary product offers.

However, the repeat purchase rate reflects purchasing activity only within the 2016–2018 observation period. It should not be interpreted as a definitive measure of long-term customer retention.

### 6.4 RFM Customer Segmentation

RFM analysis was conducted to identify customer groups based on recency, frequency, and monetary value. The resulting segments provide a more detailed understanding of customer behavior and help identify opportunities for targeted marketing.

The analysis produced six customer segments:

| Customer Segment | Customers | Percentage |
|---|---:|---:|
| Potential Loyalists | 45,136 | 48.35% |
| Hibernating | 34,486 | 36.94% |
| High-Value One-Time | 10,935 | 11.71% |
| Loyal Customers | 1,407 | 1.51% |
| At Risk | 1,258 | 1.35% |
| Champions | 136 | 0.15% |
| **Total** | **93,358** | **100.00%** |

Key findings:

- **Potential Loyalists** represented the largest segment, accounting for 48.35% of customers. These customers had purchased relatively recently but had made only one delivered purchase on average.
- **Hibernating customers** represented 36.94% of the customer base. They had made one purchase but had not returned for an extended period.
- **High-Value One-Time customers** accounted for 11.71% of customers. Despite having made only one purchase, they demonstrated relatively high historical spending.
- **Champions** represented only 0.15% of customers but had the highest average frequency at approximately 3.57 orders and the highest average monetary value at approximately R$470.50.
- **At Risk customers** had previously made multiple purchases but had not purchased recently, making them potential candidates for reactivation campaigns.

**Business Interpretation:**

The segment distribution highlights two major opportunities: converting one-time buyers into repeat customers and re-engaging customers who have become inactive.

Potential Loyalists represent the largest opportunity for encouraging a second purchase because they have already demonstrated recent purchasing activity. Meanwhile, High-Value One-Time customers may warrant targeted campaigns because of their relatively high historical spending.

Champions and Loyal Customers should receive retention-focused initiatives, while At Risk and Hibernating customers may benefit from reactivation campaigns suited to their purchasing histories.

### 6.5 Payment Analytics

Payment analytics examined payment method distribution, transaction values, and credit-card installment usage to understand customer payment preferences.

Key findings:

- Credit cards accounted for **73.92% of payment records**, making them the dominant payment method.
- Boleto represented 19.04% of payment records, followed by vouchers at 5.56% and debit cards at 1.47%.
- Credit-card transactions accounted for approximately **78.34% of total recorded payment value**.
- Approximately **62.93% of credit-card payment records used one to three installments**.
- Multiple payment records were observed for approximately 2.98% of orders, indicating that some orders involved more than one payment record.

**Business Interpretation:**

The strong preference for credit-card payments highlights the importance of providing a convenient and reliable credit-card checkout experience. Installment flexibility may also make higher-value purchases more accessible by distributing payments over time.

However, alternative payment methods remain important because customers have different payment preferences and financial circumstances. Restricting payment options could introduce unnecessary friction during checkout.

ShopSphere should therefore maintain multiple payment methods while exploring credit-card partnerships, installment promotions, and improvements to payment convenience.

### 6.6 Delivery Performance and Customer Satisfaction

Delivery performance was evaluated by comparing actual delivery dates with estimated delivery dates. Customer review scores were also examined to understand how delivery performance relates to customer satisfaction.

Key findings:

- The analysis identified **96,470 delivered orders** with valid actual delivery timestamps for delivery performance evaluation.
- Approximately **91.89%** of these orders were delivered earlier than their estimated delivery dates.
- Approximately **1.34%** were delivered on the estimated date.
- Approximately **6.77%** were delivered late.
- Late deliveries experienced an average delay of approximately **10.62 days** beyond the estimated delivery date.
- The average delivery duration was approximately **12.56 days**.
- Average review scores differed considerably across delivery performance groups:
  - Early deliveries: 4.29
  - On-time deliveries: 4.04
  - Late deliveries: 2.27
- Approximately **60.90% of late-delivery orders received an average review score of 2 or below**, compared with 9.14% of early-delivery orders.

**Business Interpretation:**

The findings demonstrate a strong association between delivery performance and customer satisfaction. Orders delivered late received substantially lower review scores than orders delivered early or on time.

This suggests that delivery reliability is an important part of the overall customer experience. Delays may negatively affect customer perceptions of the marketplace, making delivery performance an important area for operational improvement.

ShopSphere should investigate potential delays across seller fulfillment and logistics operations, strengthen coordination with delivery partners, and provide customers with timely order-status updates and realistic estimated delivery dates.

However, the analysis establishes an association rather than causation. Other factors, including product quality and seller performance, may also influence customer review scores.

## 7. Business Recommendations

Based on the findings, the following recommendations are proposed to help ShopSphere improve revenue performance, strengthen customer retention, optimize product strategies, enhance payment convenience, and improve delivery operations.

### 7.1 Strengthen Customer Retention and Encourage Repeat Purchases

With approximately 97% of customers making only one delivered purchase during the observed period, improving customer retention should be a major business priority.

Recommended actions:

- Introduce a loyalty or rewards program that encourages customers to make additional purchases.
- Provide personalized product recommendations based on customers' previous purchases.
- Offer returning-customer discounts, vouchers, or complementary product promotions.
- Develop targeted campaigns for Potential Loyalists to encourage their second purchase.
- Implement reactivation campaigns for At Risk and Hibernating customers.

**Expected Business Value:** Increasing repeat purchases may strengthen customer relationships, improve customer lifetime value, and reduce dependence on continuous customer acquisition.

### 7.2 Improve Sales Performance and Increase Average Order Value

Revenue growth was primarily associated with increasing order volume, while average order value remained relatively stable.

Recommended actions:

- Introduce product bundles that encourage customers to purchase complementary items.
- Implement minimum-spend promotions, such as free shipping thresholds or volume discounts.
- Recommend related products during product browsing and checkout.
- Monitor average order value and revenue per order to evaluate the effectiveness of promotional campaigns.

**Expected Business Value:** Encouraging customers to purchase additional products per transaction may increase average order value and generate more revenue from existing customer traffic.

### 7.3 Optimize Product and Inventory Strategies

Product categories demonstrated different revenue contributions and sales volumes, highlighting the need for category-specific inventory and marketing strategies.

Recommended actions:

- Prioritize inventory availability for high-volume categories such as Bed Bath & Table.
- Maintain appropriate stock levels for high-revenue categories such as Health & Beauty.
- Develop targeted promotions for categories with strong revenue contributions but comparatively lower sales volumes.
- Use product bundling and cross-selling to promote complementary products.
- Incorporate product cost and profit-margin information into future analyses to identify the most profitable products and categories.

**Expected Business Value:** Better inventory planning can help reduce stock shortages, support consistent product availability, and align purchasing decisions with customer demand.

### 7.4 Improve Delivery Reliability and Operational Coordination

Late deliveries were strongly associated with lower customer review scores, making delivery performance an important area for improvement.

Recommended actions:

- Monitor seller inventory availability and fulfillment performance to reduce delays before orders are handed over to logistics partners.
- Strengthen communication and coordination with logistics providers to identify and address delivery issues.
- Track seller fulfillment times and logistics transit times separately to determine where delays occur.
- Provide customers and sellers with timely order-status notifications and updated estimated delivery dates.
- Monitor delivery performance indicators to identify consistently underperforming sellers, locations, and logistics partners.

**Expected Business Value:** Improving delivery reliability may enhance customer satisfaction, reduce delivery-related complaints, and strengthen customer confidence in the marketplace.

### 7.5 Maintain Flexible and Convenient Payment Options

Credit cards represented the majority of payment records, while other payment methods continued to serve a portion of customers.

Recommended actions:

- Maintain multiple payment options, including credit cards, boleto, debit cards, and other relevant methods.
- Explore partnerships with financial institutions to offer competitive installment promotions and credit-card rewards.
- Improve payment security and checkout reliability.
- Monitor payment method usage and checkout conversion to identify potential payment-related barriers.

**Expected Business Value:** Providing flexible payment options can improve checkout convenience, accommodate different customer preferences, and potentially reduce abandoned purchases.

### 7.6 Implement Targeted Customer Engagement Strategies

RFM analysis revealed distinct customer groups with different purchasing patterns and engagement opportunities.

Recommended actions:

| Customer Segment | Recommended Strategy |
|---|---|
| Champions | Provide VIP rewards, exclusive offers, early access, and referral incentives. |
| Loyal Customers | Encourage continued engagement through loyalty rewards and complementary product recommendations. |
| Potential Loyalists | Offer personalized recommendations and second-purchase incentives. |
| At Risk | Launch targeted win-back campaigns and request feedback to understand inactivity. |
| High-Value One-Time | Promote premium and complementary products through personalized offers. |
| Hibernating | Use cost-effective reactivation campaigns and limited-time promotions. |

**Expected Business Value:** Segment-specific engagement allows ShopSphere to tailor marketing efforts to customer purchasing behavior rather than applying the same promotions to the entire customer base.

### 7.7 Establish Continuous Business Performance Monitoring

To ensure that business improvements are measurable, ShopSphere should regularly monitor key performance indicators through its business intelligence dashboard.

Recommended metrics include:

- Total product revenue and monthly revenue growth.
- Delivered order volume and average order value.
- Repeat purchase rate and customer lifetime value.
- Product category revenue and units sold.
- Customer distribution across RFM segments.
- Payment method distribution and transaction values.
- Average delivery time, late delivery rate, and average delivery delay.
- Average customer review score and low-rating rate.

**Expected Business Value:** Continuous monitoring allows management to evaluate business performance, identify emerging issues, and assess whether implemented strategies are producing the intended results.

## 8. Limitations

Although the analysis provides useful insights into ShopSphere's business performance, several limitations should be considered when interpreting the results.

### 8.1 Historical Dataset

The dataset covers transactions recorded between 2016 and 2018. Therefore, the findings represent historical purchasing and operational patterns rather than current e-commerce market conditions.

### 8.2 Limited Customer Retention Observation Period

The repeat purchase rate and RFM segments are based on customer activity within the available dataset period. Customers who made their first purchase near the end of the observation period had less time to make subsequent purchases. Consequently, the observed repeat purchase rate should not be interpreted as a definitive measure of long-term customer retention.

### 8.3 Absence of Cost and Profitability Data

The available dataset primarily contains transaction prices and freight charges but does not provide comprehensive product costs, operating expenses, marketing expenses, or customer acquisition costs. As a result, the analysis focuses on revenue and purchasing behavior rather than actual business profitability.

### 8.4 Limited Information on Customer Demographics

The dataset contains basic customer location information but does not include detailed demographic attributes such as age, income, occupation, or other characteristics. Therefore, customer purchasing behavior cannot be fully explained through demographic factors.

### 8.5 Observational Nature of the Analysis

The analysis identifies patterns and associations within historical transaction data. For example, the relationship between late deliveries and lower customer review scores does not establish that delivery delays alone caused customer dissatisfaction. Other factors, including product quality and seller performance, may also influence customer experiences.

### 8.6 Limited Operational Detail

Although the dataset provides timestamps for different order fulfillment stages, it does not contain comprehensive information about seller inventory levels, internal fulfillment processes, logistics partner performance agreements, or the specific reasons for delivery delays. Therefore, the analysis can identify delivery performance issues but cannot conclusively determine responsibility for every delay.

### 8.7 Historical Snapshot of Customer Segmentation

The RFM analysis uses a reference date based on the latest delivered purchase date in the dataset rather than the current date. Consequently, customer segments represent a historical snapshot and should not be treated as current customer classifications.

### 8.8 Incomplete Geographic and Review Information

Some analyses were affected by missing or incomplete records. For example, delivery performance calculations excluded eight delivered orders without valid actual delivery timestamps. Geographic analysis also reflects registered customer records rather than exclusively customers with delivered purchases. These differences in analytical scope should be considered when comparing results across sections.

## 9. Conclusion

This project conducted an end-to-end analysis of historical e-commerce transaction data to evaluate ShopSphere's sales performance, product performance, customer behavior, payment preferences, and delivery operations.

The findings revealed several opportunities for business improvement. Sales growth was primarily associated with increasing order volume, while average order value remained relatively stable. Product categories demonstrated different revenue and sales volume patterns, highlighting the importance of considering both metrics when making inventory and marketing decisions.

Customer analytics identified a low observed repeat purchase rate, with approximately 97% of customers making only one delivered purchase during the dataset period. RFM segmentation further highlighted Potential Loyalists as a major opportunity for encouraging repeat purchases, while other customer segments require different retention and reactivation strategies.

Payment analysis demonstrated the dominance of credit-card transactions while emphasizing the importance of maintaining flexible payment options. Meanwhile, delivery analysis revealed a strong association between late deliveries and lower customer review scores, identifying delivery reliability as an important area for operational improvement.

Overall, this project demonstrates how data analytics and business intelligence tools can transform raw transactional data into meaningful business insights. Through data-driven recommendations and continuous performance monitoring, ShopSphere can identify opportunities to improve revenue generation, strengthen customer relationships, optimize operations, and enhance the overall customer experience.