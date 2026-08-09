# Project: "Urban Threads" — Omnichannel Retail Performance & CX Analytics

## Why this project (and why this domain)

Your ChurnLens and Bank Marketing projects already prove BFSI depth. This project is
deliberately **retail/e-commerce**, because it lets you show a different, equally
in-demand skill: pulling together data that *different departments own and store
differently* — which is exactly the fresher-to-associate gap employers screen for in
Power BI / BI Analyst roles (SQL + Power Query + data modelling + business framing,
not just pretty charts).

---

## 1. The business scenario

**Urban Threads** is a mid-sized Indian fashion & apparel retailer with:
- 5 physical stores (Pune, Mumbai, Bangalore, Delhi, Hyderabad)
- An online store
- ~3,200 customers, ~96 SKUs across Men/Women/Kids/Footwear/Accessories
- FY2025 (Jan–Dec) of operating data

You've been hired as a **Business/Data Analyst** reporting to the Head of Retail
Operations. Four departments each hand you their own export, in their own format,
and ask you to build a single Power BI view that answers cross-functional questions
leadership actually cares about.

| Department | File | Format quirks (intentional, mirrors real life) |
|---|---|---|
| Sales / E-commerce | `sales_transactions.csv` | 4 different date formats, price sometimes stored as `"₹1,769"` text, payment method inconsistently cased (`UPI`/`upi`/`Upi`), ~15–20% missing `customer_id` (guest checkout), ~1% duplicate rows, blank total_amount, negative qty = returns |
| Marketing | `marketing_campaigns.xlsx` | Manually maintained — title rows above the header, inconsistent channel casing (`Google Ads` vs `google ads`), blank `target_city` meaning "All India" |
| Warehouse / Ops (ERP) | `inventory_stock.csv` | SKU casing doesn't match the sales system (`UT-1022` vs `ut-1022`), city names in mixed case, two different date formats, monthly snapshots (sparse — not every SKU at every warehouse every month) |
| Customer Service | `customer_support_tickets.json` | Nested/semi-structured, nullable `resolved_at` (open tickets), tickets link back to `customer_id` **or** `related_order_id`, not always both |

Plus two clean reference files a "central systems team" would give you:
`store_master.csv` and `product_catalog.csv`.

**Files are attached below** — this is your raw data, exactly as four departments would hand it to you.

---

## 2. Business questions you're being asked to answer

Leadership wants a single Power BI report answering:

1. **Revenue & channel performance** — Which channel (online vs. each store) drives the most revenue and margin, and how has it trended month over month?
2. **Marketing ROI** — Which campaigns/channels generated revenue (via promo code redemption) that justified their spend? Which underperformed?
3. **Inventory risk** — Which SKUs/categories are chronically under the reorder level, and roughly how much revenue is being left on the table from likely stockouts?
4. **Customer experience impact** — Does support ticket volume or resolution time correlate with anything in purchase behavior (repeat orders, order value)? Which issue type most needs a process fix?
5. **Store performance** — Which stores are under-delivering relative to their region/marketing spend, and where should inventory investment shift?
6. **(Stretch)** Customer segmentation — who are the highest-value repeat customers, and what do they buy?

Frame your dashboard/report deliverable around these — this is what you'd narrate in an interview.

---

## 3. Suggested end-to-end pipeline (matches what you did for the bank marketing project)

```
Raw files (CSV/XLSX/JSON, 4 depts)
        │
        ▼
Python (pandas) — EXTRACT + CLEAN
        │  - standardize dates to ISO
        │  - strip currency symbols, cast to numeric
        │  - normalize text casing (channel, payment method, SKU, city)
        │  - dedupe exact duplicate rows
        │  - drop fully blank rows
        │  - recompute total_amount = qty * unit_price * (1 - discount%)
        │  - resolve SKU key mismatch between sales & inventory systems
        │  - decide + document a rule for missing customer_id (guest bucket)
        ▼
AWS RDS (PostgreSQL) — LOAD into a star schema
        │  fact_sales, fact_marketing_spend, fact_inventory_snapshot,
        │  fact_support_tickets, dim_product, dim_store, dim_date
        ▼
Power BI Desktop — DirectQuery / Import from RDS
        │  - build relationships (star schema)
        │  - DAX measures: Revenue, Margin %, Stockout Flag, Campaign ROI,
        │    Avg Resolution Time, Repeat Purchase Rate
        ▼
Power BI report — one page per business question above
```

This is the same "Python clean → AWS RDS PostgreSQL → Power BI DirectQuery" stack as
your bank marketing project, so you can genuinely say you've now done it twice —
which is what makes "cloud skills" credible on a resume rather than a one-off.

---

## 4. Suggested star schema (write this as your own SQL DDL — don't just copy)

```
dim_date        (date_key PK, full_date, month, month_name, quarter, year)
dim_store       (store_id PK, store_name, city, region, store_type)
dim_product     (sku PK, product_name, category, sub_category, brand, unit_cost, mrp)

fact_sales             (order_id, date_key FK, store_id FK, sku FK, customer_id,
                         qty, unit_price, discount_pct, total_amount, payment_method, promo_code)
fact_marketing_spend   (campaign_id, date_key FK, channel, budget, impressions, clicks,
                         target_city, promo_code)
fact_inventory_snapshot(snapshot_date_key FK, sku FK, warehouse_id, stock_on_hand,
                         reorder_level, lead_time_days, is_below_reorder)
fact_support_tickets   (ticket_id, created_date_key FK, customer_id, related_order_id,
                         issue_type, channel, resolution_days, satisfaction_rating)
```

Key modelling decisions worth being able to explain in an interview:
- Why `fact_inventory_snapshot` is at the **(SKU, warehouse, month)** grain, not transaction grain.
- How you join `fact_support_tickets` to `fact_sales` when only `related_order_id` OR `customer_id` is populated (an outer join with a fallback key, clearly documented as an assumption).
- Why promo_code is the join key between `fact_sales` and `fact_marketing_spend` for ROI (and its limitation: not every sale is attributable to a specific campaign).

---

## 5. Cleaning checklist (do this in Python/pandas, keep the notebook — it's a resume artifact itself)

- [ ] Parse `order_date` / `snapshot_date` / `last_restock_date` with mixed formats → single ISO date column
- [ ] Strip `₹` and commas from `unit_price`, cast to float
- [ ] Recompute `total_amount` (it's deliberately blank in the raw sales file)
- [ ] Normalize `payment_method` to a fixed set of 5 categories
- [ ] Normalize `channel` casing in the marketing file
- [ ] Normalize `SKU` casing so it joins cleanly to `product_catalog.csv`
- [ ] Drop the ~5 fully blank rows and the ~1% exact-duplicate rows in sales
- [ ] Decide and document: negative `qty` = returns — keep as a separate returns flag, don't just drop
- [ ] Decide and document: missing `customer_id` → bucket as `"GUEST"` rather than dropping the row (you'd lose real revenue)
- [ ] Read the Excel file starting from the correct header row (row 4) — a very common real-world Power Query skill

---

## 6. What this demonstrates to an employer (map this to your resume bullets / interview answers)

1. **Business-analyst thinking** — every deliverable is tied back to one of the 6 leadership questions, not just "I made a dashboard."
2. **Tool range** — Python for ETL, SQL/PostgreSQL for modelling, Power BI (DAX + Power Query) for the front end, AWS RDS for the cloud layer.
3. **Judgment under ambiguity** — you had to make and *document* calls on messy/missing data (guest customers, unresolved tickets, sparse inventory snapshots) — this is what separates a fresher who can drag a bar chart from one who can own a reporting pipeline.
4. **Cross-functional fluency** — you can talk to Marketing, Ops, and CX in their own language because you've modelled a scenario touching all of them, not just Sales.

---

## 7. My suggested improvement on top of what you asked for

Add **one Power BI page that's a "data quality" page** — a small table showing: rows dropped, rows deduped, % of sales with guest customer_id, % of tickets unresolved. This is a small addition that a *lot* of fresher portfolios skip, and it's exactly the kind of thing that makes an interviewer sit up, because it shows you understand that clean-looking dashboards can hide bad upstream assumptions — a very "actuarial" instinct, actually, given your CS1/CB1 prep on data validation.
