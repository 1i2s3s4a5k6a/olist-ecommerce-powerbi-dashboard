# Olist Brazilian E-Commerce Executive Analytics Dashboard

**Download the interactive Power BI file:** [OLIST PROJECT.pbix](https://github.com/1i2s3s4a5k6a/olist-ecommerce-powerbi-dashboard/blob/main/OLIST%20PROJECT.pbix)

An interactive, four-page Power BI business intelligence solution analyzing marketplace order value, fulfillment performance, product reviews, seller concentration, and payment behaviour across the Olist Brazilian E-Commerce Public Dataset (2016–2018).

---

## 1. Business Problem and Objectives

Marketplace operators must balance revenue performance, fulfillment reliability, and customer satisfaction. Transactional information is distributed across orders, order items, payments, reviews, sellers, products, and customers. Without an integrated analytical model, it is difficult to identify revenue drivers, delivery bottlenecks, and product categories associated with weaker customer feedback.

This project brings these data sources together in Power BI to answer four business questions:

1. **Revenue and geographic demand:** How does marketplace order value change over time, and which states and product categories contribute most?
2. **Logistics and delivery performance:** Where do delivery delays occur across Brazil, and how do late-order patterns relate to average delivery times?
3. **Products and customer experience:** Which product categories generate the most value, and which have higher proportions of low customer ratings?
4. **Seller concentration and checkout behaviour:** How is marketplace value distributed across seller states, and how do customers use payment methods and installment plans?

## 2. Dataset and Data Model

The analysis uses the **Olist Brazilian E-Commerce Public Dataset**. The Power BI model contains nine tables.

**Transactional tables**
- `orders`: Order identifiers, lifecycle timestamps, and order status.
- `items`: Order-item prices, freight values, product keys, and seller keys.
- `payments`: Payment values, payment types, and installment information.
- `reviews`: Customer review scores.

**Dimension and supporting tables**
- `customers`: Customer location and state attributes.
- `sellers`: Seller location and state attributes.
- `products`: Product attributes and translated product category names.
- `DimDate`: Custom calendar table containing date, year, month number, month name, and year-month attributes.
- `_Measures`: Dedicated table used to organize DAX measures.

Payment attributes such as distinct payment types per order and maximum installments are used as analytical fields in the model. These should be understood as derived or prepared attributes where applicable, rather than assumed to be original columns in the public source files.

## 3. Tools and Technologies

- **Power BI Desktop:** Data modeling, report development, interactive filtering, and dashboard design.
- **Power Query:** Data preparation and transformation.
- **DAX (Data Analysis Expressions):** KPI calculations, filter-context management, ratio measures, and controlled relationship propagation.
- **Data modeling:** Relational table design, date dimension, and single-direction relationship management.

## 4. Data Modeling Approach

- **Relational model:** `orders` acts as the central order-level table and connects to customers, the date dimension, order items, payments, and reviews. Product and seller attributes are related through the `items` table.
- **Calendar table:** A custom `DimDate` table supports year and year-month analysis. The date relationship is based on the order purchase date.
- **Relationship direction:** Physical relationships were kept single-direction to reduce ambiguous filter paths.
- **Targeted filter propagation:** DAX `CROSSFILTER` was used within selected measures where analysis required filter propagation across otherwise restricted relationship paths.

## 5. Key DAX Techniques and Measures

Selected measures use `CROSSFILTER` inside `CALCULATE` to temporarily change filter direction between `items` and `orders`, or between `payments` and `orders`, for the duration of the calculation.

**Average Review Score**
```DAX
Average Review Score =
CALCULATE(
    AVERAGE(reviews[review_score]),
    CROSSFILTER(items[order_id], orders[order_id], BOTH)
)
```

**Low Review Rate** — review scores of 1–2 are classified as low reviews.
```DAX
Low Review Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(reviews),
        reviews[review_score] <= 2,
        CROSSFILTER(items[order_id], orders[order_id], BOTH)
    ) + 0,
    CALCULATE(
        [Total Reviews],
        CROSSFILTER(items[order_id], orders[order_id], BOTH)
    ),
    0
)
```

**Orders by Payment**
```DAX
Orders by Payment =
CALCULATE(
    [Total Delivered Orders],
    CROSSFILTER(payments[order_id], orders[order_id], BOTH)
)
```

Other DAX practices include `CALCULATE` for modified filter contexts, `DIVIDE` for ratio calculations, and a dedicated `_Measures` table for organizing KPIs.

Core measures include GMV (including freight, as defined in this report), total delivered orders, average order value, average review score, low review rate, on-time delivery rate, average delivery days, late orders, total freight, total items sold, total reviews, active sellers, and orders by payment.

## 6. Dashboard Architecture

The report contains four pages with a consistent executive visual style, KPI cards, synchronized year filtering, and exception highlights.

### Page 1 — Executive Overview
Presents R$15.42M GMV (including freight, as defined in the report), 4.09 average review score, R$164.22 average order value, 93.23% on-time delivery rate, and 96,478 delivered orders. Supporting visuals include a state-level order treemap, top product categories by GMV, and monthly GMV trend from October 2016 to October 2018.

### Page 2 — Logistics and Delivery
Tracks 93.23% on-time delivery, 12.50 average delivery days, 6,534 late orders, R$2.20M total freight, and 96,478 delivered orders. Visuals include a monthly late-orders versus average-delivery-days combo chart and a state-level delivery performance breakdown.

### Page 3 — Products and Reviews
Examines top revenue-generating categories, category-level items sold and GMV, average review scores, low-review rates, and the distribution of one- to five-star reviews.

### Page 4 — Sellers and Payments
Analyzes seller-state concentration, single- versus multi-payment orders, and delivered orders by maximum installment count. The report identifies 3,095 active sellers under the project's measure definition.

## 7. Key Business Insights

### Revenue and geographic demand
The report records R$15.42M in GMV (including freight, according to the project's measure) across 96,478 delivered orders, with an average order value of R$164.22. São Paulo (SP) accounts for 40,501 delivered orders (42.0%), followed by Rio de Janeiro (RJ) with 12,350 and Minas Gerais (MG) with 11,354.

### Logistics and regional delivery differences
The overall on-time delivery rate is 93.23%, and average delivery time is 12.50 days. Average delivery times are higher in several northern states, including Roraima (RR) at 29.34 days, Amapá (AP) at 27.18 days, and Amazonas (AM) at 26.36 days, compared with 8.70 days in São Paulo (SP). The report also highlights increases in late orders during March–April 2018 and August 2018.

### Product revenue and customer reviews
`health_beauty` leads reported category GMV at R$1.41M, with an average review score of 4.18 and a 12.67% low-review rate. It is followed by `watches_gifts` at R$1.26M and `bed_bath_table` at R$1.23M. `office_furniture` records R$335.2K in GMV, an average score of 3.62, and a 22.71% low-review rate. Overall average review score is 4.09 and the low-review rate is 14.69%.

### Seller concentration and payment behaviour
São Paulo-based sellers account for R$9.96M (64.57%) of reported GMV, with 1,849 active sellers. Paraná (PR) contributes R$1.42M (9.24%), and Minas Gerais (MG) contributes R$1.18M (7.68%). The report shows approximately 94K single-payment orders versus approximately 2K multi-payment orders. One-installment payments account for the largest volume, at approximately 47K orders.

## 8. Actionable Business Recommendations

1. **Investigate categories with higher low-review rates.** Prioritize further review of `office_furniture` (22.71% low-review rate and 3.62 average score) and `bed_bath_table` (16.83% low-review rate). Follow-up analysis could examine seller quality, product descriptions, packaging, and delivery-related feedback.
2. **Review regional fulfillment performance.** Investigate carrier coverage, delivery routes, and estimated delivery windows in northern states where average delivery times are substantially higher. Review high-volume markets such as Rio de Janeiro, which records 1,495 late orders and an 87.89% on-time rate in the report.
3. **Evaluate seller acquisition beyond São Paulo.** Given the concentration of reported GMV among São Paulo-based sellers, assess opportunities to broaden seller coverage in Paraná, Minas Gerais, Rio de Janeiro, and Santa Catarina. Test the potential effects on delivery distance, freight costs, and fulfillment times before making operational changes.

## 9. Dashboard Screenshots

Add the four dashboard screenshots to the repository using these filenames:

### Executive Overview
![Executive Overview](01-executive-overview.png)

### Logistics and Delivery
![Logistics and Delivery](02-logistics-delivery.png)

### Products and Reviews
![Products and Reviews](03-products-reviews.png)

### Sellers and Payments
![Sellers and Payments](04-sellers-payments.png)

## 10. Skills Demonstrated

`Power BI` · `Power Query` · `DAX` · `Relational Data Modeling` · `Star-Schema Concepts` · `CROSSFILTER` · `Filter Context` · `Executive KPI Design` · `E-Commerce Analytics` · `Logistics and Fulfillment Analysis` · `Customer Review Analysis` · `Business Reporting`

---

**Interpretation note:** Figures and findings reflect the measures and report outputs documented for this project. Monetary values are labelled in Brazilian reais (R$). Keep KPI definitions, measure denominators, and the treatment of freight consistent with the calculations in the Power BI file.
