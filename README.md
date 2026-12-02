# Pune Urban Heat Island & Air Quality Dashboard

LINK : https://app.powerbi.com/links/e51PrfcK7V?ctid=80422497-e632-410a-964a-2cee17aa1964&pbi_source=linkShare

An interactive Power BI analytics dashboard (`IoT_Designed`) monitoring Urban Heat Island (UHI) intensity and Air Quality Index (AQI) across key localities in Pune, India. The analysis covers a 60-day period from **September 23 to November 21, 2026**, comparing urban zones against a green reference baseline.

---

## 📊 Overview & Key Metrics

The dashboard benchmarks four major urban hubs (**Swargate**, **Shivajinagar**, **Hadapsar**, and **Katraj**) against **Vetal Tekdi** (green reference zone).

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Average Temperature** | `25.94 °C` | Mean temperature across monitored Pune zones |
| **Average AQI (US Scale)** | `107.31` | Falls within the *Unhealthy for Sensitive Groups* range |
| **Hottest Area (Overall UHI)** | **Hadapsar** | Exhibits the highest sustained heat island effect |
| **Maximum Night UHI** | `1.37 °C` | Peak nocturnal temperature differential vs. reference |

---

## 🗂️ Report Structure

The Power BI report is organized into five analytical pages:

1. **Overview**
   * **KPI Summary Cards:** Average Temperature (`25.94 °C`), Average AQI (`107.31`), Hottest Area (`Hadapsar`), and Max Night UHI (`1.37 °C`).
   * **Daily AQI Trend (Pune):** Time-series tracking of daily city-wide AQI fluctuations between October and November 2026.
   * **Area-wise Temperature Trend:** Comparative daily temperature curves across Hadapsar, Katraj, Shivajinagar, Swargate, and Vetal Tekdi.
   * **Day vs. Night UHI by Area:** Clustered bar comparison illustrating daytime (`uhi_day`) versus nighttime (`uhi_night`) heat retention across localities.
   * **AQI Category Distribution:** Breakdown of 300 total area-day observations:
     * **Unhealthy for Sensitive Groups:** 165 observations (`55%`)
     * **Moderate:** 120 observations (`40%`)
     * **Unhealthy:** 15 observations (`5%`)
2. **UHI Analysis** – Deep dive into daytime and nighttime thermal differentials relative to the Vetal Tekdi green baseline.
3. **AQI & Weather** – Correlation analysis between air quality levels and meteorological parameters.
4. **AQI Forecast** – Predictive modeling and short-term air quality projections.
5. **Key Insights** – Executive takeaways and spatial environmental findings.

---

## 🛠️ Tech Stack & Data Specifications

* **BI & Visualization:** Microsoft Power BI Desktop / Power BI Service
* **Data Source:** IoT environmental sensor dataset (`IoT_Designed`, last updated `25/11/2026`)
* **Spatial Scope:** Hadapsar, Katraj, Shivajinagar, Swargate, and Vetal Tekdi (Reference)
* **Temporal Scope:** 60-day window (`23 Sep 2026 – 21 Nov 2026`, 300 total location-day records)

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Microsoft Power BI Desktop** (or view the published report in Power BI Service).
3. Use the left navigation pane to switch between **Overview**, **UHI Analysis**, **AQI & Weather**, **AQI Forecast**, and **Key Insights**.
4. Apply page-level or report-level filters via the **Filters** pane on the right to isolate specific areas or date ranges.
