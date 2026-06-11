# 📦 Procurement Analytics Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-52%2B%20Measures-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio%20Ready-brightgreen?style=for-the-badge)

A fully interactive procurement analytics dashboard built in **Power BI Desktop**, designed to give procurement teams end-to-end visibility into supplier performance, spend analysis, purchase order tracking, and compliance monitoring.

> **Note:** All data used in this dashboard is **synthetic** and represents a fictional UK retail company (*Margab*). No real business data is included.

---

## 📸 Dashboard Pages

**Overview Supply Chain**
![Overview Supply Chain](screenshots/01-overview-supply-chain.png)

**Spend Analysis**
![Spend Analysis](screenshots/02-spend-analysis.png)

**Vendor Management**
![Vendor Management](screenshots/03-vendor-management.png)

**PO Pending Approval**
![PO Pending Approval](screenshots/04-po-pending-approval.png)

**POs After Fact**
![POs After Fact](screenshots/05-pos-after-fact.png)

---

## 🚀 Key Features

- **Supply Chain Overview** — KPIs for PO count, PRs, suppliers, approval duration, and procure-to-pay cycles
- **Spend Analysis** — expenditure breakdown by cost range, department, category, project type, and supplier concentration
- **Vendor Management** — supplier scorecards with on-time delivery %, return rates, total spend, emergency purchases, and KPI trends
- **PO Pending Approval** — real-time visibility into POs awaiting sign-off with timeline analysis and assignee tracking
- **POs After Fact** — post-receipt analysis with variance tracking and department-level purchase patterns
- **52+ DAX Measures** — custom KPIs including on-time delivery %, approval durations, spend trends, supplier rankings, and cycle time calculations
- **Oracle ERP Schema** — data model aligned with Oracle Fusion Procurement conventions (PO, PR, supplier, cost centre entities)
- **Dynamic Filtering** — year/date slicers and cross-report filtering across all 5 dashboard pages

---

## 🛠 Tech Stack

| Tool | Usage |
|------|-------|
| Power BI Desktop | Report development & visualisation |
| DAX | 52+ custom measures & calculated columns |
| Power Query (M) | Data transformation & cleansing |
| Oracle ERP (schema) | Source data structure reference |

---

## 📁 Repository Structure

```
procurement-dashboard/
├── README.md
├── .gitattributes
├── Procurement Dashboard - Margab.pbix
└── screenshots/
    ├── 01-overview-supply-chain.png
    ├── 02-spend-analysis.png
    ├── 03-vendor-management.png
    ├── 04-po-pending-approval.png
    └── 05-pos-after-fact.png
```

---

## 📂 How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone or download this repository
3. Open `Procurement Dashboard - Margab.pbix`
4. All data is embedded — no external connections required

---

## 📊 Data Model Overview

The data model follows a **star schema** design with:
- A central **fact table** for purchase order line items
- Dimension tables for **Suppliers**, **Categories**, **Date**, **Cost Centres**, and **Contracts**
- All relationships managed via Power BI's relationship editor

> All data is synthetic and generated for portfolio demonstration purposes only.

---

## 👤 Author

**Abdullah**
- 💼 [LinkedIn](linkedin.com/in/abdullahfakh-ruh)
- 🐙 [GitHub](https://github.com/abdullahfakh)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use it as inspiration for your own dashboards.
