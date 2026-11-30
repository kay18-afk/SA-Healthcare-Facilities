# South African Public Healthcare Access: Clinics, Hospitals & Underserved Areas

![Dashboard preview](dashboard_preview.png)

## What this project is about
Where in South Africa are people far from a hospital, and where are clinics under the most pressure?

I used a municipality-level list of health service points (`Health_Facilities.csv`) covering **233 local municipalities and health sub-districts** across all 9 provinces. I cleaned it in **Python**, stored it in **SQL Server**, and built a dashboard in **Power BI**.

## What I found
- **Most service points are clinics.** Of **30,088** health service points, **23,296 (77%)** are clinics. Only **5,969** are hospitals.
- **1 in 4 municipalities has no hospital.** **59 of 233 (25.3%)** have no hospital listed inside their borders. People there must rely on a hospital in a neighbouring municipality.
- **Some areas are stretched.** **27** municipalities have 50 or more clinics and no hospital. Another **28** have more than 15 clinics for every hospital. These areas depend heavily on hospitals elsewhere.
- **The Eastern Cape stands out.** Of the 205 local municipalities, **52 have no hospital**, and **21 of those are in the Eastern Cape** (68% of the province's 31). The Northern Cape is next, with 12 of 24 (50%).
- **The biggest gaps.** Among local municipalities with no hospital, the most clinics are in Rand West City (200), Nyandeni (199), Moretele (183), Mhlontlo (172) and Mnquma (136; Umzumbe also has 136).
- **146 municipalities (63%)** have a hospital and no more than 15 clinics per hospital. I call this "adequate hospital access".
- **Almost everything listed is government-run.** 99.4% of the listed service points are public.

| Hospital access level | Municipalities |
|---|---|
| Adequate hospital access | 146 |
| No local hospital (small area, under 50 clinics) | 32 |
| Overcrowded hospitals (more than 15 clinics per hospital) | 28 |
| No local hospital (50+ clinics) | 27 |
| **Total** | **233** |

## The dashboard
- **Four number cards:** total service points, hospital points, municipalities with no hospital, and the government-run share.
- **Clinics and hospitals by province** (bar chart).
- **Municipalities by hospital access level** (bar chart with counts).
- **A table** of the 52 local municipalities with no hospital, with the most clinics first. It shows hospitals, clinics and access level. City sub-districts are left out. A province slicer filters it.

The card shows **59** municipalities with no hospital because it counts all 233 rows. The table lists **52** because 7 of the 59 are city sub-districts, which are left out of the table.

**What the words mean**
- **Clinics:** places that give everyday care (clinics, satellite clinics, community health centres and health posts).
- **Hospitals:** places where patients can be admitted: district, regional, provincial tertiary and national central hospitals.
- **The 50 limit:** "50 or more" counts all listed service points in a municipality, not only clinics.
- **Overcrowded hospitals:** this only means more than 15 clinics for each hospital. The data does not measure how full the hospitals are.

## How I built it
```
CSV file  ->  Python (clean + classify)  ->  SQL Server  ->  Power BI dashboard
```

**Step 1: Clean the data (Python, pandas and numpy).** I gave the columns clean names, corrected spelling mistakes in some municipality names, and grouped the 14 facility types into four groups: clinics, hospitals, specialised facilities and private hospitals.

**Step 2: Classify each municipality.** I worked out clinics per hospital for each municipality and sorted all 233 into the four access levels above, using `np.select()`.

**Step 3: Load into SQL Server.** I loaded the two cleaned files (the municipal table and the provincial summary) into SQL Server as tables, next to the raw data table, so Power BI reads from a database.

**Step 4: Build the dashboard (Power BI).** The ratios are **DAX measures** (using `CALCULATE`, `DIVIDE` and `SWITCH`), so they stay correct when you filter by province.

The 15-clinics and 50-clinics limits are my own rules of thumb, not official standards.

## Things to know when reading the numbers
- **These are service points, not buildings.** The dataset counts listed service points. For example, it has 3,138 district-hospital entries and 375 national central hospital entries, which is far more than the number of actual hospital buildings in South Africa. Read the counts as a way to compare areas, not as a count of buildings.
- **"Government-run share" does not measure how many people use public care.** The file lists very few private facilities (189 private hospitals and no private clinics or GPs). So the 99.4% shows what is in the file, not what people choose.
- **28 of the 233 rows are health sub-districts inside big cities** (such as Johannesburg and Ekurhuleni), and 7 of them have no hospital. A patient there can use a hospital in the next sub-district, so those rows are left out of the rankings above.
- **No hospital in a municipality does not mean no access.** The data has no distances or travel times. A neighbouring municipality may be close.
- **It is a snapshot.** The data has one row per municipality, so it shows no trend over time.
- **Population is not included.** Large and small municipalities are compared on counts alone.

## Files
- `01_healthcare_capacity_pipeline.ipynb`: the Python notebook (cleaning, grouping and classification).
- `South African Health Care Facilities.pbix`: the Power BI dashboard.
- `dashboard_preview.png`: a picture of the dashboard.

## Data Source
A municipality-level list of South African health facilities (233 municipalities and health sub-districts across all 9 provinces, 30,088 service points), downloaded online in 2025. I no longer have the original source, so I can't name the publisher. Treat the numbers as a way to compare areas, not as official statistics.

## Tools
Python (pandas, numpy), SQL Server, Power BI (DAX).

## Author
**Keitumetse Nkwe** | Junior Data Analyst | [GitHub](https://github.com/kay18-afk)
