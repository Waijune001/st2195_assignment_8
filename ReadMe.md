# ST2195 Practice Assignment 8

This repository contains my solutions for **ST2195 Practice Assignment 8**.

## Files included

* `assignment_8_1.ipynb` — Titanic data visualisation tasks in Python
* `assignment_8_2.ipynb` — G7 bilateral trade network visualisation using latest data (Jan 2024)
* `assignment_8_3.ipynb` — G7 bilateral trade network visualisation using one-year-ago data (Jan 2023) and comparison with Jan 2024 using a 3x2 subplot
* `trade_2023m1.csv`
* `trade_2024m1.csv`
* `README.md`

## Data sources

* Titanic dataset (CSV file used for Assignment 8.1)
* IMF monthly trade data (used for Assignment 8.2 and 8.3)

## G7 countries used

* Canada
* France
* Germany
* Italy
* Japan
* United Kingdom
* United States

## Aggregation measure used for the G7 bilateral trade network

A **weighted undirected network** is used for the trade visualisations.

* Each **node** represents a G7 country.
* Each **edge** represents bilateral trade between a pair of G7 countries.
* The **edge weight** is computed as the **sum of reported trade values for the same country pair in the selected month**, after converting country pairs into an undirected pair key (alphabetical order of country names).

This means observations reported in opposite directions (e.g., `A -> B` and `B -> A`) are aggregated into a single bilateral trade intensity measure.

## Software / libraries used

* Python
* pandas
* matplotlib
* seaborn
* networkx
* Jupyter Notebook

## Notes

* `assignment_8_2.ipynb` uses `trade_2024m1.csv` (latest month provided).
* `assignment_8_3.ipynb` compares `trade_2023m1.csv` and `trade_2024m1.csv` using spring, random, and circular layouts.

## How to run

Open the notebooks in Jupyter Notebook and run all cells from top to bottom.
