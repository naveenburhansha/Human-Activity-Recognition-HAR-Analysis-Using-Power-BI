# Power BI build guide — How We Move

## What you are building
A clean, chart-only report with a black background and purple/lavender accents. It uses the original UCI Human Activity Recognition with Smartphones data. No decorative photos or stock illustrations are needed.

## Project facts
- 10,299 recorded windows
- 30 volunteers
- 6 activities
- 561 engineered sensor features
- 7,352 training windows and 2,947 testing windows
- Each row represents one preprocessed 2.56-second window; adjacent windows overlap by 50%.

## Step 1 — Import the model tables
1. Extract the ZIP folder to your computer.
2. Open Power BI Desktop.
3. Home → Get data → Text/CSV.
4. Import `Data/FactActivity.csv`, then `Data/DimActivity.csv`, then `Data/DimSubject.csv`.
5. In Power Query, check IDs are Whole Number and sensor feature columns are Decimal Number. Keep activity labels and split labels as Text.
6. Select Close & Apply.

The optional `DimDatasetSplit.csv` is not required; the split field is already in FactActivity.

## Step 2 — Create relationships
In Model view, connect:
- `DimActivity[ActivityID]` (one) → `FactActivity[ActivityID]` (many)
- `DimSubject[SubjectID]` (one) → `FactActivity[SubjectID]` (many)

Set cross-filter direction to Single. Do not connect the preview summary CSVs.

## Step 3 — Add measures
Open `DAX_Measures.dax`. For each measure, copy its name and formula into Modeling → New measure. Confirm the main table is named `FactActivity`.

Format `Movement Share` and `Stationary Share` as Percentage with one decimal place.

## Step 4 — Apply black and purple theme
View → Themes → Browse for themes → choose `PowerBI_Theme.json`.
Suggested page background: `#0B0B10`; visual background: `#17131F`; accent purple: `#9B5CFF`; text: `#F4F0FA`.
Keep charts flat (no 3D), remove unnecessary borders and gridlines, and use clear chart titles.

## Step 5 — Page 1: Overview
Page name: **How We Move**
- Four Card visuals: `[Total Activity Windows]`, `[Unique Volunteers]`, `[Activities Recorded]`, `[Movement Share]`.
- Clustered bar chart: Axis `DimActivity[Activity]`; Values `[Total Activity Windows]`. Sort descending.
- Donut chart: Legend `FactActivity[ActivityGroup]`; Values `[Total Activity Windows]`.
- Stacked column chart: Axis `DimActivity[Activity]`; Legend `FactActivity[DatasetSplit]`; Values `[Total Activity Windows]`.
- Slicers: `DimActivity[Activity]`, `DimSubject[SubjectID]`, and `FactActivity[DatasetSplit]`.

Keep the page chart-focused: cards at the top, two charts in the middle, split comparison below, slicers aligned at the side or top.

## Step 6 — Page 2: Participant Patterns
- Bar chart: Axis `DimSubject[SubjectID]`; Values `[Total Activity Windows]`.
- Matrix: Rows `DimSubject[SubjectID]`; Columns `DimActivity[Activity]`; Values `[Total Activity Windows]`.
- Add an Activity slicer.
This page compares how many windows each volunteer contributed and the activity mix in those windows. Do not describe the IDs as names.

## Step 7 — Page 3: Sensor Detail (optional but recommended)
Use a few interpretable features, not all 561 at once:
- Column chart: Axis `DimActivity[Activity]`; Values Average of `FactActivity[tBodyAccMag_mean]`.
- Column chart: Axis `DimActivity[Activity]`; Values Average of `FactActivity[tBodyAccMag_std]`.
- Column chart: Axis `DimActivity[Activity]`; Values Average of `FactActivity[tBodyGyroMag_mean]`.
Add a note: “These are processed sensor-feature values, not step counts, calories, or medical measurements.”

## Human presentation script
“My project is about understanding everyday movement using smartphone sensor data. The phone was worn at the waist, and its accelerometer and gyroscope recorded movement. The dataset contains 10,299 short windows from 30 volunteers and labels six activities. I used Power BI to compare how often each activity appears, look at the training and testing groups, compare participant contributions, and explore selected sensor features. I kept the dashboard simple so the main patterns are easy to see.”

## Questions you may be asked
**What does one row mean?** One preprocessed sensor window lasting 2.56 seconds, with 50% overlap between adjacent windows.

**What are the six activities?** Walking, walking upstairs, walking downstairs, sitting, standing, and laying.

**Why 561 features?** They are statistical and frequency-domain features derived from accelerometer and gyroscope signals.

**What does Train/Test mean?** The dataset's predefined training and testing partitions. The split was made by volunteers, not by random individual windows.

**Is this an AI prediction model?** No. This Power BI project explores an already-labelled dataset. It does not train a new classifier.

**Can we infer calories, steps, age, or gender?** No. Those fields are not supplied by this dataset.

## Final check before submission
- Confirm all 10,299 rows loaded.
- Confirm 30 distinct subject IDs and six activity labels.
- Confirm there are no missing values in the feature table.
- Test all slicers.
- Save the report as `Human_Activity_Recognition.pbix`.
- Add a source note: “UCI Human Activity Recognition Using Smartphones Dataset, Version 1.0.”
