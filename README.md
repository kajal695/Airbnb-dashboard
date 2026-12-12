
### 1. Project Title / Headline
Global Airbnb Performance & Host Analytics Dashboard
A dynamic, interactive Power BI data visualization tool built to explore global Airbnb market trends—focusing on listing growth, pricing distribution, customer ratings, review seasonality, and host verification across major international cities.

---

### 2. Short Description / Purpose
The Global Airbnb Performance Dashboard is an interactive analytical Power BI report designed to analyze **2,79,712 listings**, **1,82,024 hosts**, and **5.37M+ reviews** across **10 global cities** and **144 property types**. The dashboard highlights key hospitality metrics such as city-wise market share, room-type pricing, multi-dimensional guest ratings, review frequency over time, and host verification status. This tool is intended for hospitality analysts, property managers, investors, and data-driven strategists seeking to understand market performance and guest trust patterns on Airbnb.

---

### 3. Tech Stack
The dashboard was built using the following tools and technologies:
*  **Power BI Desktop** – Main data visualization platform used for multi-page report creation and interactive storytelling.
*  **Power Query** – Data transformation and cleaning layer used for reshaping, filtering, and preparing raw listing and review datasets.
*  **DAX (Data Analysis Expressions)** – Used for calculated measures, KPI cards (total listings, hosts, reviews, verification percentages), and dynamic visuals.
*  **Data Modeling & Navigation** – Structured relationships across listing, host, and review tables along with interactive page navigation (`Overview`, `Ratings`, `Ratings2`) and filter panes (`City_rank`, `Communication`).
*  **File Format** – `.pbix` for Power BI development and `.png` for dashboard previews.

---

### 4. Data Source
**Source:** kaggle Global Airbnb Listings & Reviews Dataset (2008–2020)

Data covering **2,79,712 Airbnb listings** across **10 major cities**, including details on host IDs, verification status, profile pictures, property and room types, nightly pricing, multi-category guest ratings, and **5,373K (5.37 million) historical reviews**.

---

### 5. Features / Highlights

* **Business Problem**
  The short-term rental market generates massive booking volume worldwide, yet hosts, property managers, and market analysts struggle to evaluate city-level competition, pricing trends, seasonal demand drops, and the real impact of host verification on guest trust.

  **Key questions answered:**
  * Which cities and property types dominate Airbnb supply and pricing?
  * How did guest review frequency evolve from 2008 to 2020, and how severely did 2020 impact travel demand?
  * How strongly do profile pictures and identity verification correlate with active hosts on the platform?

* **Goal of the Dashboard**
  To provide a clean, multi-page executive view of Airbnb’s global footprint—enabling users to slice performance by city rank, communication scores, room types, and time periods to uncover actionable market and trust insights.

* **Walkthrough of Key Visuals**
  * **Executive KPI Cards (`Overview` Page):** Displays top-level metrics at a glance—**2,79,712 Listings**, **1,82,024 Hosts**, **144 Property Types**, and **5,373K Reviews**.
  * **Listing & Price Breakdown (`Overview` Page):** Compares city share, room-type distribution, and historical listing growth from 2008 to 2020.
  * **Review Frequency Trend (`Ratings` Page):** Line chart tracking review volume from 2008–2020, highlighting steady growth to a **166K peak** followed by a sharp drop to **11K** in 2020 (COVID-19 impact) and partial rebound to **65K**.
  * **Identity Verification vs. Profile Photo Matrix (`Ratings` Page):** Custom shield-shaped breakdown showing that **201K** accounts have both a verified identity and profile picture (66.9% fully verified overall), **78K** have a profile picture without verified identity, while only **916** total lack a profile photo.
  * **Multi-Metric Guest Ratings (`Ratings` & `Ratings2` Pages):** Evaluates guest satisfaction across core pillars such as communication, cleanliness, accuracy, check-in, location, and value.

* **Business Impact & Insights**
  * **Trust & Conversion Optimization:** With **279K** accounts using profile photos and **201K** fully verified, hosts can clearly see that profile transparency and identity verification are baseline standards for building guest trust.
  * **Demand & Seasonality Planning:** Tracking the 2008–2020 review curve helps property managers anticipate seasonal peaks and plan pricing buffers during sudden market downturns.
  * **Market Entry & Pricing Strategy:** Investors can compare city saturation and room-type pricing across 10 cities to identify high-performing property categories.

---

### 6. Screenshots / Demos
https://github.com/kajal695/Airbnb-dashboard/blob/main/Screenshot%202026-12-12%20124859.png

