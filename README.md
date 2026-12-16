# Tanmay Itape

Data analyst in London. MSc Data Science (Kingston University). I build reporting on SQL and Power BI: load the
data, check it, model it, and turn it into something a manager can act on.

[LinkedIn](https://www.linkedin.com/in/tanmayitape/) · [Email](mailto:tanmayitape.uk@gmail.com)

## Projects

### [Fresh Food Availability Reporting](https://github.com/tanmayitape/fresh-food-availability-reporting)
**SQL Server (T-SQL) · Python · Power BI (DAX) · Excel VBA**

Weekly availability reporting for a fresh grocery chain. 4.5 million store-product-day records loaded into a
SQL Server star schema, 9 logged data quality checks, a three-page Power BI report (overview, category RAG
matrix, store drill-down) and an Excel MI pack. Overall availability was 80.1% over 90 days, with weekends
(78.8%) below weekdays (80.7%).

![Power BI overview page](https://raw.githubusercontent.com/tanmayitape/fresh-food-availability-reporting/HEAD/powerbi/screenshots/01-overview.png)

### [UK Airport Punctuality Data Warehouse](https://github.com/tanmayitape/uk-airport-punctuality-warehouse)
**Oracle SQL · Oracle APEX · Python**

Oracle star-schema warehouse on 24 monthly UK Civil Aviation Authority files (79,844 rows, 3.7 million
flights): a staging table that absorbs column changes between months, MERGE loads into four dimensions, and
reconciliation checks. UK domestic routes had the most cancellations (20,491) and the second-highest rate
(2.79%) against 1.59% overall.

![Cancellation rate by country](https://raw.githubusercontent.com/tanmayitape/uk-airport-punctuality-warehouse/HEAD/images/cancellation-rate-by-country.png)

### [Predicting F1 Race Winners](https://github.com/tanmayitape/f1-race-winner-prediction) (MSc dissertation)
**Python · scikit-learn · XGBoost**

Predicted race winners from pre-race data across 8 seasons (3,379 driver-race records), training on
2017-2022 and testing on 2023-2024. XGBoost raised the F1 score on race winners from 0.35 to 0.52, with grid
position the strongest predictor.

### [Montgomery County Crime Analysis](https://github.com/tanmayitape/crime-pattern-analysis-montgomery-county)
**Python · pandas · Matplotlib · Seaborn**

Prepared 300,000+ police incident records (2018-2022), imputing 49,000+ missing timestamps. The top 10
offence types made up about 51% of incidents, with a clear summer peak.

### [Workforce Attrition Analytics](https://github.com/tanmayitape/workforce-attrition-analytics)
**Python · pandas · Matplotlib · Seaborn**

Exploratory analysis of employee records by role, department, tenure and pay to find where attrition risk
is highest.

### [Trade Settlement Manager](https://github.com/tanmayitape/trade-settlement-manager)
**Python · SQL Server · C#**

FX settlement simulator: daily FX rates from the Alpha Vantage API loaded into SQL Server as simulated
trades, with a C# Windows Forms app that settles or fails them by rule.

### [Royal Anchor Shipping Database](https://github.com/tanmayitape/royal-anchor-shipping-database)
**Oracle SQL · Oracle APEX**

15-table relational database for a container shipping line, designed from an ER model, with business rules
enforced by primary, foreign, unique and check constraints, and 6 multi-table queries such as tracking a
booking from customer to vessel.

### [GBP/USD Exchange Rate Forecasting](https://github.com/tanmayitape/gbpusd-exchange-rate-forecasting) (group project)
**Python · TensorFlow / Keras · scikit-learn**

Feedforward, LSTM, GRU and dense networks tested on 1,200 daily GBP/USD prices against a tomorrow-equals-today
benchmark. None beat it: the best model (GRU) erred by 45.6 pips against 39.7 for the benchmark. The rerun
also fixed data leakage in the original pipeline.

### [Hospital Patient Outcomes Analysis](https://github.com/tanmayitape/hospital-patient-outcomes-analysis) (group project)
**Python · pandas · Matplotlib · Seaborn**

Cleaned 9,105 patient records with gaps in 33 of 48 columns using a documented imputation plan. Sepsis
patients were 38.6% of cases, stayed longest (25.95 days) and accounted for 1,184 of 2,360 in-hospital deaths.

## Skills

- **BI and reporting:** Power BI (DAX, Power Query, data modelling, Power BI Service), Excel (XLOOKUP, SUMIFS, PivotTables, Power Pivot), Tableau (basic)
- **Data:** SQL (Oracle, Oracle APEX, Microsoft SQL Server), star schema and ER modelling, data validation and data quality checks
- **Programming:** Python (pandas, Matplotlib, Seaborn, scikit-learn, XGBoost, TensorFlow / Keras), C#, Git
