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

* **Zero-Coercion & Defensive Division:** Added `+ 0` to the `Low Review Rate` numerator and used `DIVIDE(..., 0)` so categories with zero 1–2 star reviews (such as `cds_dvds_musicals`) render explicitly as `0.00%` rather than `BLANK()`.
* **Dedicated `_Measures` Table:** Consolidated all core KPIs (`GMV (incl. Freight)`, `Total Delivered Orders`, `AOV`, `Average Review Score`, `Low Review Rate`, `On-Time Delivery Rate`, `Avg Delivery Days`, `Late Orders`, `Total Freight`, `Total Items Sold`, `Total Reviews`, `Active Sellers`, and `Orders by Payment`) into a centralized measure container.

---

## 6. Dashboard Architecture & Features
Designed with a unified executive visual system—Deep Navy (`#1E3A8A`) headers, high-contrast 5-card KPI summary strips, synchronized `Year` slicers across all pages, and amber/coral exception highlights:

1. **Page 1 — Executive Overview:** Tracks `$15.42M` GMV, `4.09` Average Review Score, `$164.22` AOV, `93.23%` On-Time Delivery Rate, and `96K` Total Delivered Orders, paired with a state-level order Treemap, Top 10 Product Categories by GMV, and Monthly GMV Trend (`2016-10` to `2018-10`).
2. **Page 2 — Logistics & Delivery:** Monitors `93.23%` On-Time Delivery Rate, `12.50` Avg Delivery Days, `7K` (`6,534`) Late Orders, `$2.20M` Total Freight, and `96K` (`96,478`) Delivered Orders across customer states, combining a dual-axis `Late Orders` vs. `Avg Delivery Days` monthly combo chart with a state-level SLA breakdown table.
3. **Page 3 — Products & Reviews:** Evaluates Top 10 revenue-generating categories alongside a full category performance breakdown (`Total Items Sold`, `GMV`, `Average Review Score`, and conditional data bars for `Low Review Rate`) and star-rating distribution (`1` to `5` stars).
4. **Page 4 — Sellers & Payments:** Analyzes seller supply concentration (`3K` / `3,095` Active Sellers) via a `GMV Share by Seller State` Donut chart, checkout complexity (`Single vs. Multi-Payment Orders`), and installment adoption (`Delivered Orders by Max Installments` across `1–10` installments).

---

## 7. Verified Business Insights
* **Top-Line Scale & Geographic Demand:** Olist generated **$15.42M** in GMV across **96,478** delivered orders (**$164.22** AOV). Demand is heavily concentrated in southeastern Brazil, led by **São Paulo (`SP`) with 40,501 delivered orders (42.0%)**, followed by **Rio de Janeiro (`RJ`, 12,350 orders)** and **Minas Gerais (`MG`, 11,354 orders)**.
* **Logistics & Regional Transit Disparities:** While overall SLA compliance reached **93.23%** with a **12.50-day** average transit time, northern states experienced substantially longer delivery windows—most notably **Roraima (`RR`) at 29.34 days**, **Amapá (`AP`) at 27.18 days**, and **Amazonas (`AM`) at 26.36 days**—compared to **8.70 days in `SP`**. Late orders surged notably in **March–April 2018** and **August 2018**.
* **Category Revenue vs. Customer Satisfaction:** **`health_beauty`** led marketplace GMV at **$1.41M** (`9,465` items sold) while maintaining a strong **4.18** average review score (`12.67%` low-review rate), followed by **`watches_gifts`** (**$1.26M**, `4.07` score) and **`bed_bath_table`** (**$1.23M**, `3.97` score). Conversely, **`office_furniture`** generated **$335.2K** in GMV but recorded a **3.62** average score and a **22.71%** low-review rate—the highest dissatisfaction rate among major revenue categories. Across **57K** 5-star reviews vs. **11K** 1-star reviews, overall satisfaction stood at **4.09 / 5.00** (`14.69%` low-review rate).
* **Seller Concentration & Installment Preferences:** Marketplace supply is highly centralized in **São Paulo (`SP`)**, where **1,849 active sellers** generated **$9.96M (64.57%)** of total GMV, ahead of **Paraná (`PR`, $1.42M / 9.24%)** and **Minas Gerais (`MG`, $1.18M / 7.68%)**. At checkout, **94K** orders used a single payment method versus **2K** multi-payment orders, and **1-installment payments** accounted for the largest volume (**47K** orders), followed by **2 installments (12K)** and **3 installments (10K)**.

---

## 8. Actionable Business Recommendations
1. **Audit High-Dissatisfaction Product Categories:** Prioritize seller quality and packaging audits in **`office_furniture`** (`22.71%` low-review rate, `3.62` rating) and **`bed_bath_table`** (`16.83%` low-review rate) to protect repeat customer retention in high-ticket categories.
2. **Optimize Regional Carrier SLAs Outside the Southeast:** Partner with regional logistics hubs or adjust customer delivery-time estimates for northern states (`RR`, `AP`, `AM` averaging `26–29+` days) and high-volume secondary markets with elevated late orders (`RJ` with `1,495` late orders at `87.89%` on-time rate).
3. **Diversify Seller Acquisition Beyond São Paulo:** With `64.57%` of GMV tied to `SP`-based sellers, targeted seller onboarding in `PR`, `MG`, `RJ`, and `SC` can reduce cross-state freight costs (`$2.20M` total freight) and shorten interstate transit times.

---

## 9. Dashboard Screenshots

### Executive Overview
![Executive Overview](01-executive-overview.png)

### Logistics & Delivery
![Logistics & Delivery](02-logistics-delivery.png)

### Products & Reviews
![Products & Reviews](03-products-reviews.png)

### Sellers & Payments
![Sellers & Payments](04-sellers-payments.png)

---

## 10. Skills Demonstrated
`Power BI` • `DAX` • `Star-Schema Data Modeling` • `CROSSFILTER & Filter Context` • `Power Query` • `Executive KPI Design` • `E-Commerce & Supply Chain Analytics`
