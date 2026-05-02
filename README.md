# 🏠 Airbnb Listings Analysis — Tableau Mini Project

A Tableau workbook exploring Airbnb listing and calendar data using an **Inner Join**, built as a structured mini project to demonstrate data blending, geographic analysis, pricing insights, and availability trends.

---

## 📌 Project Overview

This project connects two datasets from a single Excel source — **Listings** and **Calendar** — joined on `Listings.id = Calendar.listing_id` using an Inner Join inside Tableau's data source layer. The combined dataset is then analysed across 5 worksheets and consolidated into a final interactive dashboard.

---

## 📸 Dashboard Preview

![Dashboard Preview](https://github.com/SahaAkash-Me/Tableau-Mini-Project-Dashboard-For-AIR_BNB-/blob/main/Image/Dashboard.png?raw=true)

---

## 📁 Files

| File | Description |
|------|-------------|
| `Tableau_Mini_Project_UsingInner_Join.twb` | Tableau workbook file (connects to external Excel source) |
| `Tableau Full Project.xlsx` | Source data file (Listings + Calendar sheets) — required to open the workbook |

> **Note:** The workbook references the Excel file at a local path. When opening on a new machine, Tableau will prompt you to re-point it to your local copy of `Tableau Full Project.xlsx`.

---

## 🔗 Data Model

**Source:** `Tableau Full Project.xlsx`

**Join Type:** Inner Join

```
Listings (id) ──INNER JOIN── Calendar (listing_id)
```

| Table | Rows (approx.) | Key Fields |
|-------|---------------|------------|
| Listings | ~3,819 | id, price, room_type, neighbourhood, bedrooms, review scores, host info, lat/long |
| Calendar | ~10,000 | listing_id, date, available, price |

---

## 📊 Workbook Structure

### Sheets

| Sheet | Analysis Focus |
|-------|---------------|
| **Sheet 1** | Average listing price by zipcode (bar chart) — filtered by zipcode |
| **Sheet 2** | Geographic map of listings by location (latitude/longitude) — filtered by zipcode |
| **Sheet 3** | Calendar price trend over time (date range filter) |
| **Sheet 4** | Average listing price by number of bedrooms — filtered by bedrooms |
| **Sheet 5** | Bedroom count distribution (row chart) — filtered by bedrooms |

### Dashboard

| Dashboard | Contents |
|-----------|----------|
| **Final Dashboard** | Combines all 5 sheets into a single interactive view with linked filters for date range, zipcode, and bedroom count |

---

## 🔍 Key Metrics Analysed

- **Average Price** by zipcode and bedroom count
- **Calendar-based Revenue** (sum of calendar prices) over time
- **Geographic Distribution** of listings using generated lat/long coordinates
- **Availability Trends** across 30, 60, 90, and 365-day windows
- **Bedroom Segmentation** for pricing benchmarks

---

## 🛠️ Tools & Skills Demonstrated

- ✅ Tableau Desktop (v2026.1.1)
- ✅ Inner Join across multiple Excel sheets within a single data source
- ✅ Calculated fields and aggregations (AVG, SUM)
- ✅ Geographic map visualisation using generated coordinates
- ✅ Date range and categorical filters
- ✅ Dashboard assembly with interactive filter actions

---

## 🚀 How to Open

1. Clone or download this repository.
2. Place `Tableau Full Project.xlsx` in an accessible local folder.
3. Open `Tableau_Mini_Project_UsingInner_Join.twb` in **Tableau Desktop**.
4. When prompted, re-direct the data source to your local copy of the Excel file.
5. All sheets and the Final Dashboard will load automatically.

> Tableau Desktop **2020.1 or later** is recommended. The workbook was built on version 2026.1.1.

---

## 📂 Dataset Fields Reference

<details>
<summary>Listings Table (92 columns)</summary>

Key fields used in analysis:

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer | Unique listing identifier (join key) |
| `price` | Integer | Nightly listing price |
| `room_type` | String | Type of room (Entire home, Private room, etc.) |
| `neighbourhood_cleansed` | String | Standardised neighbourhood name |
| `zipcode` | Integer | Postal code |
| `bedrooms` | Integer | Number of bedrooms |
| `latitude` / `longitude` | Real | Geographic coordinates |
| `review_scores_rating` | Integer | Overall review score |
| `host_is_superhost` | String | Whether host is a superhost (t/f) |
| `availability_30/60/90/365` | Integer | Available nights in each window |

</details>

<details>
<summary>Calendar Table (4 columns)</summary>

| Field | Type | Description |
|-------|------|-------------|
| `listing_id` | Integer | Foreign key → Listings.id |
| `date` | Date | Calendar date |
| `available` | String | Availability flag (t/f) |
| `price` | Integer | Price on that specific date |

</details>

---

## 👤 Author

**Akash Saha**
Data Analyst | AML & Fraud Specialist

- 🔗 [LinkedIn](https://www.linkedin.com/in/akashsaha-analyst/)
- 🐙 [GitHub](https://github.com/SahaAkash-Me)
- 🌐 [Portfolio](https://akashsaha-profile.netlify.app/)

---

## 📄 License

This project is for educational and portfolio purposes. The dataset is based on publicly available Airbnb open data.
