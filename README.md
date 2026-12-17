# Aviation Accident Analysis
 By: **Jamila Adi** , Moringa School Data Science(Summative Lab:Jet Airline Safety)

## Business Problem
The client, an airline or aircraft insurance company, wants to identify aircraft makes and models that have **lower rates of total destruction** and **fatal or serious passenger injuries **in the event of an accident.

The aim is to use historical aviation accident data to compare aircraft safety outcomes, provide separate recommendations **for small and large aircraft,** and identify other factors that may influence accident severity.

The analysis focuses on **professionally built aircraft** with **accident records from 1983 onwards**, assuming a maximum aircraft lifetime of **40 years**. Sufficient accident records will be considered to ensure that the comparisons and recommendations are reliable.

## Data
NTSB aviation accident data, 1948–2023 ([data/AviationData.csv](data/AviationData.csv)): 88,889 rows, 31 columns

## Data Cleaning
**Notebook:** [`Aviation_Accidents_Cleaning.ipynb`](Aviation_Accidents_Cleaning.ipynb)

| Stage | Action Taken | Remaining Records |
|:---|:---:|:---:| 
| **Load**  | Loaded the raw CSV dataset using `encoding="latin-1"` | 88,889 | 
|**Date Filter** | Filtered records to keep only incidents from 1983 onward | 85289 |
|**Category Filter** | Retained only verified airplanes (`Aircraft.Category`) | 22901 |
|**Build Type Filter** | Excluded amateur-built aircraft to focus on commercial/professional builds | 19937 |

The clean data is saved in `data/cleaned_aviation.csv`(16539 rows, 30 columns)

## Data Analysis
**Notebook:** [`Aviation_Accidents_Data_Analysis.ipynb`](Aviation_Accidents_Data_Analysis.ipynb)
- **Small vs large:** for each plane type I took the largest number of people ever recorded on board.
  20 or more = **large**, 1–19 = **small**.
- Used `groupby` to get the **mean injury proportion** and the **destruction rate** for each make and model.
- Only compared groups with **at least 10 accidents**, so results are not just luck.

### Large airplane models
The visualization compares mean injury fraction and distribution of injury fractions for larger planes.

![Large models](images/L_Injury_Fraction.png)

### Small airplane models
The visualization compares mean injury fraction and distribution of injury fractions for smaller planes.

![Small models](images/S_Injury_Fraction.png)

### Rate of aircraft destruction for both small and large aircraft by make

The visualization below evaluates destruction for both small and large aircraft by makes.

![Destruction Fractions](images/Destruction_Fraction.png)

### Factor 1:Weather Condition
The analysis examined how weather conditions relate to aircraft destruction and fatal/serious injury fractions. Two weather conditions, IMC and VMC, were compared using summary statistics and bar charts.

![Weather Condition](images/Weather.png)

### Factor 2:Number of Engines
The analysis examined how the number of engines relates to aircraft destruction and fatal/serious injury fractions.

![Number of Engines](images/Number_of_Engines.png)

## Recommendations
- Small and large aircraft: The client should assess small and large aircraft separately because their accident outcomes may differ. Recommendations should focus on models with enough accident records to support reliable comparisons.

- Weather conditions: Accidents under Instrument Meteorological Conditions (IMC) had higher destruction and injury fractions than those under Visual Meteorological Conditions (VMC). This suggests the importance of improving weather-related flight planning, pilot preparedness and safety procedures.

- Number of engines: Aircraft with different numbers of engines showed different accident outcomes. Aircraft with three and four engines had very few accident records (**15** and **28** respectively), compared with one-engine aircraft **13,130**.

##  Limitations
The analysis has several limitations:

- Missing data: Some accident records had missing information on aircraft damage and passenger injuries. This reduced the number of records available for some calculations.

- Sample sizes: Some aircraft makes and models had very few accident records. Their calculated safety measures may therefore be less reliable.

- Aircraft size classification: The dataset did not provide actual seating capacity. Maximum recorded number of people involved in accidents was used as a proxy to classify aircraft as small or large.

- Accident data only: The dataset contains accident records but does not provide the total number of flights or flight hours for each aircraft. Therefore, the analysis cannot determine the actual accident rate of each aircraft.


## Repository Structure
```text

├── Aviation_Accidents_Cleaning.ipynb        # Data loading, inspection, and cleaning
├── Aviation_Accidents_Data_Analysis.ipynb   # Exploratory analysis, charts, and recommendations
├── data/
│   ├── AviationData.csv                     # Original NTSB dataset
│   ├── USState_Codes.csv                    # State code lookup table
│   └── aviation_cleaned.csv                 # Processed dataset used for analysis
├── images/                                  # Charts referenced in this README
└── README.md

```





