# E-commerce Sales & Operations Analysis

**Excel · Data Cleaning · Business Analysis · Dashboard**

An end-to-end business analysis of 150 e-commerce orders (Jan–Jun 2026). The project measures sales performance, finds where the business loses revenue to cancellations, and ends with prioritised recommendations.

![Dashboard](images/dashboard.png)

---

## 1. Business Problem

An online retailer wants to know how well it is selling, which products and cities perform best, and why some orders never turn into revenue. This project answers five questions:

1. What are the total sales and total orders?
2. What is the cancellation rate?
3. Which product category performs best, and which worst?
4. Which cities have the most cancellations?
5. What business problems does the data point to?

## 2. Dataset

| Item | Detail |
|---|---|
| Records | 150 orders, 1 Jan 2026 – 28 Jun 2026 |
| Columns | Order ID, Order Date, Customer, City, Product, Category, Quantity, Sales, Status, Delivery Days, Payment Method |
| Scope | 75 customers, 8 cities, 4 categories, 16 products, 4 payment methods |
| Status values | Delivered, Shipped, Cancelled |
| Type | Synthetic dataset generated with AI (ChatGPT) for practice; not real company data |

## 3. Approach

1. **Data cleaning:** converted text dates into real dates; replaced `-` in *Delivery Days* (cancelled orders) with blanks so averages calculate correctly. No rows were removed and no values were altered.
2. **Analysis:** built every metric with live formulas (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `INDEX/MATCH`, `RANK`), so each number can be traced back to the raw data.
3. **Segmentation:** compared performance by category, product, city, payment method, month, and category × payment method.
4. **Visualisation:** designed a dashboard with six KPI cards and seven charts.
5. **Insights:** wrote eleven findings, each with evidence, a recommended action, and a priority level.

## 4. Key Results

| Metric | Result | How it was calculated |
|---|---|---|
| Total sales (gross) | **₹4,96,350** | Sum of `Sales`, all orders |
| Total orders | **150** | Count of Order IDs |
| Cancellation rate | **16.0%** (24 orders) | Cancelled orders ÷ total orders |
| Sales lost to cancellation | **₹98,900** (19.9%) | Sales of cancelled orders ÷ gross sales |
| Net sales | **₹3,97,450** | Gross sales − cancelled sales |
| Best category | **Electronics** (₹2,11,200, 42.6% of sales) | Highest gross and net sales |
| Worst category by revenue | **Beauty** (₹48,250, 9.7%) | Lowest gross and net sales |
| Highest-cancellation cities | **Kolkata** (6 orders, 21.4%) and **Hyderabad** (4 orders, 20.0%) | Cancelled orders by city |

## 5. Insights

- **Cancellations are the biggest leak.** Only 80% of booked sales survive cancellation, and just ₹2,61,800 (53%) is confirmed delivered.
- **Location matters.** Kolkata, Hyderabad and Ahmedabad cancel about 20% of orders; Mumbai and Pune stay below 10%. Hyderabad alone accounts for 31% of all cancelled value.
- **Payment method matters.** Cash on Delivery (21.2%) and Credit Card (20.8%) cancel far more than Debit Card (5.9%).
- **Fashion is the weakest category on execution.** 25% of Fashion orders are cancelled; for credit-card Fashion orders it is 45% (5 of 11).
- **Orders appear stuck.** 36 orders worth ₹1,35,650 are still marked *Shipped*, and 32 of them are over 30 days old.
- **Electronics is both the engine and a risk.** It leads in 7 of 8 cities, so one problem there would hit total revenue.
- **Beauty is small but healthy,** with the lowest cancellation rate (5.9%).

## 6. Recommendations

| Priority | Action |
|---|---|
| High | Record a reason for every cancellation and set a target below 10%. |
| High | Add confirmation (call, WhatsApp or OTP) for Cash on Delivery orders; check credit-card payment failures. |
| High | Reconcile "Shipped" orders with the courier and flag any order in transit for more than 10 days. |
| High | Compare courier, stock and address-verification practices in Kolkata and Hyderabad with Mumbai and Pune. |
| Medium | Review sizing, returns policy and card checkout for Fashion. |
| Medium | Investigate why Smartwatch, the top product, has the most cancellations (4 of 15 orders). |
| Low | Bundle Beauty items with Fashion and Home orders to raise basket size. |

## 7. Limitations

- Only 150 orders over six months, so city, product and payment rates shift noticeably with one or two orders.
- The data has no cancellation reason, cost, or profit column, so the causes above are hypotheses to test, not proven facts.

## 8. Project Structure

```
Ecommerce-Sales-Operations-Analysis/
├── Ecommerce_Sales_Operations_Analysis.xlsx   # Dashboard, Insights, Analysis, Raw data
├── images/
│   └── dashboard.png
└── README.md
```

| Sheet | Purpose |
|---|---|
| Dashboard | KPI cards, key takeaways and 7 charts |
| Insights | Findings, evidence, recommendations, priority, method notes |
| Analysis | All calculations as live formulas, with a "How it is calculated" column |
| Raw data | Cleaned order data |

## 9. Skills Demonstrated

Data cleaning · Excel formulas (SUMIFS, COUNTIFS, AVERAGEIFS, INDEX/MATCH, RANK) · KPI design · Dashboarding · Root-cause thinking · Business storytelling and recommendations

## 10. Author

**Shraddha Mengji** · [LinkedIn](https://www.linkedin.com/in/shraddha-m-29r02) · [shraddhamengji77@gmail.com](mailto:shraddhamengji77@gmail.com)

