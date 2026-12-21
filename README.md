# Human Activity Recognition — Power BI project

## Project purpose
Explore six labelled human activities using smartphone accelerometer and gyroscope features. The report is descriptive: it visualizes the provided labels and processed measurements; it does not train a new machine-learning model.

## Verified dataset facts
- 10,299 sensor windows
- 30 volunteers
- 6 activities
- 561 engineered sensor features in the complete fact table
- 7,352 training windows and 2,947 testing windows
- No missing values in the complete feature table
- Each row represents a preprocessed 2.56-second window with 50% overlap.

## Recommended files
- `Data/FactActivity.csv` — main 10,299-row table with all 561 features.
- `Data/DimActivity.csv` — activity labels and report-friendly grouping.
- `Data/DimSubject.csv` — volunteer IDs.
- `Data/DimDatasetSplit.csv` — optional Train/Test lookup.
- `Data/FeatureCatalog.csv` — original feature names, Power BI-safe names and descriptions.
- `PowerBI_Theme.json` — black and purple report theme.
- `DAX_Measures.dax` — measures to paste into Power BI.
- `Report_Build_Guide.md` — build steps, page layouts, presentation script and viva questions.
- `Dashboard_Preview.png` — chart-only design reference.
- `HAR_Project_Companion.xlsx` — workbook for reviewing project summaries and feature catalogue.
- `References/` — source dataset documentation.

## Important interpretation notes
1. Movement groups Walking, Walking Upstairs and Walking Downstairs. Stationary groups Sitting, Standing and Laying. This grouping is for report readability, not a separate original label.
2. Train/Test are the original dataset partitions.
3. The 561 columns are engineered statistical/signal features, not raw sensor readings.
4. The dataset does not provide participant names, age, gender, calories, step counts or timestamps.
5. Sensor features should not be presented as medical measurements.

## Data source
UCI Human Activity Recognition Using Smartphones Dataset, Version 1.0. The original README, feature information, feature list and activity labels are included in `References/`.
