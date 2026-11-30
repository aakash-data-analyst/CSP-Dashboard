# 📊 SBI CSP Mobile Operations Dashboard (Looker Studio)

A mobile-first, bilingual (Hindi + English) interactive operations dashboard built in **Google Looker Studio** and powered by **Google Sheets**, designed for banking agents to monitor daily Customer Service Point (CSP) transactions on the go.

🔗 **[View Live Interactive Dashboard](Apna Looker Studio Link Yahan Paste Karein)**

---

## 🖼️ Dashboard Preview

![SBI CSP Dashboard Preview](dashboard-preview.png)

---

## 🚀 Key Features & KPIs

* **Today's Key KPIs (2x2 Grid):**
  * **Total Withdraw (`कुल निकासी`):** Tracks daily cash withdrawal volume with day-over-day (`%` vs yesterday) comparison.
  * **Total Deposit (`कुल जमा`):** Tracks daily deposit volume with day-over-day comparison.
  * **Total Transactions (`कुल लेनदेन`):** Monitors daily transaction count and daily trend delta.
  * **Active Customers (`सक्रिय ग्राहक`):** Tracks active customer count compared against the previous week.
* **7-Day Transaction Trend (`पिछले 7 दिन लेनदेन`):** Smooth time-series area/line chart tracking weekly transaction momentum.
* **Customer Withdraw vs. Deposit (`ग्राहक निकासी vs जमा`):** Horizontal stacked bar chart comparing withdrawal and deposit volumes per customer.
* **Customer Details Table (`ग्राहक विवरण`):** Sortable breakdown by Customer Name, CIF/ID, Cash Withdraw, and Cash Deposit with conditional color highlighting.
* **Interactive Controls:** Dynamic Date Range selector and Customer CIF/ID filter for instant lookups.

---

## 🛠️ Tools & Tech Stack

* **BI & Visualization:** Google Looker Studio
* **Data Source & Cleaning:** Google Sheets
* **Design Approach:** Mobile-optimized UI (`420x950px`), bilingual labels (Hindi/English), dynamic period comparisons

---

## 📂 Repository Structure

* `README.md` — Project overview, KPI documentation, and live dashboard link.
* `dashboard-preview.png` — High-resolution preview of the mobile dashboard layout.
* `demo-csp-data.csv` — Anonymized sample dataset used to power the dashboard.

---

> **Disclaimer:** All figures, names, and IDs shown in this repository and dashboard are anonymized/demo data created strictly for portfolio and learning purposes.
