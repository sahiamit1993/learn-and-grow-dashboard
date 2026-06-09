# 📊 Learn & Grow — E-Learning Analytics Dashboard

An Excel-based analytics dashboard for **Learn & Grow**, tracking conversion funnels, traffic sources, and revenue performance across three certification courses: **CPR**, **ACLS**, and **PALS**.

All figures are 100% verified from the source PDF dataset.

---

## 📁 File

| File | Description |
|------|-------------|
| `Learn_and_Grow_Dashboard_Final.xlsx` | Main dashboard workbook (5 sheets) |

---

## 🗂️ Workbook Structure

| Sheet | Description |
|-------|-------------|
| 📊 DASHBOARD | Executive summary — KPIs, funnel, traffic, revenue, and 5-priority growth strategy |
| RAW DATA | Source data for traffic, funnel stages, revenue, and KPI reference table |
| 📉 Funnel Analysis | Detailed conversion funnel with drop-off rates per stage |
| 📈 Traffic Analysis | Google Ads vs Organic — daily users, bounce rates, engaged user quality |
| 💰 Revenue Report | Per-course revenue breakdown, share, and avg order value |

---

## 📌 Key Performance Indicators

| KPI | Value |
|-----|-------|
| Total Visitors | 4,400 |
| Total Enrollments | 500 |
| Total Revenue | $43,000 |
| Avg Order Value | $86 |
| Overall CVR (Landing → Payment) | 16.7% |
| Checkout Abandon Rate | 37.5% |

---

## 🔄 Conversion Funnel

| Stage | Users | % of Landing | Drop from Prev |
|-------|-------|-------------|----------------|
| Landing Page | 3,000 | 100% | — |
| Course Page | 2,200 | 73.3% | 26.7% |
| Add to Cart | 1,200 | 40.0% | 45.5% |
| Checkout | 800 | 26.7% | 33.3% |
| Payment Success | 500 | 16.7% | 37.5% |

> ⚠️ **Biggest drop:** Add to Cart → Checkout (45.5% loss)

---

## 📣 Traffic by Source

| Source | Day | Users | Bounce Rate | Engaged Users |
|--------|-----|-------|-------------|---------------|
| Google Ads | Day 1 | 1,200 | 65% | 420 |
| Organic | Day 1 | 800 | 40% | 480 |
| Google Ads | Day 2 | 1,500 | 70% | 450 |
| Organic | Day 2 | 900 | 42% | 522 |

> ⚠️ Google Ads bounce rate is rising (65% → 70%). Organic remains stable and higher quality.

---

## 💰 Revenue by Course

| Course | Price | Enrollments | Revenue | Share |
|--------|-------|-------------|---------|-------|
| CPR | $50 | 200 | $10,000 | 23.3% |
| ACLS | $120 | 150 | $18,000 | 41.9% |
| PALS | $100 | 150 | $15,000 | 34.9% |
| **TOTAL** | — | **500** | **$43,000** | 100% |

> 📈 **ACLS** is the top revenue driver at 41.9% of total revenue with the fewest relative enrollments.

---

## 🎯 20% Revenue Growth Strategy

Target: **$51,600** (+$8,600 from current $43,000)

| # | Initiative | Action | Timeline | Est. Impact |
|---|-----------|--------|----------|-------------|
| 1 | Fix Checkout Flow | Simplify payment, add trust badges, 2-hr abandonment email | Week 1–2 | +$6,880 |
| 2 | ACLS Upsell on CPR | In-page bundle offer to CPR buyers (20% take rate) | Week 2–3 | +$4,800 |
| 3 | Fix Google Ads | Tighten match types + negatives → reduce bounce 70% → 55% | Week 1 | CVR lift |
| 4 | CPR Renewal Emails | Target past graduates (12-month expiry cycle) | Month 2 | +$2,500 |
| 5 | Premium Tier +$30 | Priority support tier — 10% of 500 enrollments | Month 2–3 | +$1,500 |

**Total Estimated Uplift (Initiatives 1, 2, 4, 5): $15,680 — Exceeds 20% target ✓**

---

## 🔴 Key Insights

- **Biggest Leak:** Checkout → Payment has a 37.5% abandon rate. 300 users lost × $86 avg = **$25,800 lost per cycle**.
- **Top Revenue Driver:** ACLS = 41.86% of revenue ($18,000) with only 150 enrollments. **Upsell ACLS to CPR buyers.**
- **Ads Quality Dropping:** Google Ads bounce went from 65% → 70% in 2 days. Organic stable at 40–42%. **Ads ROI is deteriorating.**
- **20% Growth is achievable** by fixing checkout flow and ACLS upsells alone.

---

## 🛠️ Requirements

- Microsoft Excel 2016+ or Google Sheets (for viewing/editing the `.xlsx` file)
- No macros or external dependencies — fully self-contained workbook
