# 🏷️ UNSPSC Serial Control Analysis Dashboard

A **Microsoft Power BI** report analyzing all active UNSPSC (United Nations Standard Products and Services Code) codes within the company's system and how they are configured across **Physical Orgs** (warehouses) and **Drop Ship Orgs**. The dashboard surfaces serial control compliance gaps — identifying which product categories require serial tracking, which don't, and which are misconfigured.

---

## 📋 Overview

| Detail | Description |
|--------|-------------|
| **Tool** | Microsoft Power BI |
| **Data Scope** | All active UNSPSC codes in the company's ERP system |
| **Key Dimensions** | Physical Orgs, Drop Ship Orgs, Serial Control (Yes / No / Mismatch) |
| **Purpose** | Identify serial control misconfigurations and compliance gaps by product category |

---

## 🖼️ Dashboard Preview

### Page 1 — Serial Control Summary Table
Detailed table of all UNSPSC codes with their serial control breakdown: **% Yes Serial**, **% No Serial**, **% Mismatch**, and absolute quantities. KPI cards at the bottom show overall rates:
- **1.08%** Mismatch rate
- **89.30%** No Serial
- **9.62%** Yes Serial

Includes a **searchable UNSPSC Description slicer** for filtering by product category.

![Serial Control Summary](unspsc1.png)

---

### Page 2 — Serial Control by Drop Ship Orgs
Stacked bar chart showing **% Yes Serial (green)**, **% No Serial (red)**, and **% Mismatch (grey)** for each UNSPSC description across **Drop Ship organizations**. Highlights which non-physical items are incorrectly flagged with serial control requirements.

![Drop Ship Orgs](unspsc2.png)

---

### Page 3 — Serial Control by Physical Orgs
Same breakdown for **Physical Orgs (warehouses)**, identifying which physical product categories have serial control configured correctly vs. those with gaps or mismatches.

![Physical Orgs](unspsc3.png)

---

## 🔍 Key Analysis Points

| Metric | Insight |
|--------|---------|
| **% Yes Serial** | Products that require serial tracking — expected for physical/tangible items |
| **% No Serial** | Products with no serial requirement configured |
| **% Mismatch** | Products where serial control setup doesn't align with the expected org configuration — key compliance risk |
| **Drop Ship vs. Physical** | Drop ship items are non-physical; serial control on these indicates a misconfiguration |

---

## 🛠️ Tools & Features Used

| Feature | Description |
|---------|-------------|
| **Power BI Desktop** | Report design and data modeling |
| **DAX Measures** | Custom % calculations for Yes Serial, No Serial, and Mismatch rates |
| **Stacked Bar Charts** | Visual comparison of serial control breakdown per UNSPSC category |
| **Matrix / Table Visual** | Detailed view with sortable columns for all UNSPSC codes |
| **KPI Cards** | High-level summary metrics at a glance |
| **Search Slicer** | Searchable UNSPSC Description filter for drill-down analysis |

---

## 📁 Project Structure

```
unspsc-serial-control/
│
├── unspsc1.png      # Screenshot — Summary Table
├── unspsc2.png      # Screenshot — Drop Ship Orgs
├── unspsc3.png      # Screenshot — Physical Orgs
└── README.md
```

> ⚠️ **Note:** The source `.pbix` file is not included in this repository as it contains proprietary company data.

---

## 📌 Key Insights

- The overall **mismatch rate is 1.08%**, meaning a small but meaningful subset of UNSPSC codes have inconsistent serial control configurations
- **Drop Ship Orgs** show certain product categories (e.g. ATM interface cards, isolation transformers) with notable mismatch rates up to **12%** — these are non-physical items incorrectly assigned serial control
- **Physical Orgs** show higher serial control usage overall, with categories like network routers, switches, and server load balancers carrying significant mismatch rates
- This analysis supports data quality and compliance initiatives in ERP/supply chain environments

---

## 👤 Author

**Priscila Salgado**
- 📧 priscisb09@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/priscila-salgado-84914615b)
