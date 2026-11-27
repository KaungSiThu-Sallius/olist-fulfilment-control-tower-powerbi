# Olist E-Commerce Fulfilment Control Tower

> An end-to-end Power BI portfolio project analysing marketplace fulfilment, seller performance, freight economics, and customer experience across approximately 100,000 anonymised Brazilian e-commerce orders.

<img width="1533" height="984" alt="Screenshot 2026-11-28 at 12 01 29 AM" src="https://github.com/user-attachments/assets/6192b7ea-d418-48a7-b3fb-ead4fc53b650" />


[![Power BI](https://img.shields.io/badge/Power%20BI-Portfolio-F2C811?style=flat-square&logo=powerbi&logoColor=black)](#)
[![DAX](https://img.shields.io/badge/DAX-Measures-16324F?style=flat-square)](#)
[![Power Query](https://img.shields.io/badge/Power%20Query-ETL-2F6B8A?style=flat-square)](#)
[![Data Model](https://img.shields.io/badge/Data%20Model-Relational-6BAF92?style=flat-square)](#)

## Project Summary

Olist is a Brazilian marketplace that connects small businesses with customers through multiple sales channels. This project uses the public Olist e-commerce dataset to build an interactive fulfilment control tower for operations and management teams.

The report answers four main business questions:

1. How reliably are orders fulfilled and delivered?
2. Which sellers, product categories, and states create the greatest operational risk?
3. Where does freight represent a disproportionate share of order value?
4. How strongly is delivery performance associated with customer satisfaction?

The final solution includes six report pages, a relational data model, Power Query transformations, DAX measures, synchronized slicers, and bookmark-based pop-up navigation.

---

## Dashboard Pages

### 1. Executive Overview

A management-level view of commercial scale, delivery reliability, freight burden, and customer experience.

<img width="1527" height="985" alt="Screenshot 2026-11-28 at 12 01 43 AM" src="https://github.com/user-attachments/assets/f0f92749-e270-4b36-b04c-883b0aabdfdc" />


**Headline indicators**

- Approximately **99,000 orders**
- Approximately **R$13.54M product revenue**
- **91.86% on-time delivery rate**
- **4.09 average review score**
- Approximately **16.6% freight-to-revenue ratio**

### 2. Delivery Performance

Tracks on-time performance, late-order volume, delivery duration, delay severity, state-level risk, and product-category risk.

<img width="1514" height="987" alt="Screenshot 2026-11-28 at 12 01 58 AM" src="https://github.com/user-attachments/assets/39d0ef69-81e4-4c7d-9b65-c3f0687d6a3c" />


**Key observations**

- Approximately **8.13%** of delivered orders arrived after the estimated delivery date.
- Late orders arrived approximately **8.9 days after** the estimate on average.
- End-to-end delivery took approximately **12.5 days** on average.
- Among the high-volume states analysed, **BA, RJ, and ES** showed elevated late-delivery rates.
- Monthly trends reveal specific periods where on-time performance deteriorated and late-order volume increased.

### 3. Seller & Product Analysis

Compares seller contribution, product-category revenue, order volume, freight burden, and fulfilment risk.

<img width="1527" height="963" alt="Screenshot 2026-11-28 at 12 02 15 AM" src="https://github.com/user-attachments/assets/c67d17de-dd41-4f1e-825d-0280c4bcf2a5" />

**Key observations**

- The marketplace includes approximately **3,000 sellers** and **33,000 products**.
- The seller performance matrix separates high-revenue, low-risk sellers from high-revenue sellers requiring operational attention.
- Revenue is concentrated in categories such as **Health & Beauty**, **Watches & Gifts**, and **Bed, Bath & Table**.
- Category-level analysis combines revenue, items sold, freight burden, and late-delivery rate to avoid judging performance from sales alone.

### 4. Freight & Order Economics

Analyses freight cost over time, geographic freight burden, product-category freight burden, and the relationship between weight and shipping cost.

<img width="1543" height="990" alt="Screenshot 2026-11-28 at 12 02 42 AM" src="https://github.com/user-attachments/assets/b695a54e-3792-4e08-805c-c11e7850ad4f" />

**Key observations**

- Total freight value is approximately **R$2.24M**.
- Freight represents approximately **16.6% of product revenue**.
- Average product revenue per order is approximately **R$136.63**.
- Average freight per order is approximately **R$22.82**.
- Freight burden varies materially by customer state and product category.
- Product weight generally contributes to freight cost, while the scatter plot also exposes unusual products for investigation.

> `freight_value` is treated as the freight amount associated with an order item. It is not interpreted as the carrier's internal operating cost.

### 5. Customer Experience

Examines review trends, review distribution, order-status outcomes, and the impact of delivery performance on satisfaction.

<img width="1528" height="984" alt="Screenshot 2026-11-28 at 12 03 15 AM" src="https://github.com/user-attachments/assets/5ed57d64-c530-4b2d-9627-2048416c38be" />


**Key observations**

- Average review score: **4.09 out of 5**
- Positive review rate: approximately **77.1%**
- Negative review rate: approximately **14.6%**
- Average review reply time: approximately **2.6 days**
- On-time deliveries averaged **4.29** stars.
- Late deliveries averaged **2.57** stars.
- Orders that were not delivered averaged **1.76** stars.

The strongest business finding is that on-time deliveries scored approximately **1.72 points higher than late deliveries**. Delivery performance is therefore not only an operational KPI; it is closely associated with customer experience.

### 6. Data Notes & Methodology

Documents the source, analytical scope, data model, KPI definitions, date coverage, and limitations.

<img width="1544" height="955" alt="Screenshot 2026-11-28 at 12 03 30 AM" src="https://github.com/user-attachments/assets/bcc63781-34b2-4ab2-af3e-8025dbd24649" />


---

## Business Insights

### 1. Delivery reliability is a customer-experience driver

The difference between on-time and late-delivery review scores is substantial:

| Delivery outcome | Average review score |
|---|---:|
| On time | 4.29 |
| Late | 2.57 |
| Not delivered | 1.76 |

**Business implication:** Improving fulfilment reliability should reduce negative reviews and protect marketplace trust. Operations teams should prioritise high-volume sellers and categories where late-delivery rates are above the portfolio average.

### 2. Late-delivery risk is geographically uneven

Late-delivery performance varies by state. BA, RJ, and ES appeared among the higher-risk states in the selected high-volume comparison.

**Business implication:** Regional monitoring should combine late-delivery rate with order volume. A high rate with low volume and a moderate rate with very high volume require different interventions.

### 3. Revenue alone does not define seller quality

Some sellers produce strong revenue but carry elevated delivery risk. The seller scatter plot evaluates revenue, late-delivery rate, and order volume together.

**Business implication:** Seller-management teams can segment sellers into four practical groups:

- High revenue, low risk: retain and learn from
- High revenue, high risk: prioritise for corrective action
- Low revenue, high risk: review commercial value and service standards
- Low revenue, low risk: monitor and develop

### 4. Freight burden differs from total freight expenditure

A state or category can have high total freight because of high sales volume, while another can have a higher freight-to-revenue ratio despite lower volume.

**Business implication:** Use both absolute freight value and freight percentage when reviewing shipping efficiency. Cost-reduction decisions based only on total freight may target the wrong area.

### 5. Low-volume periods can distort percentage KPIs

Several early months contain very few orders. For example, a month with one low-value order can show an extreme freight-to-revenue percentage.

**Business implication:** Percentage KPIs should be interpreted alongside volume. Monthly trend visuals therefore include order and revenue values in tooltips.

---

## Recommended Business Actions

1. **Create a seller exception programme** for sellers with high revenue, high order volume, and above-average late-delivery rates.
2. **Investigate regional delivery bottlenecks** in higher-risk states, beginning with BA, RJ, and ES in the selected comparison.
3. **Introduce category-specific freight thresholds** for categories with high freight-to-revenue ratios.
4. **Monitor customer-experience impact** by reporting review score alongside delivery performance, not as a separate function.
5. **Use volume thresholds in operational alerts** to avoid overreacting to unstable percentages from very small samples.
6. **Track monthly fulfilment deterioration early** through on-time-rate and late-order exception monitoring.

---

## Data Model

<img width="1139" height="747" alt="image" src="https://github.com/user-attachments/assets/d04d8561-8965-4488-a51d-777903b8466f" />


The model is centred on the order lifecycle:

- `olist_orders_dataset` stores one row per order and the main fulfilment timestamps.
- `olist_order_items_dataset` stores item-level product, seller, price, and freight data.
- `olist_customers_dataset` provides customer location attributes.
- `olist_sellers_dataset` supports seller-level performance analysis.
- `olist_products_dataset` and `product_category_name_translation` provide product attributes and readable English category labels.
- `olist_order_payments_dataset` stores payment records.
- `olist_order_reviews_dataset` stores review scores and response timestamps.
- `DimDate` supports time intelligence through the order-purchase date.
- `olist_geolocation_dataset` is retained as a source table for geographic enrichment.

Single-direction filtering is used where possible to avoid ambiguous filter paths. Product- and seller-aware measures are calculated through the order-items table.

---

## Data Preparation

Power Query was used to:

- Import nine CSV source files
- Promote headers where necessary
- Validate text, numeric, date, and datetime types
- Store postcode prefixes as text to preserve leading zeroes
- Remove duplicate category translation keys
- Retain legitimate null delivery dates for incomplete or undelivered orders
- Prepare the source tables before loading them into the semantic model

Additional calculated columns were created for:

- Order purchase date without time
- English product category
- Readable product-category display labels
- Short seller display IDs
- Delivery-performance grouping

---

## Selected DAX Measures

### Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(olist_orders_dataset[order_id])
```

### On-Time Delivery Rate

```DAX
On-Time Delivery Rate =
DIVIDE(
    [On-Time Delivered Orders],
    [Delivered Orders],
    0
)
```

### Late Delivered Orders

```DAX
Late Delivered Orders =
CALCULATE(
    [Total Orders],
    olist_orders_dataset[order_status] = "delivered",
    NOT ISBLANK(olist_orders_dataset[order_delivered_customer_date]),
    olist_orders_dataset[order_delivered_customer_date]
        > olist_orders_dataset[order_estimated_delivery_date]
)
```

### Freight Percentage of Revenue

```DAX
Freight % of Revenue =
DIVIDE(
    [Total Freight Cost],
    [Total Revenue],
    0
)
```

### Average Order Value

```DAX
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

### Positive Review Rate

```DAX
Positive Review Rate =
DIVIDE(
    [Positive Reviews],
    [Total Reviews],
    0
)
```

### Category Late Delivery Rate

```DAX
Category Late Delivery Rate =
DIVIDE(
    [Category Late Delivered Orders],
    [Category Delivered Orders],
    0
)
```


---

## Interactivity and UX

The report includes:

- Synchronized **Year** and **Customer State** slicers
- Tooltips that add order volume and revenue context
- Page-specific pop-up navigation built with bookmarks and the Selection pane
- Consistent KPI-card, chart, colour, border, and spacing standards
- Top-N filtering for seller, category, and state comparisons
- Methodology notes that explain definitions and limitations

---

## Data Scope and Limitations

- The dataset covers historical Brazilian marketplace activity from **2016 to 2018**.
- Monthly trend visuals focus primarily on **January 2017 to August 2018** because early 2016 has very low order volume and later 2018 is incomplete.
- Product cost and seller cost are unavailable, so **revenue is not interpreted as profit**.
- Stock levels, warehouses, purchase orders, replenishment, and stockout events are unavailable, so the project does not claim inventory KPIs.
- Customer, seller, and product identifiers are anonymised.
- The project reflects Brazilian e-commerce operations and is presented as an operational BI case study rather than a current market benchmark.
- The analysis shows association between delivery performance and review score; it does not prove that delivery timing is the only cause of customer ratings.

---

## Tools and Skills Demonstrated

- Microsoft Power BI Desktop
- Power Query
- DAX
- Relational data modelling
- Date-table design and time-based analysis
- Data-quality review
- KPI definition
- Operational and customer-experience analytics
- Dashboard UX and visual design
- Bookmarks, Selection pane, and page navigation
- Business insight communication

---

## Dataset

**Olist Brazilian E-Commerce Public Dataset**

The dataset contains anonymised marketplace orders, order items, products, sellers, customers, payments, reviews, and geolocation data. Add the official dataset link here:

`[Download the Olist dataset](ADD-DATASET-URL-HERE)`

---

## Project Links

- **LinkedIn carousel:** `ADD-LINKEDIN-POST-URL`
- **Video walkthrough:** `ADD-VIDEO-URL`
- **Portfolio page:** `ADD-PORTFOLIO-URL`
- **LinkedIn:** `https://www.linkedin.com/in/kaung-si-thu01`

---

## About Me

I am building practical Business Intelligence and Data Analyst portfolio projects focused on turning operational data into clear, decision-ready reporting. I am currently exploring opportunities in Singapore involving Power BI, data modelling, dashboard development, operational analytics, and process improvement.

If this project is relevant to your team, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/kaung-si-thu01).

---

## Acknowledgements

- Olist for publishing the anonymised e-commerce dataset
- Microsoft Power BI for data preparation, modelling, analysis, and report development

---

## License

This repository documents a personal portfolio project. The dashboard design, DAX, documentation, and analysis may be reused with attribution. The original Olist dataset remains subject to its own source terms and licence.
