# Olist E-Commerce Revenue & Customer Intelligence

**An end-to-end data analytics project using Python, PostgreSQL, and SQL**

`Python` · `Pandas` · `PostgreSQL` · `SQL` · `Data Analytics` · `Business Intelligence`

[Summary](#executive-summary) · [Run the SQL](#run-the-sql) · [KPIs](#key-performance-indicators) · [Data quality](#data-quality-and-open-reconciliation) · [Roadmap](#project-roadmap)

---

## Project Overview
The source data was obtained from the publicly available [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle.

Four relational datasets containing a combined 415,418 source records were selected, imported using Python and Pandas, profiled for data quality, and subsequently loaded into PostgreSQL for structured business analysis.

This project analyzes real-world transactional data from the Olist Brazilian E-Commerce dataset to evaluate financial performance, customer behavior, and operational efficiency.

The objective is to transform raw transactional data into reliable, actionable business intelligence through a structured analytical lifecycle, including data profiling, relational modeling, KPI development, independent validation, and diagnostic analysis.

- **Reporting period** January 2017 – August 2018
- **Currency** Brazilian Real (BRL)
- **Reporting frequency** Monthly, except the full-period repeat ordering rate

## Executive Summary

| Performance Indicator | Result |
|---|---:|
| Orders within reporting period | 99,092 |
| Unique ordering customers | 95,774 |
| Repeat ordering customers | 2,975 |
| Repeat ordering rate | 3.11% |
| November 2017 delivered payment volume | R$1,153,528.05 |
| November 2017 MoM payment growth | 53.57% |
| January 2018 on-time delivery rate | 94.30% |

All eight foundational KPIs were validated by the project author. The tables show historical project results, with scope and eligibility documented below.

---

## Dataset Overview

The project profiled 415,418 rows across four source tables. Each table has its own grain.

| Dataset | Records | Description |
|---|---:|---|
| Orders | 99,441 | Order transactions and fulfillment information |
| Customers | 99,441 | Customer identifiers and geographic information |
| Order Items | 112,650 | Product-level order transactions |
| Payments | 103,886 | Payment methods and transaction values |
| **Total** | **415,418** | **Source records** |

Source data is anonymized marketplace transaction history. [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Run the SQL

Load the Olist orders, customers and order payments CSVs into PostgreSQL as `orders`, `customers` and `payments`. Keep the original column names, use timestamp columns for the order dates and use a decimal type for `payment_value`. The order items table was profiled and is available for later product analysis. The eight queries below can be run individually in TablePlus or any PostgreSQL client.

Monthly KPIs are grouped by purchase month, using purchases on or after January 1, 2017 and before September 1, 2018. KPI 06 covers the full reporting period.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data exploration and preprocessing |
| Pandas | Data profiling and quality assessment |
| PostgreSQL | Relational database management |
| SQL | KPI development, validation, and business analysis |
| TablePlus | Database administration and query execution |
| GitHub | Version control and project documentation |

## Key Performance Indicators

Eight foundational KPIs were established to evaluate three core business areas.

| KPI | Metric | Business Area |
|---|---|---|
| 01 | [Monthly Delivered Payment Volume](#kpi-01--monthly-delivered-payment-volume) | Financial |
| 02 | [Monthly Order Volume](#kpi-02--monthly-order-volume) | Financial / Demand |
| 03 | [Average Order Value](#kpi-03--average-order-value) | Financial |
| 04 | [Month-over-Month Growth](#kpi-04--month-over-month-payment-volume-growth) | Financial |
| 05 | [Monthly Unique Ordering Customers](#kpi-05--monthly-unique-ordering-customers) | Customer Intelligence |
| 06 | [Repeat Ordering Rate](#kpi-06--repeat-ordering-rate) | Customer Intelligence |
| 07 | [Monthly Cancellation Rate](#kpi-07--monthly-cancellation-rate) | Operations |
| 08 | [On-Time Delivery Rate](#kpi-08--monthly-on-time-delivery-rate) | Operations |

---

## Financial Performance

### KPI 01 — Monthly Delivered Payment Volume

**Objective.** Measure monthly payment volume associated with successfully delivered orders.

**Business value.** Establish financial performance trends, identify significant fluctuations, and support business planning.

#### Representative Results

| Month | Delivered Payment Volume |
|---|---:|
| January 2017 | R$127,545.67 |
| February 2017 | R$271,298.65 |
| October 2017 | R$751,140.27 |
| November 2017 | R$1,153,528.05 |
| December 2017 | R$843,199.17 |
| January 2018 | R$1,078,606.86 |
| August 2018 | R$985,414.28 |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', o.order_purchase_timestamp)::date
        AS purchase_month,
    ROUND(SUM(p.payment_value)::numeric, 2)
        AS delivered_payment_volume
FROM orders o
JOIN payments p
    ON o.order_id = p.order_id
WHERE o.order_status = 'delivered'
    AND o.order_purchase_timestamp >= '2017-01-01'
    AND o.order_purchase_timestamp < '2018-09-01'
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation.** Aggregate payment records at the order level before independently calculating monthly payment totals.

**Limitation.** Delivered payment volume measures payments linked to delivered orders. Recognized revenue, refunds and net profit are outside the scope of this measure.

---

### KPI 02 — Monthly Order Volume

**Objective.** Measure total customer ordering activity by month.

**Business value.** Monitor demand, identify seasonal patterns, and support operational capacity planning.

#### Representative Results

| Month | Total Orders |
|---|---:|
| November 2017 | 7,544 |
| January 2018 | 7,269 |
| February 2018 | 6,728 |
| **Reporting period total** | **99,092** |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', order_purchase_timestamp)::date
        AS purchase_month,
    COUNT(DISTINCT order_id) AS total_orders
FROM orders
WHERE order_purchase_timestamp >= '2017-01-01'
    AND order_purchase_timestamp < '2018-09-01'
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation.** Compare record counts, distinct order identifiers, missing identifiers, and duplicate records. Reconcile monthly totals against the reporting-period population.

**Limitation.** Order volume includes every recorded status, including cancellations.

---

### KPI 03 — Average Order Value

**Objective.** Calculate average payment volume per delivered order.

**Formula.** Delivered payment volume ÷ distinct delivered orders with at least one matching payment row

**Business value.** Evaluate customer spending behavior and changes in transaction value.

#### Representative Results

| Month | Delivered Orders With Payment Rows | Average Order Value |
|---|---:|---:|
| January 2017 | 750 | R$170.06 |
| October 2017 | 4,478 | R$167.74 |
| November 2017 | 7,289 | R$158.26 |
| January 2018 | 7,069 | R$152.58 |
| April 2018 | 6,798 | R$166.66 |
| August 2018 | 6,351 | R$155.16 |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', o.order_purchase_timestamp)::date
        AS purchase_month,
    COUNT(DISTINCT o.order_id) AS delivered_orders,
    ROUND(SUM(p.payment_value)::numeric, 2)
        AS delivered_payment_volume,
    ROUND(
        SUM(p.payment_value)::numeric
        / NULLIF(COUNT(DISTINCT o.order_id), 0),
        2
    ) AS avg_order_value
FROM orders o
JOIN payments p
    ON o.order_id = p.order_id
WHERE o.order_status = 'delivered'
    AND o.order_purchase_timestamp >= '2017-01-01'
    AND o.order_purchase_timestamp < '2018-09-01'
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation.** Independently aggregate payments to one record per order and calculate the average using `AVG()`.

**Data quality consideration.** An order can have multiple payment rows. Sum all payment values and count distinct orders after the payment join. A delivered order without a matching payment row is excluded.

---

### KPI 04 — Month-over-Month Payment Volume Growth

**Objective.** Measure percentage changes in delivered payment volume relative to the preceding month.

**Formula.** ((Current Month - Previous Month) / Previous Month) × 100

**Business value.** Identify financial acceleration, contraction, and significant performance changes.

<details>
<summary>Monthly payment volume and growth — all 20 months</summary>

| Purchase month | Delivered payment volume | MoM growth |
|---|---:|---:|
| 2017-01 | R$127,545.67 | — |
| 2017-02 | R$271,298.65 | +112.71% |
| 2017-03 | R$414,369.39 | +52.74% |
| 2017-04 | R$390,952.18 | -5.65% |
| 2017-05 | R$567,066.73 | +45.05% |
| 2017-06 | R$490,225.60 | -13.55% |
| 2017-07 | R$566,403.93 | +15.54% |
| 2017-08 | R$646,000.61 | +14.05% |
| 2017-09 | R$701,169.99 | +8.54% |
| 2017-10 | R$751,140.27 | +7.13% |
| 2017-11 | R$1,153,528.05 | +53.57% |
| 2017-12 | R$843,199.17 | -26.90% |
| 2018-01 | R$1,078,606.86 | +27.92% |
| 2018-02 | R$966,510.88 | -10.39% |
| 2018-03 | R$1,120,678.00 | +15.95% |
| 2018-04 | R$1,132,933.95 | +1.09% |
| 2018-05 | R$1,128,836.69 | -0.36% |
| 2018-06 | R$1,012,090.68 | -10.34% |
| 2018-07 | R$1,027,903.86 | +1.56% |
| 2018-08 | R$985,414.28 | -4.13% |

</details>

#### SQL Implementation

```sql
WITH monthly_payments AS (

    SELECT
        DATE_TRUNC('month', o.order_purchase_timestamp)::date
            AS purchase_month,
        SUM(p.payment_value)::numeric
            AS delivered_payment_volume

    FROM orders o

    JOIN payments p
        ON o.order_id = p.order_id

    WHERE o.order_status = 'delivered'
        AND o.order_purchase_timestamp >= '2017-01-01'
        AND o.order_purchase_timestamp < '2018-09-01'

    GROUP BY purchase_month

),

monthly_comparison AS (

    SELECT
        purchase_month,
        delivered_payment_volume,

        LAG(delivered_payment_volume)
            OVER (ORDER BY purchase_month)
            AS previous_month_volume

    FROM monthly_payments

)

SELECT
    purchase_month,
    delivered_payment_volume,
    previous_month_volume,
    ROUND(
        (delivered_payment_volume - previous_month_volume)
        / NULLIF(previous_month_volume, 0) * 100,
        2
    ) AS mom_growth_pct
FROM monthly_comparison
ORDER BY purchase_month;
```

**Validation.** Use a calendar-based self-join to independently retrieve the previous month's payment volume and verify the growth calculation.

**Data quality consideration.** January 2017 returns `NULL` because the preceding month is outside the reporting window. `LAG()` uses the preceding result row, so verify the month series is continuous before applying this query to another reporting window.

---

## Customer Intelligence

### KPI 05 — Monthly Unique Ordering Customers

**Objective.** Measure the number of distinct individuals placing orders each month.

**Business value.** Evaluate customer activity and demand trends.

#### Representative Results

| Month | Unique Customers |
|---|---:|
| January 2017 | 765 |
| October 2017 | 4,561 |
| November 2017 | 7,430 |
| December 2017 | 5,603 |
| January 2018 | 7,166 |
| February 2018 | 6,569 |
| August 2018 | 6,460 |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', o.order_purchase_timestamp)::date
        AS purchase_month,
    COUNT(DISTINCT c.customer_unique_id)
        AS unique_customers
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
WHERE o.order_purchase_timestamp >= '2017-01-01'
    AND o.order_purchase_timestamp < '2018-09-01'
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation.** Deduplicate customer identifiers at the monthly level before independently counting records.

**Data modeling consideration.** `customer_id` identifies an order-associated customer record, whereas `customer_unique_id` identifies an individual across multiple orders.

**Limitation.** Monthly unique customer counts are non-additive because individuals may appear in multiple reporting months.

---

### KPI 06 — Repeat Ordering Rate

**Objective.** Determine the percentage of customers who placed more than one order during the reporting period.

**Business value.** Evaluate repeat ordering behavior and identify opportunities for customer engagement.

#### Results

| Customer Classification | Customers | Percentage |
|---|---:|---:|
| Single-order customers | 92,799 | 96.89% |
| Repeat customers | 2,975 | 3.11% |
| **Total** | **95,774** | **100%** |

#### SQL Implementation

```sql
WITH customer_order_counts AS (

    SELECT
        c.customer_unique_id,
        COUNT(DISTINCT o.order_id) AS total_orders

    FROM orders o

    JOIN customers c
        ON o.customer_id = c.customer_id

    WHERE o.order_purchase_timestamp >= '2017-01-01'
        AND o.order_purchase_timestamp < '2018-09-01'
        AND c.customer_unique_id IS NOT NULL

    GROUP BY c.customer_unique_id

)

SELECT
    COUNT(*) FILTER (
        WHERE total_orders > 1
    ) AS repeat_customers,
    COUNT(*) FILTER (
        WHERE total_orders = 1
    ) AS single_order_customers,
    COUNT(*) AS total_customers,
    ROUND(
        COUNT(*) FILTER (WHERE total_orders > 1)::numeric
        / NULLIF(COUNT(*), 0) * 100,
        2
    ) AS repeat_ordering_rate
FROM customer_order_counts;
```

**Validation.** Independently identify repeat customers using `HAVING COUNT(DISTINCT order_id) > 1` and reconcile customer classifications against the total unique customer population.

**Limitation.** Customers entering the dataset near the end of the reporting period have less opportunity to place subsequent orders. This fixed-window repeat rate is subject to right censoring. Cohort retention needs a defined follow-up period.

---

## Operational Performance

### KPI 07 — Monthly Cancellation Rate

**Objective.** Measure the percentage of orders classified as canceled.

**Business value.** Identify potential operational inefficiencies and periods requiring further investigation.

#### Representative Results

| Month | Total Orders | Canceled Orders | Cancellation Rate |
|---|---:|---:|---:|
| January 2018 | 7,269 | 34 | 0.47% |
| February 2018 | 6,728 | 73 | 1.09% |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', o.order_purchase_timestamp)::date
        AS purchase_month,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COUNT(DISTINCT o.order_id) FILTER (
        WHERE o.order_status = 'canceled'
    ) AS canceled_orders,
    ROUND(
        COUNT(DISTINCT o.order_id) FILTER (
            WHERE o.order_status = 'canceled'
        )::numeric
        / NULLIF(COUNT(DISTINCT o.order_id), 0) * 100,
        2
    ) AS cancellation_rate_pct
FROM orders o
WHERE o.order_purchase_timestamp >= '2017-01-01'
    AND o.order_purchase_timestamp < '2018-09-01'
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation.** Calculate monthly total orders and canceled orders in separate CTEs before joining and independently calculating cancellation rates.

**Preliminary finding.** Cancellation rates increased by approximately 0.62 percentage points between January and February 2018, despite declining total order volume.

**Limitation.** The query groups cancellations by purchase month using recorded order status. Cancellation dates and reasons are outside its scope.

---

### KPI 08 — Monthly On-Time Delivery Rate

**Objective.** Measure the percentage of eligible delivered orders arriving on or before their estimated delivery date.

**Business value.** Evaluate delivery reliability and fulfillment performance.

#### Representative Results — January 2018

| Delivery Metric | Result |
|---|---:|
| Eligible delivered orders | 7,069 |
| On-time orders | 6,666 |
| Late orders | 403 |
| On-time delivery rate | 94.30% |
| Late delivery rate | 5.70% |

#### SQL Implementation

```sql
SELECT
    DATE_TRUNC('month', order_purchase_timestamp)::date
        AS purchase_month,
    COUNT(DISTINCT order_id)
        AS eligible_delivered_orders,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date::date
            <= order_estimated_delivery_date::date
    ) AS on_time_orders,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date::date
            > order_estimated_delivery_date::date
    ) AS late_orders,
    ROUND(
        COUNT(DISTINCT order_id) FILTER (
            WHERE order_delivered_customer_date::date
                <= order_estimated_delivery_date::date
        )::numeric
        / NULLIF(COUNT(DISTINCT order_id), 0) * 100,
        2
    ) AS on_time_pct
FROM orders
WHERE order_status = 'delivered'
    AND order_purchase_timestamp >= '2017-01-01'
    AND order_purchase_timestamp < '2018-09-01'
    AND order_delivered_customer_date IS NOT NULL
    AND order_estimated_delivery_date IS NOT NULL
GROUP BY purchase_month
ORDER BY purchase_month;
```

**Validation methodology.** Independently classify deliveries using binary CASE statements and calculate the average of the resulting flags.

**Data quality consideration.** Delivered orders with missing actual or estimated delivery dates are excluded from this metric. Calendar-date comparisons prevent same-day deliveries from being incorrectly classified as late.

**Limitation.** This KPI measures punctuality among delivered orders with both dates present. The estimate may be affected by systematic missingness.

---

## Data Quality and Open Reconciliation

Source profiling found 160 missing approval timestamps, 1,783 missing carrier delivery timestamps and 2,965 missing customer delivery timestamps across all 99,441 raw order rows. These source-wide counts use a broader population than KPI 08.

| Open check | Current status | Reconciliation target |
|---|---|---|
| Source rows to reporting-period orders | 99,441 source rows − 99,092 reported distinct orders = **349** | Quantify out-of-window rows, missing purchase timestamps, in-window missing IDs and duplicate ID rows. |
| Delivery-date exclusions | **Pending** for delivered orders purchased in the reporting window | Report missing actual dates, missing estimated dates, both missing, and distinct orders excluded for either date. Total delivered orders should equal eligible plus excluded when each order has one source row. |

Orders join to customers on `customer_id`. Payments and order items each join to orders on `order_id` and can contain multiple rows per order. Aggregate those tables to the order grain before combining them to avoid inflating payment totals. Check order and customer key uniqueness and unmatched joins when reproducing the metrics.

<details>
<summary>Audit SQL — reconcile source rows to distinct in-window orders</summary>

```sql
WITH audit AS (
    SELECT
        COUNT(*) AS source_rows,
        COUNT(*) FILTER (WHERE order_purchase_timestamp IS NULL)
            AS missing_purchase_timestamp_rows,
        COUNT(*) FILTER (
            WHERE order_purchase_timestamp < '2017-01-01'
        ) AS before_window_rows,
        COUNT(*) FILTER (
            WHERE order_purchase_timestamp >= '2018-09-01'
        ) AS after_window_rows,
        COUNT(*) FILTER (WHERE in_window) AS in_window_rows,
        COUNT(*) FILTER (WHERE in_window AND order_id IS NULL)
            AS in_window_missing_order_id_rows,
        COUNT(DISTINCT order_id) FILTER (WHERE in_window)
            AS in_window_distinct_orders
    FROM (
        SELECT
            order_id,
            order_purchase_timestamp,
            order_purchase_timestamp >= '2017-01-01'
                AND order_purchase_timestamp < '2018-09-01' AS in_window
        FROM orders
    ) AS source_orders
)
SELECT
    *,
    in_window_rows - in_window_missing_order_id_rows - in_window_distinct_orders
        AS in_window_duplicate_id_rows,
    source_rows - in_window_distinct_orders AS source_to_reporting_gap
FROM audit;
```

Run against the source-equivalent `orders` table. Compare the distinct in-window total with the sum of KPI 02 monthly counts. A mismatch warrants checking for order IDs that appear in multiple purchase months.

</details>

<details>
<summary>Audit SQL — count missing delivery dates in the KPI 08 population</summary>

```sql
SELECT
    COUNT(DISTINCT order_id) AS total_delivered_orders,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date IS NULL
    ) AS missing_actual_date,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_estimated_delivery_date IS NULL
    ) AS missing_estimated_date,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date IS NULL
            AND order_estimated_delivery_date IS NULL
    ) AS missing_both_dates,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date IS NULL
            OR order_estimated_delivery_date IS NULL
    ) AS excluded_orders,
    COUNT(DISTINCT order_id) FILTER (
        WHERE order_delivered_customer_date IS NOT NULL
            AND order_estimated_delivery_date IS NOT NULL
    ) AS eligible_orders
FROM orders
WHERE order_status = 'delivered'
    AND order_purchase_timestamp >= '2017-01-01'
    AND order_purchase_timestamp < '2018-09-01';
```

The exclusion total counts an order with both dates missing once. Compare the eligible total with KPI 08 and confirm on-time plus late equals eligible in each month.

</details>

## Preliminary Business Findings

### November 2017 payment growth

| Metric | October 2017 | November 2017 | Change |
|---|---:|---:|---:|
| Delivered orders with payment records | 4,478 | 7,289 | +62.77% |
| Average order value | R$167.74 | R$158.26 | −5.65% |
| Delivered payment volume | R$751,140.27 | R$1,153,528.05 | +53.57% |

The increase in delivered orders outweighed the decline in average order value. Payment volume equals order count multiplied by unrounded AOV for this population. The next analysis will quantify how much each factor contributed to the R$402,387.78 increase.

### Customer and operational signals

- **Repeat ordering.** 2,975 of 95,774 customers placed multiple orders (3.11%). Cohort analysis will compare customers with similar follow-up time.
- **Cancellations.** Canceled orders rose from 34 to 73 between January and February 2018 while total orders fell from 7,269 to 6,728. The cancellation rate rose by 0.62 percentage points using the underlying counts.
- **Delivery.** In January 2018, 6,666 on-time and 403 late deliveries account for all 7,069 eligible orders. The 94.30% on-time rate applies to this eligible population.

## Project Roadmap

| Phase | Deliverable | Status |
|---|---|---|
| 1 | Source profiling and data quality assessment | Complete |
| 2 | PostgreSQL loading and relational modeling | Complete |
| 3 | KPI development and independent validation | 8 of 8 validated |
| 4 | Diagnostic analysis of payment drivers, repeat behavior, cancellations and delivery | In progress |
| 5 | Dashboard and visual reporting | Planned |
| 6 | Business recommendations and executive summary | Planned |
| 7 | Final GitHub portfolio and reproducibility documentation | Planned |

**Next milestone — Phase 4.1, Step 3.** Quantify order-volume and AOV contributions to monthly delivered payment changes. Monthly metric consolidation and month-over-month comparisons are complete.

## Repository Organization

The SQL and benchmarks are embedded in this README. The following layout describes how to organize the portfolio as the remaining work is completed.

```text
README.md
sql/             KPI queries, independent checks and diagnostic analysis
notebooks/       Python and Pandas source profiling
docs/            Data quality findings and final recommendations
visuals/         Dashboard exports and supporting figures
```
