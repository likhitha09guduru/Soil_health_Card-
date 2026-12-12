# Soil Organic Carbon and Nutrient Status Analysis: Soil Health Card Data (Telangana)

**Tech stack:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, MS Excel

This project cleans and analyses **real** village-level soil test data from the Government of India's Soil Health Card (SHC) scheme for Telangana. It focuses on **soil organic carbon (SOC) status** and covers all 12 soil parameters in the data. It ends with an Excel tracker for monitoring field sampling in the 200 worst-affected villages.

## Data

- **Source:** *Soil Nutrient Analysis*, Soil Health Card data, Ministry of Agriculture and Farmers Welfare, Government of India, published on the India Data Portal.
- **Dataset page:** https://ckandev.indiadataportal.com/dataset/soil-health-card
- **Original portal:** https://soilhealth.dac.gov.in/nutrient-dashboard
- **License:** Open Data Commons Attribution License
- **Full file:** about 1.2 GB and 10,853,209 rows for all of India. It is **not** in this repo.
- **Included extract:** `data/soil_health_card_telangana.csv.gz` holds the 17,342 Telangana rows taken from the full file by the notebook's chunked loader. The notebook runs on this extract when the full file is absent.
- **Structure:** long format, with one row per village, year, nutrient and rating (Low / Medium / High, or classes such as Sufficient / Deficient and Acidic / Neutral / Alkaline). `value` is the number of test results in that rating. The data holds **ratings, not measured values**.

## What the notebook does

`Soil_Health_Card_Nutrient_Status_Analysis.ipynb`

The notebook follows a simple step-by-step EDA flow, with an **Observations** note after each step:

1. **Import libraries:** pandas, NumPy, Matplotlib, Seaborn.
2. **Load the data in chunks:** reads the 1.2 GB file 500,000 rows at a time and keeps only Telangana, giving 17,342 rows. It saves the Telangana extract so the analysis can be re-run without the full file.
3. **Understand the data:** `head`, `shape`, `info`, `describe`, unique values, the rating scale each parameter uses, and a check showing that `value` holds counts, not percentages.
4. **Data cleaning:** missing values, standardised place names, nutrient names mapped to short names (OC, N, P, K, S, Zn, B, Fe, Cu, Mn, pH, EC), duplicates removed, values validated, and every step logged to `cleaning_log.csv`.
5. **Feature engineering:** counts turned into the percentage of results in each rating for every village.
6. **EDA:** status of all 12 parameters with Nutrient Index Values; organic carbon by district and by block; hotspot villages; correlation between nutrients; pH and salinity; change over time.
7. **Save outputs:** the CSV files and figures listed below.
8. **Conclusion and limitations.**

**Nutrient Index Value** = (1 × Low% + 2 × Medium% + 3 × High%) / 100. Below 1.67 is low fertility, 1.67–2.33 medium, above 2.33 high. It applies only to parameters rated Low / Medium / High (OC, N, P, K). The micronutrients, pH and EC use other rating classes, so their index is left blank.

## Key findings (2024-25)

- **17,342** Telangana rows were loaded from the 10,853,209-row national file. All 17,342 were usable after cleaning: there were no duplicates, negatives or blanks.
- Organic carbon results exist for **598 of 598** villages, across 32 districts.
- **57.5%** of the 138,974 organic carbon results across Telangana are rated Low (Nutrient Index 1.57, low fertility).
- **Jangoan** has the highest Low share at **95.0%** (8 villages, 4,732 results). **Karimnagar** has the lowest at **13.3%**.
- **315 villages (52.7%)** are hotspots, with at least half of their organic carbon results rated Low.
- Across the other parameters, nitrogen is the most widespread problem (81.0% Low). Phosphorus is mostly High (88.2%). Among micronutrients, Fe (49.7%) and Zn (44.8%) are most often Deficient. 93.6% of pH results are Neutral and 98.3% of EC results are Non Saline.
- Villages with more Low organic carbon also tend to have more Low nitrogen (correlation 0.27), which is a weak link.

## Excel tracker

`Soil_OC_Hotspot_Tracker.xlsx` is a monitoring workbook for the **200 hotspot villages with the highest Low organic carbon share**:

| Sheet | Contents | Excel features |
|---|---|---|
| `Hotspot_Tracker` | One row per village: Low_OC_%, results, priority, sampling status, sample date, field officer, days since sampling, district context | Data validation (status dropdown, date range), conditional formatting (colour scale, priority and overdue highlights), VLOOKUP, MATCH, IF |
| `Summary` | Hotspot counts by priority and sampling status, results-weighted Low share, overdue samples, editable priority thresholds | COUNTIFS, SUMIFS, SUMPRODUCT, AVERAGE |
| `District_Summary` | SOC status for each district, plus the number of hotspots, results and sampling progress in each | COUNTIFS, SUMIFS, SUMPRODUCT, conditional formatting |
| `Village_Lookup` | Type a village code or pick a district to pull its details | INDEX/MATCH, VLOOKUP, dropdown list |
| `Nutrient_Status` | State-wide rating shares for all 12 parameters | |

Yellow cells are inputs (sampling status, dates, field officer, thresholds). Everything else is a formula or data copied from the notebook outputs.

## How to run

1. `pip install -r requirements.txt`
2. Open `Soil_Health_Card_Nutrient_Status_Analysis.ipynb` and choose **Run All**. It runs on the included Telangana extract.
3. To run it on the full national file, download the CSV from the dataset page, save it next to the notebook as `soil_health_card.csv`, and run all cells. The notebook will read it in chunks.

## Outputs

| File | Content |
|---|---|
| `oc_status_by_district.csv` | Share of Low / Medium / High organic carbon and Nutrient Index per district |
| `oc_status_by_block_worst_district.csv` | Same, by block, for the district with the highest Low share |
| `hotspot_villages_low_oc.csv` | Top 200 villages with at least 50% Low organic carbon results |
| `nutrient_status.csv` | Rating shares and Nutrient Index for all 12 parameters |
| `oc_trend_by_year.csv` | Organic carbon ratings by year (one year in the current data) |
| `cleaning_log.csv` | Every cleaning step and how many rows it affected |
| `figures/` | Charts: nutrient status, SOC by district, village Low-share histogram, correlation heatmap |
| `Soil_OC_Hotspot_Tracker.xlsx` | Excel tracker and summary workbook |

## Limitations

- **Ratings, not measurements.** Organic carbon percentages and carbon stock (t/ha) cannot be calculated from this data.
- **Lab cut-offs.** Ratings depend on the cut-offs used by the testing labs; this project does not recompute them.
- **Many labs.** District differences can reflect testing practice as well as real soil differences.
- **Untested villages are absent, not Low.** Coverage is reported in the notebook.
- **Small districts.** Some districts have few villages; for example, Jangoan's 95.0% comes from 8 villages, so its share is less certain.
- **One year.** The data holds only 2024-25, so no trend over time can be shown.
- **Correlation is not cause.**
