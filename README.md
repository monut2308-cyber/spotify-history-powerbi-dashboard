# Spotify History Power BI Dashboard

An interactive 2-page Power BI dashboard built on the **Maven Analytics Spotify History** dataset to uncover listening patterns, artist preferences, and skip behavior.

## Dashboard Preview

### Page 1: Executive Listening Overview
![Page 1](page1.png)

### Page 2: Skip & Platform Behavior Deep Dive
![Page 2](page2.png)

## Data Cleaning & Modeling Decisions
* **Noise Filtering:** Removed plays shorter than `[5 seconds]` to exclude accidental skips and align with Python EDA.
* **Date Table:** Created a dedicated `DateTable` using `CALENDARAUTO()` and linked it (`1:*`) to the main table for clean time-based analysis.
* **Custom Sorting:** Sorted `Day Name` and `Month Name` using numeric columns so charts display in calendar order.

## Key DAX Measures
* **Total Listening Time / Plays:** `[Apna short formula logic yahan 1 line mein likho]`
* **Skip Rate %:** `[Safe division ka logic]`
* **Avg Daily Listening:** `DIVIDE([Total listening time], DISTINCTCOUNT(DateTable[Date]))` (used to fairly compare Weekday vs Weekend listening per day).

## Key Insights
1. **Top Artist & Listening Trend:** `[Kaunse artist sabse upar hain aur kis saal/time par peak listening thi?]`
2. **Weekday vs Weekend (Per-Day):** `[Avg daily seconds/minutes mein kya difference nikla?]`
3. **Shuffle vs Skip Rate:** `[Shuffle On vs Off par skip rate kitna badla?]`

## Tools Used
* Power BI Desktop (Power Query, Data Modeling, DAX)
* Python (for companion EDA cross-verification)
