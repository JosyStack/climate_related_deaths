# climate_related_deaths
Climate Related Deaths

This project predicts whether a death in Uganda was climate sensitive, using the person's age and gender, the location, the date of death and that day's weather.

## Data

Each row is one death. The target is `is_climate_sensitive` (1 = climate sensitive, 0 = not). About 65% of the training rows are climate sensitive.

## Approach

1. Cleaning: no missing values or duplicates were found, and `ID` was dropped.
2. Preprocessing: the date was split into year and month, categories were one hot encoded, and the numbers were scaled.
3. Feature engineering: temperature range, age groups, an infant flag, month as a sine and cosine pair, log precipitation, and weather anomalies per location.
4. Models: Random Forest and Logistic Regression, compared with cross validation.

## Result

The Random Forest scored about 0.81 ROC AUC and about 75% accuracy, against a 65% baseline.

## Files

The main notebook is the full analysis. An HTML copy is included for easy reading.
