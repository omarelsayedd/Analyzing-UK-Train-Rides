# 🚆 UK Train Rides Analysis Dashboard

## 📌 Project Overview
This project provides a comprehensive analysis of UK train operations, ticket sales, and station performance. Using **Microsoft Power BI**, raw data was transformed into actionable insights to identify delay patterns, revenue drivers, and traffic hotspots.

## 📊 Dashboards & Key Insights

### 1. Operational Performance
An overview of trip status and delay drivers.
![Operational Dashboard](operational_dashboard.png)
* **Traffic Volume:** Analyzed **19.87K** total trips.
* **Delay Analysis:** Identified **Signal Failure** as the leading cause of delays (approx. 207 cases), followed by technical issues.
* **On-Time Performance:** The majority of trips are "On time", with a clear visualization of peak delay times.

### 2. Ticket Sales & Revenue
Deep dive into purchasing behavior and financial metrics.
![Ticket Dashboard](ticket_dashboard.png)
* **Total Revenue:** Generated **£382.75K** from **18.52K** tickets.
* **Payment Preferences:** **Credit Cards** dominate transactions (64%), followed by Contactless (31%).
* **Ticket Types:** "Advance" tickets are the highest-selling category, peaking in specific months.

### 3. Station & Route Analysis
Geographical breakdown of journeys.
![Station Dashboard](station_dashboard.png)
* **Top Hubs:** **Manchester Piccadilly** and **Liverpool Lime Street** are the busiest departure stations.
* **Route Insights:** The "North West" route handles the highest volume of journeys.

## 🛠️ Data Modeling (Star Schema)
Built a robust data model to ensure performance and accurate filtering.
![Data Model](data_model.png)
* **Structure:** Star Schema with a central Fact table connected to Dimension tables (`Arrival Destination`, `Departure Station`, `Journey_Schedule`, `Ticket`).
* **Relationships:** One-to-Many relationships established for efficient slicing and dicing.

## 🧰 Tools Used
* **Power BI:** For visualization and dashboard creation.
* **Power Query:** For ETL (Extract, Transform, Load) and data cleaning.
* **DAX:** For calculating measures like Total Revenue and Trip Counts.

## 🚀 How to View
Download the `.pbix` file from this repository to explore the interactive dashboard.
