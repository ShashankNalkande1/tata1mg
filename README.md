<div align="center">

<img src="assets/banner.jpg" alt="Tata 1mg Healthcare & E-Commerce SQL Analytics Banner" width="100%" />

# 💊 Tata 1mg Healthcare & E-Commerce SQL Analytics

**End-to-end SQL & Python analytics on a simulated healthcare e-commerce platform (Jan 2025 – Oct 2026)**

[![Database](https://img.shields.io/badge/Database-SQLite3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](tata1mg_db_sqlite.sql)
[![Notebook](https://img.shields.io/badge/Notebook-Jupyter%20%2F%20Colab-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](Untitled5.ipynb)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](Untitled5.ipynb)
[![Visualization](https://img.shields.io/badge/Charts-Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)](#-visual-insights-gallery)
[![Dataset](https://img.shields.io/badge/Rows-117%2C513-FF6F61?style=for-the-badge)](#-database-schema-9-tables)
[![Deck](https://img.shields.io/badge/Presentation-PowerPoint-B7472A?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](Tata%201mg%20SQL%20Project%20A%20Year%20in%20the%20Analytics%20Team.pptx)

[📌 Overview](#-overview) • [🗄️ Database Schema](#️-database-schema-9-tables) • [📊 Key Findings](#-summary-of-findings) • [🖼️ Visual Gallery](#️-visual-insights-gallery) • [🚀 Quick Start](#-how-to-run) • [📁 Files](#-repository-structure)

</div>

---

## 📌 Overview

This project delivers an end-to-end SQL and Python analysis of a simulated **Tata 1mg** healthcare e-commerce dataset spanning **January 2025 to October 2026** (**117,513 rows** across **9 relational tables** and **15 Indian cities**).

It answers **10 core business questions** across:
- 📦 **Order Fulfillment & Revenue** — monthly executive KPIs and city-level demand concentration
- ⚡ **Express Delivery SLAs** — 60-minute SLA breach detection and hourly bottleneck diagnosis
- 🌡️ **Seasonal Demand & Stockouts** — YoY Fever & Cold surges and SKU-level lost orders
- 🧪 **Diagnostic Lab Operations** — weekly fever panel spikes and phlebotomist leaderboard rankings
- 💊 **Generic Substitution & Growth** — patient savings from generics and acquisition channel AOV

> **Dataset Attribution:** Simulated teaching dataset by `@analyticswithayushi`. Not affiliated with Tata 1mg.

---

## 🎯 Headline Metrics

| Metric | Value | Context |
| :--- | :---: | :--- |
| 🗓️ **Time Span** | **Jan 2025 – Oct 2026** | 22 months of pharmacy, lab & consultation data |
| 🗃️ **Total Records** | **117,513** | Across 9 normalized relational tables |
| 🏙️ **Geographic Coverage** | **15 Cities** | Top 3 (Delhi, Bengaluru, Mumbai) = **44.84%** of orders |
| 💰 **Oct 2026 Delivered Revenue** | **₹1,897,452.05** | 1,658 / 1,800 orders delivered (**92.1%** rate, **₹1,144.42** AOV) |
| 🚨 **Express SLA Outlier** | **Pune — 29.32%** | 212 / 723 orders >60 min vs. 6.54%–8.44% in other cities |
| 💊 **Generic Substitution Savings** | **₹777,909.30** | Across 5 categories; led by Diabetes (**₹275,291.91**) |

---

## 🗄️ Database Schema (9 Tables)

```mermaid
erDiagram
    cities ||--o{ customers : "resides_in"
    cities ||--o{ phlebotomists : "operates_in"
    customers ||--o{ orders : "places"
    customers ||--o{ lab_bookings : "books"
    customers ||--o{ consultations : "attends"
    orders ||--o{ order_items : "contains"
    products ||--o{ order_items : "included_in"
    lab_tests ||--o{ lab_bookings : "booked_for"
    phlebotomists ||--o{ lab_bookings : "collects"
```

| Table | Rows | Description |
| :--- | :---: | :--- |
| 🏙️ `cities` | `15` | Tier-1 & Tier-2 Indian city hubs and regional groupings |
| 👥 `customers` | `5,000` | Registered patients with city and acquisition channel metadata |
| 💊 `products` | `116` | Pharmacy SKUs, categories, pricing, and generic alternatives |
| 🛒 `orders` | `29,998` | Order timestamps, delivery status, express flags, and SLA durations |
| 🧾 `order_items` | `64,736` | Line-item quantities, stockout flags, and generic switch savings |
| 🧪 `lab_tests` | `20` | Diagnostic test catalog (including Fever Panel tests) |
| 🩺 `phlebotomists` | `63` | Field sample-collection staff assigned to city hubs |
| 📅 `lab_bookings` | `11,565` | Home sample collection bookings and completion statuses |
| 👨‍⚕️ `consultations` | `6,000` | Online doctor consultation records |
| **Total** | **`117,513`** | **Full relational dataset** |

---

## 📊 Summary of Findings

| # | Domain | Topic | Key Result |
| :---: | :---: | :--- | :--- |
| **Q1** | 📦 Fulfillment | **October 2026 Performance** | **1,800** orders, **1,658** delivered (**92.1%** delivery rate), **₹1,897,452.05** revenue, **₹1,144.42** AOV |
| **Q2** | 🏙️ Demand | **Top Cities by Orders** | **Delhi (16.74%)**, **Bengaluru (15.00%)**, and **Mumbai (13.10%)** make up **44.84%** of all orders |
| **Q3** | ⚡ Logistics | **Express SLA Breaches (>60 min)** | **Pune** is an outlier at **29.32%** breach rate (212/723 orders) vs. **6.54%–8.44%** in other cities |
| **Q4** | 🌡️ Seasonality | **Fever & Cold YoY Growth (Sep–Oct)** | **North** grew **+98.5% YoY** (₹38,345 → ₹76,098), ahead of Central (**+46.4%**) and West (**+44.1%**) |
| **Q5** | 🧪 Diagnostics | **Fever Panel Booking Spikes** | **>50% WoW spikes** (min 15 bookings) hit **Delhi (+400% Sep 14)**, **Jaipur (+466.7% Sep 21)**, **Lucknow (+1400% Sep 28)** |
| **Q6** | 🚫 Inventory | **Fever & Cold Stockouts (Sep–Oct 2026)** | All ≥5-order stockouts occurred in **Delhi & Gurugram**, led by **Hydrolyte ORS Powder** (23 orders / 39 units) |
| **Q7** | 🩺 Field Ops | **Top 3 Phlebotomists per City** | Ranked across **15 cities** with `DENSE_RANK()`, led by **Gurpreet Yadav** (Ahmedabad, 250) and **Isha Khan** (Delhi, 248) |
| **Q8** | 💊 Savings | **Generic Substitution Savings** | **₹777,909.30** total savings across 5 categories, led by **Diabetes** (**₹275,291.91**, **17.71%** switched) |
| **Q9** | 🕒 Bottlenecks | **Pune Express Bottleneck Hours** | Evening peak hours (**18:00–21:00**, 47–71 orders/hr) average **55.8–58.4 min**, peaking at **58.38 min at 21:00** |
| **Q10** | 📣 Growth | **Acquisition Channel AOV** | **Corporate** has the highest AOV (**₹1,212.61**), while **Organic** brings the largest revenue (**₹14.06M**) |

---

## 🖼️ Visual Insights Gallery

All 10 visualizations below are generated directly from SQLite queries in [`Untitled5.ipynb`](Untitled5.ipynb).

### 🔥 Featured Highlights

<table>
  <tr>
    <td width="50%" align="center">
      <b>Q1 — October 2026 Pharmacy Performance</b><br/>
      <img src="assets/charts/q1_chart.png" alt="Q1 October 2026 Performance" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Q3 — Express Delivery SLA Breach Rate by City</b><br/>
      <img src="assets/charts/q3_chart.png" alt="Q3 Express SLA Breaches" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Q8 — Generic Medicine Substitution Savings</b><br/>
      <img src="assets/charts/q8_chart.png" alt="Q8 Generic Substitution Savings" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Q10 — Acquisition Channel AOV vs. Revenue</b><br/>
      <img src="assets/charts/q10_chart.png" alt="Q10 Acquisition Channel AOV" width="100%" />
    </td>
  </tr>
</table>

<details>
<summary><b>📂 View All Remaining Charts (Q2, Q4, Q5, Q6, Q7, Q9)</b></summary>
<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <b>Q2 — Top Cities by Order Volume</b><br/>
      <img src="assets/charts/q2_chart.png" alt="Q2 Top Cities" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Q4 — Regional Fever & Cold Demand Growth (YoY)</b><br/>
      <img src="assets/charts/q4_chart.png" alt="Q4 Regional Fever & Cold Growth" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Q5 — Sudden Spikes in Fever Panel Lab Bookings</b><br/>
      <img src="assets/charts/q5_chart.png" alt="Q5 Fever Panel Spikes" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Q6 — Fever & Cold Stockouts by City & Product</b><br/>
      <img src="assets/charts/q6_chart.png" alt="Q6 Fever & Cold Stockouts" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Q7 — Top Phlebotomists per City</b><br/>
      <img src="assets/charts/q7_chart.png" alt="Q7 Top Phlebotomists" width="100%" />
    </td>
    <td width="50%" align="center">
      <b>Q9 — Pune Express Delivery Bottleneck Hours</b><br/>
      <img src="assets/charts/q9_chart.png" alt="Q9 Pune Bottleneck Hours" width="100%" />
    </td>
  </tr>
</table>

</details>

---

## 📁 Repository Structure

```text
tata1mg/
├── 📄 README.md                                                  # Project documentation & visual report
├── 📓 Untitled5.ipynb                                            # Colab-ready SQLite + Matplotlib analysis notebook
├── 🗄️ tata1mg_db_sqlite.sql                                      # SQLite3 database script (9 tables, 117,513 rows)
├── 📋 questionslist.txt                                          # Plain-text list of all 10 business questions & tables
├── 📊 Tata 1mg SQL Project A Year in the Analytics Team.pptx     # Executive presentation deck
└── 🖼️ assets/
    ├── banner.jpg                                                # Repository hero banner
    └── charts/
        ├── q1_chart.png ... q10_chart.png                        # Exported Matplotlib charts for Q1–Q10
```

---

## 🚀 How to Run

### Option 1: Jupyter / Google Colab (Recommended)
1. Open [`Untitled5.ipynb`](Untitled5.ipynb) in **Google Colab** or **Jupyter Notebook** locally.
2. Run the first cell — it loads `tata1mg_db_sqlite.sql` automatically if present in the working directory (or prompts for upload in Colab).
3. Run the remaining cells sequentially to execute all 10 SQL queries via `run_sql()` and render the Matplotlib charts.

### Option 2: Browser-Based SQLite
1. Go to [sqliteonline.com](https://sqliteonline.com/).
2. Click **File → Open SQL** and select [`tata1mg_db_sqlite.sql`](tata1mg_db_sqlite.sql).
3. Run any query from [`questionslist.txt`](questionslist.txt) or [`Untitled5.ipynb`](Untitled5.ipynb) directly in the browser.
