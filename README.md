# How Can a Wellness Tracker Play It Smart?

**Author:** R. Roja | **Date:** December 12, 2026[cite: 3]

## Overview
- **Business Tasks:**
  1. Identify users who consistently engaged with sleep tracking and whether it improved their sleep duration.
  2. Determine which Fitbit feature delivered the highest user benefit to guide marketing recommendations.
  3. Identify users with low physical activity so notifications can encourage them to track and improve their progress.[cite: 5]
- **Dataset:** FitBit Fitness Tracker Data (Kaggle) — covering April and May 2016 across sleep duration, step counts, distance walked, heart rate, and MET/calorie metrics.[cite: 6, 9]
- **Tools:** Google Sheets / Excel (Data Cleaning) · Google BigQuery SQL (Analysis) · Tableau (Visualizations)[cite: 8]
- **Presentation:** [View Case Study (PDF)](./Case%20study.pdf)
- **SQL Queries:** [View Analysis Queries](./Queries%20for%20Case%20Study.docx)

---

## Data Cleaning & Preparation
- Standardized inconsistent date formats (mixed `mm-dd-yyyy` and `mm/dd/yyyy`) into `dd-mm-yyyy`.
- Split combined date-time timestamps into separate columns using `LEFT()` and `RIGHT()` functions.
- Formatted time values consistently as `hh:mm:ss` for hourly and interval-based SQL analysis.[cite: 7]

---

## Key Findings
1. **Sleep Tracking Improved Routines (40% of Users):** Comparing April and May 2016, **10 out of 25 users (40%)** increased and consistently maintained their average sleep duration.[cite: 9, 17]
2. **Steps Strongly Drive Calories Burned:** Across **35 users** in April and May 2016, increasing average step counts corresponded to higher average calories burned for **99% of users**.[cite: 9, 17]
3. **Sedentary Time vs. Sleep Duration:** Users with higher average sedentary time tended to log lower average sleep duration compared to less sedentary users.[cite: 9, 14]
4. **Time-of-Day Calorie Trends:** Segmented hourly calories burned across **Morning, Afternoon, Evening, and Night** to pinpoint low-activity windows for each user.[cite: 12]
5. **Heart Rate Change Monitoring (5-Minute Windows):** Comparing a low-activity user and a highly active user on their maximum average heartbeat date revealed sharp 5-minute bpm fluctuations (for the highly active user: **Peak Gain of +21.84 bpm** at Window 116 and **Max Drop of -30.38 bpm** at Window 135).[cite: 10, 15, 16]

---

## Visualizations
*(Add your exported Tableau PNG files inside a `visuals/` folder and match the filenames below)*
- ![Average Sleep Duration April vs May 2016](./sleeptracking(may_and_april).png
)
-![Average Calories Burned by time category in may and april](./caloriesburntINtimecategory.png)
- ![Average Calories Burned by Steps Taken in may](./caloriesburntbysteps(may).png)
- ![Average Calories Burned by Steps Taken in april](./caloriesburntbysteps(april).png)
- ![Sedentary Time vs Sleep Duration](./sedentaryminutes_vs_totalminutesasleep(april).png)
- ![Sedentary Time vs Sleep Duration](./sedentaryminutes_vs_totalminutesasleep(may).png)
-![Heart Rate Change in 5-Minute Windows](./Heart%20Rate%20Change.png)


---

## Recommendations
1. **Promote Sleep Tracking in Marketing:** Highlight sleep consistency features, as **40%** of tracked users improved their sleep routines over two months.
2. **Targeted Workout Suggestions:** Send personalized prompts encouraging intense workouts during each user's lowest calorie-burning time category (**Morning, Afternoon, Evening, or Night**).
3. **Abnormal Heart Rate Alerts:** Introduce an alert feature that checks for sudden spikes or drops in heart rate within **5-minute intervals** and prompts users to confirm whether they are resting or exercising.[cite: 10, 17]
