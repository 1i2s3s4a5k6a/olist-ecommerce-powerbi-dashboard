# Olist Brazilian E-Commerce Executive Analytics Dashboard

> **Download the interactive Power BI file (`.pbix`):** [OLIST PROJECT.pbix](https://github.com/1i2s3s4a5k6a/olist-ecommerce-powerbi-dashboard/blob/main/OLIST%20PROJECT.pbix)

An interactive, 4-page Power BI business intelligence solution analyzing marketplace revenue, fulfillment performance, product review drivers, and seller/payment concentration across the Olist Brazilian E-Commerce dataset (2016–2018).

---

## 1. Business Problem & Objectives
Marketplace operators face constant tension between rapid GMV expansion, long-distance fulfillment SLAs, and post-delivery customer satisfaction. Raw transactional logs split across orders, line items, payments, reviews, sellers, and customers make it difficult for leadership to isolate where operational bottlenecks or low-rated product categories erode marketplace trust.

**Key Business Questions Addressed:**
1. **Revenue & Growth:** How is Gross Merchandise Value (GMV) trending over time, and which states and product categories drive top-line volume?
2. **Logistics & SLA Compliance:** Where do regional delivery delays occur across Brazil, and how do late-order spikes correlate with average transit times?
3. **Product & Customer Experience:** Which high-revenue categories maintain strong customer satisfaction, and which categories suffer from elevated low-review rates (1–2 stars)?
4. **Seller Supply & Checkout Behavior:** How heavily is marketplace GMV concentrated among top seller states, and how do customers utilize payment methods and installment plans?

---

## 2. Dataset Description
The analysis uses the **Olist Brazilian E-Commerce Public Dataset**, structured into a 9-table analytical model in Power BI:
* **Fact / Transactional Tables:** `orders` (order lifecycle timestamps & status), `items` (item prices, freight values, product & seller keys), `payments` (order-level payment value, `distinct_payment_types`, and `max_installments`), and `reviews` (1–5 customer review scores).
* **Dimension & Utility Tables:** `customers` (customer state & location), `sellers` (seller state & location), `products` (English product category names & dimensions), `DimDate` (custom calendar table with `Date`, `Year`, `Month Number`, `Month Name`, and `Year-Month`), and `_Measures` (dedicated DAX measure table).

---

## 3. Tools & Technologies
* **Power BI Desktop:** Data modeling, Power Query transformations, DAX measure engineering, and interactive report design.
* **DAX (Data Analysis Expressions):** Time-based aggregations, ratio metrics, blank-handling coercions, and bidirectional filter propagation via `CROSSFILTER`.

---

## 4. Data Modeling Approach
* **Star-Schema & Snowflake-Style Normalization:** `orders` serves as the central transactional hub connecting to `customers` (Many-to-One), `DimDate` (Many-to-One via `orders[order_purchase_timestamp]`), `items` (One-to-Many), `payments` (One-to-Many), and `reviews` (One-to-Many), while `products` and `sellers` filter `items` (One-to-Many).
* **Dedicated Calendar Table (`DimDate`):** Built a custom `DimDate` table linked to `orders[order_purchase_timestamp]` to support chronological `Year-Month` trend analysis and synchronized cross-page `Year` filtering.
* **Avoiding Model Ambiguity:** Kept all physical relationships set to **Single** cross-filter direction to prevent circular filter paths, relying instead on targeted DAX `CROSSFILTER` expressions where cross-fact evaluation was required.

---

## 5. Key DAX Techniques & Measures
* **Controlled Bidirectional Filtering (`CROSSFILTER`):** Because `products` and `sellers` filter `items` (Many-to-One into `orders`) while `reviews` sits on the Many side of `orders`, standard single-direction filtering prevented product/seller attributes from slicing review metrics. Similarly, `payments` sits on the Many side of `orders`. Wrapping `CALCULATE` with `CROSSFILTER(..., BOTH)` resolved both propagation barriers cleanly at query time:

```dax
Average Review Score = 
CALCULATE(
    AVERAGE(reviews[review_score]),
    CROSSFILTER(items[order_id], orders[order_id], BOTH)
)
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
Orders by Payment = 
CALCULATE(
    [Total Delivered Orders],
    CROSSFILTER(payments[order_id], orders[order_id], BOTH)
)
