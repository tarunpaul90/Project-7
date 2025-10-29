# Airline Passenger Satisfaction Dashboard (Power BI)

![Dashboard Screenshot Placeholder](https://via.placeholder.com/800x400.png?text=Add+Screenshot+of+Your+Dashboard+Here)

## 1. Project Overview

This project is a comprehensive 3-page Power BI dashboard designed to analyze and visualize over 129,000 airline passenger survey responses. Its goal is to move beyond high-level metrics and identify the specific, actionable drivers of customer satisfaction and dissatisfaction.

The dashboard provides a 360-degree view of performance, connecting executive KPIs to service quality details and operational impacts.

---

## 2. Dashboard Objectives

This tool was built to answer three core business questions for different stakeholders:

1.  **What is our overall performance?** (For Executives)
2.  **Why are our satisfaction scores what they are?** (For Service & Ops Managers)
3.  **How do operations and demographics impact satisfaction?** (For Strategy & Marketing)

---

## 3. Dashboard Features

This dashboard is designed for deep-dive analysis through a 3-page narrative:

### 📄 Page 1: Executive Summary (The "What")
* **KPI Cards:** Tracks top-level metrics: Overall Satisfaction %, Total Passengers, and Average Arrival Delay.
* **Key Segment Analysis:** Compares satisfaction rates by:
    * `Class` (Business vs. Economy vs. Economy Plus)
    * `Customer Type` (Returning vs. First-Time)
    * `Type of Travel` (Business vs. Personal)

### 📊 Page 2: Service Quality Deep Dive (The "Why")
* **Unpivoted Data Model:** Transformed 14 separate service columns (e.g., `Seat Comfort`, `In-flight Wifi`) into a "long" data format for powerful analysis.
* **Strengths vs. Weaknesses Chart:** A sorted bar chart that instantly identifies the airline's lowest-rated services, pinpointing exact areas for capital investment.
* **Service Heatmap:** A matrix visual that breaks down every service rating by travel `Class`, revealing inequities in the passenger experience.

### ✈️ Page 3: Operations & Demographics (The "How")
* **Impact Analysis (Line Charts):** Uses **binned data** (grouping) to show the *exact* impact of `Arrival Delay` and `Departure Delay` on the overall `Satisfaction Rate`.
* **Demographic Profile:** A histogram showing the `Age` distribution of passengers, with a companion bar chart showing `Satisfaction Rate` by age group.
* **Distance Analysis:** A line chart showing how satisfaction changes based on `Flight Distance`.

### ⚙️ Interactive Controls
* **Synced Slicer Pane:** A persistent, left-hand filter pane for `Class`, `Customer Type`, `Type of Travel`, and `Age` that works across all pages.
* **Reset Button:** A one-click "Reset All Filters" button (using a **Bookmark**) that clears all slicer selections to return to the default view.

---

## 4. Key Insights & Decisions

This dashboard turns data into actionable strategy:

| Insight | Decision-Making Power |
| :--- | :--- |
| **Delays are critical:** Satisfaction drops by over 40% when an `Arrival Delay` exceeds 30 minutes. | Provides a clear, financial justification for investing in on-time performance. |
| **Service Gaps are specific:** `In-flight Wifi` and `Ease of Online Booking` are the two lowest-rated services. | Directs capital investment to the *exact* areas that will improve customer satisfaction, preventing wasteful spending. |
| **Loyalty is at risk:** `First-Time` passengers are 30% less satisfied than `Returning` passengers. | Triggers targeted marketing and service campaigns to improve the "first-time flyer" experience and reduce customer churn. |
| **Economy experience is poor:** `Seat Comfort` and `Leg Room` are rated 2.1/5 in `Economy` but 4.5/5 in `Business`. | Identifies a clear product inequity that must be addressed to protect the high-volume economy segment. |

---

## 5. Technical Details

* **Tool:** Microsoft Power BI Desktop
* **Core Concepts:**
    * **Data Modeling:** Established relationships between data tables.
    * **Power Query (M):** Used to clean data, handle 393 missing values (`Arrival Delay`), and **Unpivot** 14 service columns into a "long" format.
    * **DAX:** Written to create key measures like `[Satisfaction Rate]`.
    * **Data Visualization:** Used KPI cards, line charts, bar charts, donut charts, and a matrix (heatmap).
    * **UX/UI:** Implemented **Bookmarks** for the reset button and **Synced Slicers** for a seamless, multi-page user experience.
