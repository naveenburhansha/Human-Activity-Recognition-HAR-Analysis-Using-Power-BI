# Human Activity Recognition — Power BI project

## What is included
- `HAR_ActivityData.csv`: 10,299 activity windows with activity labels, volunteer IDs, train/test split, and 22 readable sensor features.
- `Activity_Summary.csv`: counts and percentage share for each of the six activities.
- `Subject_Summary.csv`: number of recorded windows per volunteer.
- `Midnight_Purple_Theme.json`: black and purple Power BI theme.
- `DAX_Measures.txt`: ready-to-enter measures.
- `Dashboard_Preview.png`: chart-only layout reference.

## Build the report (quick path)
1. Open Power BI Desktop.
2. Home → Get data → Text/CSV → select `HAR_ActivityData.csv` → Load.
3. View → Themes → Browse for themes → select `Midnight_Purple_Theme.json`.
4. Create the measures in `DAX_Measures.txt` (Modeling → New measure).
5. Build the visuals using the layout in `Dashboard_Preview.png`:
   - KPI cards: Total Windows, Volunteers, Activities Recorded.
   - Clustered bar chart: Activity on Y-axis, Total Windows on X-axis.
   - Donut chart: Activity and Total Windows (optional; keep chart labels clear).
   - Column chart: SubjectID and Total Windows.
   - Slicers: Activity and DatasetSplit.
6. Use a black page background (#0B0B10), dark visual backgrounds (#15121D), purple accents (#9B5CFF), and white text. Keep gridlines subtle and remove decorative images.

## How to explain the project
"This report explores activity patterns recorded by smartphone sensors. Each row represents one short sensor window, not one person or one full day. The six labels show the activity performed during that window. I used the sensor features to compare movement intensity and variation across activities."

## Important interpretation note
The data has 10,299 windows from 30 volunteers. A window is 2.56 seconds of sensor readings. The dataset was originally split into training and testing groups; the `DatasetSplit` column preserves that information. This is an exploratory Power BI dashboard, not a new machine-learning classifier.
