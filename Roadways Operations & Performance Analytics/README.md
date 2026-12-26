# Roadways Operations & Performance Analytics

**An interactive Power BI dashboard analyzing Tamil Nadu roadways
operations for 2025--2026.**

## Project Overview

This project uses Microsoft Power BI to explore road transportation
performance across Tamil Nadu. It brings together trip operations,
passenger demand, revenue, fleet utilization, route efficiency,
punctuality, and service delays in a four-page interactive report.

## Project Objectives

-   Monitor trips, passenger volume, revenue, and operating distance.
-   Compare revenue and passenger demand across routes and bus types.
-   Understand fleet utilization and depot-level performance.
-   Analyze punctuality, average delays, trip duration, and
    cancellations.
-   Support data-driven decisions through interactive dashboards.

## Tools & Technologies

-   Microsoft Power BI Desktop
-   Power Query
-   DAX (Data Analysis Expressions)
-   Excel
-   Data modeling and visualization

## Dashboard Pages

### 1. Executive Overview

Provides a high-level summary of roadways performance for 2025--2026.

**Key metrics:** Total Trips, Total Passengers, Total Revenue, Total
Distance, Total Buses, Total Fuel, On-Time Performance, Occupancy, and
Cancellation Rate.

**Visuals:** Year-wise revenue trend, trips and passengers by year,
passenger distribution by bus type, revenue by route, trip performance
distribution, and trips by bus type.

### 2. Route Performance Analysis

Focuses on route-level revenue, passenger demand, occupancy, and
operating efficiency.

**Key metrics:** Total Routes, Total Passengers, Occupancy, and Revenue
per Trip.

**Visuals:** Revenue by route, passengers by route, route performance
table, occupancy by route, and revenue versus distance by route.

### 3. Bus & Fleet Analysis

Examines bus utilization and revenue performance across the fleet.

**Key metrics:** Total Buses, Total Trips, Occupancy, and Average Delay.

**Visuals:** Revenue by depot, revenue by bus ID, passengers by bus
type, revenue by bus type, and bus-level operational details.

### 4. Operations & Service Analysis

Explores operational reliability, delays, and service patterns.

**Key metrics:** Total Trips, On-Time Performance, Average Delay, and
Average Trip Duration.

**Visuals:** Average delay by day, trips by depot, route and bus
operational details, and trips by day of the week.

## Interactive Features

-   Date and bus type slicers
-   Interactive charts and cross-filtering
-   KPI cards
-   Detailed route- and bus-level tables

## Project Files

-   **Power BI report:** `Roadways_Operation_Analytics.pbix`
-   **Dataset:** `Dataset/Roadways_Operations_Analytics_Dataset(2).xlsx`
-   **Dashboard screenshots:** Stored in the `Screenshots/` folder

## Repository Structure

``` text
Roadways-Operations-Performance-Analytics/
├── Roadways_Operation_Analytics.pbix
├── README.md
├── Dataset/
│   └── Roadways_Operations_Analytics_Dataset.xlsx
└── Screenshots/
    ├── Executive Overview.png
    ├── Route Performance.png
    ├── Bus & Fleet Analysis.png
    └── Operation & Service Analysis.png
```


## Dashboard Previews

### Executive Overview

![Executive Overview](https://raw.githubusercontent.com/V-Samuel/Roadways-Operations-Performance-Analytics/main/Roadways%20Operations%20%26%20Performance%20Analytics/Screenshots/ExecutiveOverview.png)

### Route Performance Analysis

![Route Performance Analysis](https://raw.githubusercontent.com/V-Samuel/Roadways-Operations-Performance-Analytics/main/Roadways%20Operations%20%26%20Performance%20Analytics/Screenshots/RoutePerformanceAnalysis.png)

### Bus & Fleet Analysis

![Bus & Fleet Analysis](https://raw.githubusercontent.com/V-Samuel/Roadways-Operations-Performance-Analytics/main/Roadways%20Operations%20%26%20Performance%20Analytics/Screenshots/Bus%26FleetAnalysis.png)

### Operations & Service Analysis

![Operations & Service Analysis](https://raw.githubusercontent.com/V-Samuel/Roadways-Operations-Performance-Analytics/main/Roadways%20Operations%20%26%20Performance%20Analytics/Screenshots/Operation%26ServiceAnalysis.png)

## How to Open the Project

1.  Download or clone this repository.
2.  Open `Roadways_Operation_Analytics.pbix` using Microsoft Power BI
    Desktop.
3.  If Power BI asks for the source data, locate
    `Dataset/Roadways_Operations_Analytics_Dataset(2).xlsx` and update
    the data-source path if needed.
4.  Refresh the data if required.
5.  Explore the four report pages using the slicers and interactive
    visuals.

## Data Notes

The report covers 2025--2026 and includes operational measures such as
trips, passengers, revenue, distance, fuel, occupancy, delays, and
cancellations. The included Excel workbook is the project dataset. Add
further information about the dataset source, collection method, and any
limitations if known.

Only publish datasets you are permitted to share. Remove confidential,
personal, or restricted operational information before making the
repository public.

## Author

**Samuvel V**

------------------------------------------------------------------------

*Developed using Microsoft Power BI for roadways operations and
performance analytics.*
