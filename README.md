# Air Quality Data Analysis Across Six Indian Cities (2016–2023)

## Project Overview

This project explores historical Air Quality Index (AQI) records across six major Indian cities: Delhi, Mumbai, Bengaluru, Chennai, Hyderabad, and Kolkata.

Using Python and exploratory data analysis, the project investigates city-wise AQI variations, monthly and seasonal trends, prominent pollutant labels, AQI category distributions, and unusual AQI observations.

The objective is to identify meaningful patterns in historical air-quality records and communicate the findings through statistical analysis and data visualisation.

## Research Questions

1. How does AQI vary across the six selected cities?
2. What monthly and seasonal patterns can be observed?
3. How did average AQI change between 2019 and 2020?
4. Which prominent pollutant labels occur most frequently?
5. How are AQI categories distributed across cities?
6. Which observations are identified as potential statistical outliers?

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset originates from daily AQI bulletins published by the Central Pollution Control Board (CPCB) and compiled by UrbanEmissions.

**Dataset source:** [UrbanEmissions – AQI Bulletins](https://github.com/urbanemissionsinfo/AQI_bulletins)

**Original data source:** [CPCB Daily AQI Bulletins](https://cpcb.nic.in/AQI_Bulletin.php)

The original dataset includes:

- Date
- City
- Number of monitoring stations
- Air quality category
- AQI value
- Prominent pollutant label

This project focuses on six selected cities and the period from 1 January 2016 to 31 December 2023.

The dataset is not redistributed in this repository. Refer to the original source for the data and its applicable licence.

## Project Workflow

### 1. Data Inspection and Cleaning

- Inspected dataset dimensions, data types, and missing values.
- Converted date values into datetime format.
- Standardised AQI category labels.
- Extracted numeric values from monitoring-station entries while preserving the original column.
- Investigated repeated city-date records.
- Retained original records and documented cleaning assumptions.

### 2. Exploratory Data Analysis

The analysis includes:

- City-wise AQI statistical summaries.
- Monthly AQI trends from 2016 to 2023.
- Seasonal AQI comparisons.
- Annual average AQI comparison between 2019 and 2020.
- Prominent pollutant-label frequency analysis.
- AQI category distribution across cities.
- Statistical outlier detection using the Interquartile Range method.

### 3. Statistical Analysis

The Interquartile Range (IQR) method was used to identify potential high AQI outliers.

Two approaches were explored:

- A common IQR threshold calculated using the combined six-city dataset.
- City-specific IQR thresholds calculated separately for each city.

These methods help identify unusually high observations relative to different reference distributions.

## Key Findings

- Delhi recorded the highest average AQI (216.13), while Bengaluru recorded the lowest (75.81).
- All six cities recorded their highest average seasonal AQI during winter and lowest during the monsoon season.
- All six cities recorded lower average AQI values in 2020 than in 2019.
- PM10 and PM2.5-related labels dominated the most frequently reported prominent pollutant categories.
- Bengaluru and Chennai had the highest proportions of Good and Satisfactory AQI records, at 81.61% and 75.63%, respectively.
- Delhi had the highest proportion of Poor, Very Poor, and Severe records combined, at 51.99%.
- The common IQR method identified 1,161 potential high outliers, while city-specific thresholds identified 284.

## Visualisations
![Average AQI by City](reports/figures/average_aqi_by_city.png)

The project includes the following visualisations:

1. Average AQI by City
2. Monthly AQI Trends
3. Seasonal AQI Comparison
4. AQI Change Between 2019 and 2020
5. Top 10 Prominent Pollutant Labels
6. AQI Category Distribution Across Cities

All generated figures are stored in `reports/figures/`.

## Project Structure

```text
air-quality-data-analysis/
│
├── data/
│   └── raw/
│
├── notebooks/
│   └── air_quality_analysis.ipynb
│
├── reports/
│   ├── figures/
│   └── city_specific_outlier_summary.csv
│
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the project directory

```bash
cd air-quality-data-analysis
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Add the dataset

Download the original CSV from the UrbanEmissions dataset repository and place it inside:

```text
data/raw/
```

Use the filename expected by the notebook: `AllIndiaBulletins_master.csv`.

### 7. Open the notebook

```bash
jupyter notebook
```

Open `notebooks/air_quality_analysis.ipynb` and run the cells.

## Limitations

- The analysis covers six selected cities rather than all Indian cities.
- Reporting coverage and monitoring-station counts vary across cities.
- Prominent pollutant labels do not provide individual pollutant concentration measurements.
- The analysis does not establish causal relationships between AQI changes and external events.
- Statistical outliers are not necessarily erroneous measurements.
- Seasonal groupings use fixed calendar-month definitions.
- Findings apply to the historical period analysed and do not describe current AQI conditions.

## Acknowledgements

Data source: Central Pollution Control Board (CPCB).

Dataset compilation and documentation: UrbanEmissions.

This project is an independent educational analysis of the published AQI dataset.

## Author
ADITI SREE
1st Year B.Tech — Computer Science and Engineering (Artificial Intelligence & Machine Learning)

SRM Institute of Science and Technology, Kattankulathur

This project was developed as part of my learning journey in Python programming, data analysis, statistical interpretation, and data visualisation.
