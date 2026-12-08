# Forecasting Daily Motor Vehicle Collisions in New York City

ADS-506 Applied Time Series Analysis — Final Team Project
University of San Diego, M.S. in Applied Data Science

**Team:** Dana Neuman, Imelda Mendoza, Samuel Scott

**Dashboard:** https://pqqjw7-imelda-mendoza.shinyapps.io/nyc-collision-forecasting/

---

## Dataset

**NYC Motor Vehicle Collisions – Crashes** (2012–present)
Daily police-reported collision records
Official source: [NYC Open Data](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95/about_data)

## Project Overview

This project examines historical motor vehicle collision patterns in New York City (NYC) using exploratory data analysis, statistical modeling, and time-series forecasting.

The primary objective is to identify trends and recurring seasonal patterns in daily motor vehicle collisions and evaluate the ability of different statistical forecasting models to predict future collision frequency.

The project uses NYC Motor Vehicle Collision records obtained through NYC Open Data and made available by the New York Police Department (NYPD).

The analysis focuses on daily collision counts from January 1, 2021, through December 31, 2025.

A chronological training and testing approach is used:

- **Training period:** January 1, 2021 – December 31, 2024
- **Testing period:** January 1, 2025 – December 31, 2025

The training dataset is used to develop and estimate the forecasting models. The 2025 observations are held out to evaluate how accurately each model predicts previously unseen collision counts.

The ultimate goal is to identify a reliable and interpretable forecasting approach that could support transportation planning, traffic safety initiatives, and resource allocation.

## Research Problem and Motivation

Motor vehicle collisions are an important public safety concern in New York City. They affect drivers, pedestrians, cyclists, and other road users.

Understanding when collisions occur and how their frequency changes over time can provide useful information for transportation agencies, city planners, public safety stakeholders, and automobile insurers.

However, collision frequency is not constant. Daily collision counts may vary according to:

- Day of the week
- Long-term changes in collision frequency
- Annual seasonal patterns
- Changes in travel behavior and traffic conditions

This project investigates whether historical collision patterns can be used to predict future daily collision frequency.

### Research Questions

1. What long-term patterns and trends are present in NYC daily motor vehicle collision data?
2. Do collision counts vary systematically across days of the week?
3. Which forecasting methods provide the most accurate predictions of daily collision frequency?
4. Does incorporating calendar information and seasonal variables improve forecasting performance?
5. How can the findings support transportation planning and public safety decisions?

### Project Objectives

- Examine historical daily motor vehicle collision patterns.
- Assess data quality and prepare a consistent daily time series.
- Identify weekly and annual seasonal patterns.
- Develop and compare six forecasting specifications.
- Evaluate forecasting performance using out-of-sample testing.
- Identify the strongest-performing forecasting model.
- Examine injury distributions across different road-user groups.
- Communicate findings and limitations to relevant stakeholders.

## Dataset Description

- **Source:** NYC Open Data – Motor Vehicle Collisions (Crashes)
- **Data provider:** New York City Police Department (NYPD)
- **Website:** https://opendata.cityofnewyork.us/

The original dataset contains police-reported motor vehicle collision records, including information about collision dates, locations, contributing factors, and injuries.

For this project, individual collision records are aggregated into daily collision counts. Each observation represents the total number of reported motor vehicle collisions recorded in New York City on a particular calendar day.

### Analysis Period

| Dataset | Date Range | Observations |
|---|---|---|
| Training | January 2021 – December 2024 | 1,461 |
| Testing | January 2025 – December 2025 | 365 |
| Total | January 2021 – December 2025 | 1,826 |

The training period includes the 2024 leap year.

Descriptive context (the historical collision plots and the road-user injury analysis) uses the longer record from July 1, 2012 through December 31, 2025. The 2020 COVID-era reduction in collisions is examined as historical context and is not included in model training. Average daily collisions were about 596 in 2012-2019, 309 in 2020, 275 in 2021-2024, and 234 in 2025.

## Data Preparation and Quality Checks

The preprocessing workflow includes:

- Importing only the needed columns from the original NYC motor vehicle collision records.
- Converting collision dates into a consistent date format.
- Aggregating individual collision records into daily collision counts.
- Checking for missing values, missing calendar dates, and duplicate dates.
- Restricting the analysis to January 2021 through December 2025.
- Creating separate training and testing datasets.

The daily series has no missing dates or duplicate dates, so no days needed to be filled in.

## Repository Structure

```text
nyc-daily-crash-forecast/
├── R/
│   ├── 00_download_raw.R
│   ├── 01_preprocessing.Rmd
│   ├── 02_eda.Rmd
│   ├── 03_arima.qmd
│   ├── 03_ets.qmd
│   └── 03_tslm.qmd
├── data/
│   ├── raw/                  (created by 00_download_raw.R; not stored on GitHub)
│   └── nyc_daily_crashes.csv
├── figures/                  (created when the files are run; not stored on GitHub)
├── project.Rproj
├── README.md
├── LICENSE
└── .gitignore
```

### File Descriptions

| File | Purpose |
|---|---|
| `R/00_download_raw.R` | Downloads the original NYC motor vehicle collision dataset. |
| `R/01_preprocessing.Rmd` | Aggregates collision records by day, checks for gaps, and saves the modeling dataset (first section). |
| `R/02_eda.Rmd` | Performs exploratory data analysis and creates Figures 1–5 and Tables 1–3 of the report. |
| `R/03_arima.qmd` | Checks stationarity and develops the automatic ARIMA model. |
| `R/03_ets.qmd` | Develops and evaluates Exponential Smoothing models. |
| `R/03_tslm.qmd` | Develops the Trend-Only, Trend-Weekly, and Full TSLM and ARIMAX models, and compares all models (Section 10). |

## Exploratory Data Analysis

Exploratory data analysis examines the distribution, trends, and recurring patterns in daily collision frequency.

The analysis includes:

- Daily collision time-series visualization.
- Descriptive statistics.
- Average collision counts by weekday.
- Weekday versus weekend comparisons.
- Monthly patterns by year.
- Injury analysis by road-user category.

### Weekly Collision Patterns

The exploratory analysis identified differences in average daily collision counts across the seven days of the week.

Friday recorded the highest average daily collision frequency, at approximately 300 collisions, while Sunday recorded the lowest average, at approximately 254 collisions.

The weekday-versus-weekend comparison also indicated higher average daily collision counts on weekdays than on weekends.

These findings suggest that calendar effects provide meaningful explanatory information for forecasting daily collision frequency.

However, the analysis identifies associations rather than proving that commuting or any single activity causes the differences.

## Stakeholder Relevance

The findings may be relevant to:

- NYC transportation agencies.
- Traffic safety planners.
- Public safety organizations.
- Insurance organizations.
- Urban planning researchers.

Forecasts could help stakeholders anticipate periods of relatively higher collision activity and consider how resources might be allocated.

However, collision forecasts should be treated as planning information rather than exact predictions of future incidents.

## Forecasting Methodology

Six forecasting specifications were evaluated using the same chronological training and testing design.

The models were estimated using observations from 2021 through 2024 and evaluated against actual collision counts from 2025.

### Models Evaluated

| Model | Description |
|---|---|
| Seasonal Naïve | Uses the previous week's collision count as the forecast. |
| ETS Additive | Models level, trend, and additive seasonal components. |
| ETS Automatic | Automatically selects an appropriate exponential smoothing specification. |
| ARIMA Automatic | Models temporal dependence through autoregressive and moving-average components. |
| ARIMAX | Extends ARIMA by incorporating trend, weekday indicators, and annual Fourier terms. |
| TSLM Full | Uses a linear trend, weekday indicators, and annual Fourier terms. |

### TSLM Specifications

Three TSLM specifications were also examined:

- **Trend-Only:** Incorporates a linear time trend.
- **Trend-Weekly:** Incorporates a linear trend and weekday indicators.
- **Full TSLM:** Incorporates a linear trend, weekday indicators, and annual Fourier terms.

This allows the analysis to investigate whether additional calendar information improves forecasting performance.

### Forecast Evaluation Metrics

| Metric | Interpretation |
|---|---|
| RMSE | Measures the magnitude of forecasting errors, with larger errors receiving greater weight. |
| MAE | Measures the average absolute difference between predicted and actual collision counts. |
| MAPE | Measures average absolute percentage forecasting error. |
| MASE | Compares forecasting errors against a naïve training benchmark. |
| ACF1 | Measures first-order autocorrelation in forecast errors. |

Lower RMSE, MAE, MAPE, and MASE values generally indicate better forecasting performance. RMSE is the primary metric.

ACF1 provides additional information about remaining temporal dependence and is not a direct measure of forecast accuracy.

The 2025 testing dataset is not used to estimate the models.

## Key Findings

### 1. Weekly Collision Patterns

Friday recorded the highest average daily collision count (about 300 per day), while Sunday recorded the lowest (about 254 per day). Friday averaged about 46 more collisions than Sunday, roughly 18% higher.

This indicates that collision frequency varies across the weekly calendar.

### 2. Weekday Versus Weekend Differences

Weekdays recorded approximately 280 daily collisions, compared with approximately 264 on weekends.

This represents approximately 6% higher average collision frequency on weekdays.

These findings may be relevant to transportation planning, although additional traffic exposure data would be required to investigate the underlying causes.

### 3. Forecasting Model Performance

All models were estimated on the 2021-2024 training data and evaluated on the 2025 testing year. MASE uses one seven-day seasonal naive scaling factor (30.54) from the training data for every model.

| Model | RMSE | MAE | MAPE | MASE | RMSE reduction vs fixed benchmark | RMSE reduction vs rolling benchmark |
|---|---|---|---|---|---|---|
| Full TSLM | 25.99 | 20.25 | 8.74% | 0.663 | 44.2% | 23.1% |
| ARIMAX | 26.23 | 20.25 | 8.98% | 0.663 | 43.7% | 22.4% |
| ETS Additive | 27.66 | 22.01 | 9.62% | 0.721 | 40.6% | 18.2% |
| ETS Automatic | 28.52 | 22.87 | 9.91% | 0.749 | 38.7% | 15.6% |
| TSLM Trend-Weekly | 29.38 | 23.00 | 10.35% | 0.753 | 36.9% | 13.1% |
| ARIMA Automatic | 29.81 | 23.89 | 10.53% | 0.782 | 36.0% | 11.8% |
| TSLM Trend-Only | 31.35 | 24.96 | 11.21% | 0.817 | 32.7% | 7.2% |
| Seasonal Naïve (fixed benchmark) | 46.56 | 35.46 | 14.94% | 1.161 | - | - |

Full TSLM produced the lowest RMSE and MAPE. ARIMAX was extremely close, so the two models should be regarded as comparable rather than one being superior. All models improved on the fixed seasonal naive benchmark.

Two seasonal naive benchmarks are reported. The fixed-origin benchmark (RMSE 46.56) repeats the last observed training week (December 25-31, 2024) across all of 2025, like every other model forecasting up to 365 days ahead from one origin. The rolling one-week-ahead benchmark (RMSE 33.80) forecasts each day from the same weekday one week earlier using actual data as it arrives, so it is a more demanding reference. Against it, Full TSLM's improvement is 23.1% rather than 44.2%.

Prediction intervals from Full TSLM and ARIMAX were reasonably calibrated in 2025: the 80% intervals contained about 88% of days and the 95% intervals about 97%. Intervals from the ETS, ARIMA, and Seasonal Naive models were two to six times wider.

Residual autocorrelation remains in the Full TSLM (lag 1 ACF of about 0.35) and in the ARIMA-family models; Ljung-Box tests at 14 lags reject independence for both automatic ARIMA and the ARIMAX in the table (p = .006 after adjustment). The Full TSLM residuals are stationary (KPSS p > .10) and close to normal, which supports its prediction intervals.

All rankings rest on a single test year.

### 4. Road-User Injury Analysis

The injury analysis identified differences in the distribution of reported injuries among road-user categories.

- Motor vehicle occupants: 525,141 injuries.
- Pedestrians: 133,942 injuries.
- Cyclists: 64,606 injuries.

These totals cover July 2012 through December 2025 (about 72.6%, 18.5%, and 8.9% of the three categories). Average daily collisions fell about 61% between 2012-2019 and 2025, but average daily injuries fell only about 13%, so injuries per 100 collisions rose from about 26 to about 58. Changes in reporting may explain part of this shift, so it does not by itself show that collisions became more severe.

This demonstrates that collision frequency and injury outcomes provide different perspectives on traffic safety.

### 5. An Important Research Insight

A more complex forecasting model does not automatically produce better predictions.

In the 2025 testing period, the models that used weekday and annual seasonal information outperformed the seasonal naive benchmark and the automatically selected ARIMA and ETS models. The more complex ARIMAX model did not improve on the simpler Full TSLM.

This finding highlights the importance of evaluating models using previously unseen observations rather than relying exclusively on model fit or complexity.

## Stakeholder Implications

The project provides information that may be useful to transportation and public safety stakeholders.

Potential applications include:

- Identifying recurring periods of higher collision frequency, such as Fridays compared with Sundays.
- Communicating forecast uncertainty with prediction intervals instead of a single number.
- Supporting transportation safety planning.
- Informing discussions about traffic monitoring resources.
- Giving automobile insurers an early read on claim volume.
- Providing a baseline for future collision forecasting research.
- Identifying opportunities to incorporate additional environmental and transportation variables.

The findings should not be interpreted as proof that a particular day or season causes collisions.

They provide historical evidence that may support further investigation and planning.

## Model Limitations

Several limitations should be considered when interpreting the results.

### Data Limitations

The analysis relies on police-reported motor vehicle collision records. Some incidents may not be reported or included in the dataset.

### Testing Period

The models were evaluated using one testing year, 2025.

Additional testing across multiple years would provide stronger evidence about forecasting reliability.

### Explanatory Variables

The current models primarily incorporate historical collision counts and calendar information.

Additional variables could improve the analysis, including:

- Weather conditions.
- Traffic volume.
- Public holidays.
- Special events.
- Road construction.
- Transportation infrastructure characteristics.

### Interpretation Limitations

The analysis identifies statistical patterns and associations. It does not establish causal relationships between travel behavior and collision frequency.

## Future Improvements

Future work could expand the analysis by:

- Incorporating weather and traffic-volume information.
- Examining collision severity and injury outcomes separately.
- Evaluating forecasting performance across multiple testing years.
- Investigating changes in collision frequency by borough.
- Comparing additional forecasting methods.
- Extending the interactive Shiny dashboard (see below).

## Interactive Shiny Dashboard

The project includes an interactive forecasting and communication dashboard, deployed at https://pqqjw7-imelda-mendoza.shinyapps.io/nyc-collision-forecasting/. It lets non-technical users explore collision history and forecasts without running R code. Users can:

- Choose the historical date range and one or more boroughs.
- Select models, including a Seasonal Naive benchmark and the number of annual Fourier pairs (K) used by Full TSLM.
- Set the training cutoff, validation period, forecast horizon, and 80% and 95% prediction intervals.
- Compare validation accuracy, including each model's improvement over the benchmark, and inspect residual diagnostics.
- Run a rolling-origin backtest to see whether model rankings hold across several validation windows.

The dashboard models each borough separately and evaluates on a user-selected validation window, so its error figures are not comparable to the city-wide 2025 results above.

## Proposed Extension: Community Incident Reports

A potential extension of the project is an interactive application that allows NYC residents to submit information about traffic incidents that may not appear in the existing dataset.

Submitted reports would need to be reviewed and verified before being incorporated into a supplementary research dataset.

This application could provide an additional source of information for future traffic safety research.

## Reproducibility and Execution

### Requirements

The project uses R and the following primary packages:

- tidyverse
- fpp3
- lubridate
- scales
- patchwork
- janitor
- readr
- data.table

### Running the Project

The processed daily file, `data/nyc_daily_crashes.csv`, is included in the repository, and every model file reads it. Run the files in this order:

1. `R/02_eda.Rmd` runs the exploratory data analysis and produces Figures 1 through 5 and Tables 1 through 3.
2. `R/03_arima.qmd` and `R/03_ets.qmd` develop the ARIMA and ETS models.
3. `R/03_tslm.qmd` develops the TSLM and ARIMAX models and, in Section 10, compares all models and produces Table 5, Figures 6 and 7, and Figure C1.

To rebuild the daily file from the raw data, first run `R/00_download_raw.R` from the project's top folder (for example, by opening `project.Rproj`):

```r
source("R/00_download_raw.R")
```

This downloads about 2.3 million records from NYC Open Data to `data/raw/`. The city's server is sometimes unavailable; if the download fails, use the included file. Then run `R/01_preprocessing.Rmd`; its first section builds `data/nyc_daily_crashes.csv`, and the sections after it are exploratory.

## Team Collaboration

This project was developed collaboratively, with team members contributing to different stages of the analytical lifecycle.

Contributions included:

- Data acquisition and preprocessing.
- Exploratory data analysis and visualization.
- ETS forecasting development and evaluation.
- ARIMA and ARIMAX model development.
- TSLM model development.
- Forecast comparison and interpretation.
- Research documentation and presentation development.

The GitHub repository provides evidence of project development, code organization, and collaboration throughout the project lifecycle.

## Conclusion

This project demonstrates how time-series analysis and forecasting can be applied to understand historical motor vehicle collision patterns in New York City.

The exploratory analysis identified recurring weekly differences in collision frequency, while the forecasting comparison demonstrated the value of incorporating trend and calendar-based explanatory variables.

Full TSLM emerged as the strongest-performing model in the 2025 evaluation, achieving an RMSE of approximately 26.0 and MAPE of 8.74%.

These findings illustrate how statistical forecasting can provide useful information for transportation planning and public safety research.

Although additional variables and longer testing periods are needed to strengthen the analysis, the project provides a reproducible foundation for future research into NYC motor vehicle collision patterns.

## References

Balawi, M., & Tenekeci, G. (2024). Time series traffic collision analysis of London hotspots: Patterns, predictions and prevention strategies. *Heliyon, 10*, Article e25710. https://doi.org/10.1016/j.heliyon.2024.e25710

Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3rd ed.). OTexts. https://otexts.com/fpp3/

Hyndman, R. J., Koehler, A. B., Snyder, R. D., & Grose, S. (2002). A state space framework for automatic forecasting using exponential smoothing methods. *International Journal of Forecasting, 18*(3), 439–454. https://doi.org/10.1016/S0169-2070(01)00110-8

Makridakis, S., Spiliotis, E., & Assimakopoulos, V. (2020). The M4 Competition: 100,000 time series and 61 forecasting methods. *International Journal of Forecasting, 36*(1), 54–74. https://doi.org/10.1016/j.ijforecast.2019.04.014

New York City Police Department. (2026). *Motor vehicle collisions – crashes* [Data set]. NYC Open Data. Retrieved November 14, 2026, from https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95/about_data

Sekadakis, M., Katrakazas, C., Michelaraki, E., Kehagia, F., & Yannis, G. (2021). Analysis of the impact of COVID-19 on collisions, fatalities and injuries using time series forecasting: The case of Greece. *Accident Analysis & Prevention, 162*, Article 106391. https://doi.org/10.1016/j.aap.2021.106391

Wickham, H. (2021). *Mastering Shiny: Build interactive apps, reports, and dashboards powered by Shiny*. O'Reilly Media. https://mastering-shiny.org/

Zhang, H., Shen, Y., Bao, Q., Qu, Q., Zhang, R., Yang, M., & Han, T. (2024). Rethinking real-time risk prediction from multi-step time series forecasting on highway car-following scenarios. *Accident Analysis & Prevention, 207*, Article 107748. https://doi.org/10.1016/j.aap.2024.107748
