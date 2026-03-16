# 🏠 Airbnb Market Analysis: Madrid vs Barcelona
### A data-driven comparison of Spain's two largest short-term rental markets

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Tools](https://img.shields.io/badge/Tools-SQL%20%7C%20Excel%20%7C%20Google%20Sheets-blue)
![Data](https://img.shields.io/badge/Records-33.968%20listings-orange)
![Source](https://img.shields.io/badge/Source-Inside%20Airbnb-red)
![Phase](https://img.shields.io/badge/Phase-1%20of%203-lightgrey)

---

## 📌 Business Context

Spain receives over 80 million tourists per year, with Madrid and Barcelona
as the two main destinations. The short-term rental market in both cities
has grown significantly in recent years, but the two markets operate
differently in terms of pricing, supply, neighbourhood distribution,
and guest satisfaction.

**Core business question:**
> If a property owner or investor wants to enter or optimise their presence
> in the Spanish short-term rental market — which city offers better
> conditions, and what type of listing should they prioritise?

---

## 🎯 Project Objective

Compare the Airbnb markets in Madrid and Barcelona across price,
room type, location, and availability to generate actionable
recommendations for market entry or portfolio optimisation.

---

## ❓ Business Questions

This analysis is structured around six core questions:

1. In which city are listings more expensive, and why?
2. What type of accommodation (private room, entire flat) dominates each city?
3. Which neighbourhoods concentrate the highest-rated listings?
4. Is there a relationship between price and guest rating?
5. What characteristics are associated with higher occupancy?
6. **Final recommendation:** If a property owner wants to maximise
   revenue, which city and listing type should they choose?

---

## 📦 Data Source

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/)
Open data made available for research and analysis purposes.

| File | City | Original records |
|------|------|-----------------|
| `listings_madrid.csv` | Madrid | 25.001 |
| `listings_barcelona.csv` | Barcelona | 19.411 |

**Combined raw dataset: 44.125 records · 18 variables**

---

## 🧹 Data Cleaning & Wrangling

To ensure accurate analysis and avoid bias in price comparisons,
a strict cleaning protocol was applied using advanced filtering functions.

### Process metrics

| Stage | Records |
|-------|---------|
| Initial dataset (combined) | 44.125 |
| Records removed | 7.157 |
| **Final dataset for analysis** | **33.968** |

### Actions performed

**1. Outlier & price error treatment**
Records with `price = 0` (invalid data) and `price > 1,000€` were removed.
The 1,000€ threshold was set to prevent ultra-luxury listings from
distorting market averages, keeping the study focused on the
standard tourist accommodation sector.

**2. Geographic integrity**
A full audit of the `neighbourhood` column was conducted.
All empty records were identified and removed, ensuring that
100% of remaining rows have an assigned neighbourhood —
enabling fully reliable zone-level analysis.

**3. Variable consistency**
Rows with empty `room_type` fields were discarded, guaranteeing
that every entry can be classified by accommodation type
(entire flat, private room, shared room, hotel room).

**Technical note:** Cleaning was executed using Google Sheets `=FILTER()`
function to preserve raw data integrity and produce a clean,
null-free working dataset.

---

## 🗺️ Project Roadmap

- [x] **Phase 1** — Data collection, cleaning & SQL analysis *(in progress)*
  - [x] Dataset download and combination
  - [x] Data cleaning and wrangling
  - [ ] SQL exploratory analysis
  - [ ] SQL comparative analysis
  - [ ] Visualisations (Google Sheets)
  - [ ] Business conclusions
- [ ] **Phase 2** — Interactive dashboard (Tableau Public)
- [ ] **Phase 3** — Python analysis & geospatial visualisation

*This project evolves alongside the Google Data Analytics Certificate.*

*Each phase will be documented with updated findings and new techniques
as skills are acquired.*

---

## 🛠️ Tools & Process

| Phase | Tool | Task |
|-------|------|------|
| Data collection | Inside Airbnb | Download and combine city datasets |
| Data cleaning | Google Sheets | Filtering, outlier removal, null handling |
| Analysis | SQL (BigQuery) | Aggregations, comparisons, segmentation |
| Visualisation | Google Sheets → Tableau *(Phase 2)* | Charts and dashboard |
| Advanced analysis | Python *(Phase 3)* | Geospatial maps, sentiment analysis |

---

## 👤 About

**Antonio Gil** — Aspiring Data Analyst
Currently completing the Google Data Analytics Certificate.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/antonio-manuel-gil-pozo-71578723a)
📧 amgilpozo@gmail.com
