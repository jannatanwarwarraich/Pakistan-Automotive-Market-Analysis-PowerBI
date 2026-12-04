# 🚗 Pakistan Automotive Market Analysis | Power BI Dashboard

## 📌 Project Overview
An interactive Business Intelligence dashboard built in **Power BI** to analyze **2,800+ vehicle listings** across Pakistan. This project explores pricing trends, mileage distribution, regional demand, and fuel preferences across **11 major automotive brands**.

---

## 🛠️ Data Modeling & Technical Architecture
* **Data Cleaning & Transformation (Power Query):** Split raw `Make Model` strings into clean `Brand` and `Car Model` attributes, standardized city names, and handled missing/anomalous mileage entries.
* **Dynamic Visual Integration:** Built a separate `Car_Image` dimension table containing categorized **Image URLs** (`Data Category: Image URL`), enabling the dashboard to dynamically display the corresponding car photo when a user selects a brand.
* **Star Schema Modeling:** Connected the `Car_Image` lookup table to the main `Cars_dataset` fact table via a **One-to-Many (1:*) relationship**.
* **Custom DAX Measures:** Created explicit DAX measures for responsive KPI tracking:
  * `Total Cars`
  * `Total Brands`
  * `Average Price`
  * `Average KM`

---

## 📊 Key Dashboard Features
1. **Interactive Brand Slicer:** Filter insights across **11 car brands** (*Changan, Chevrolet, Daihatsu, FAW, Honda, Hyundai, KIA, Mercedes, Mitsubishi, Suzuki, and Toyota*).
2. **KPI Summary Cards:** Real-time display of Total Listings, Average Price (PKR), and Average Mileage (KM).
3. **Price & Yearly Trends:** Comparison of `Low` vs. `High` price segments alongside listing volume and average price fluctuations over model years.
4. **Geographic Distribution:** Filled/bubble map visualizing vehicle registrations across major cities and provinces in Pakistan.
5. **Fuel Type Breakdown:** Donut chart illustrating market share between **Petrol** and **CNG** vehicles.

---

## 🧰 Tools & Technologies
* **Power BI Desktop** (Data Visualization & Reporting)
* **Power Query** (ETL & Data Transformation)
* **DAX** (Data Analysis Expressions)
* **Microsoft Excel** (Raw Data Source)

---

## 📂 Repository Structure
* `Pakistan Automotive Market Analysis power bi.pbix` – Complete Power BI dashboard file
* `Pakistan_Automotive_Market_Analysis.xlsx` – Cleaned automotive dataset
* `Untitled design.mp4` – Video walkthrough of the interactive dashboard
* `README.md` – Project documentation
