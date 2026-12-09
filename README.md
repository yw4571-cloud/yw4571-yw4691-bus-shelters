# yw4571-yw4691-bus-shelters
# Who Waits Without Shelter?

**Bus Shelter Equity, Transit Dependence, and Heat Vulnerability in the Bronx**

Yifan Wan (yw4571) and Yixiao Wang (yw4691)  
PLAN 6619A — Introduction to Urban Data and Informatics

## Project Introduction

This project examines whether bus shelter provision in the Bronx aligns with community transit dependence and heat vulnerability. It combines spatial analysis, scheduled service measures, and logistic regression, then compares three strategies for allocating **100 new shelters**.

An interactive dashboard presents the findings and connects allocation choices with maps and coverage indicators.

## Using the Website

Open the website link in this repository’s **About** section.

- Select **Service priority**, **Demand priority**, or **Equity constrained**.
- Choose a high-need coverage target of **35%, 40%, 45%, or 50%**.
- Explore the updated map and indicators; hover over stops and neighborhoods for details.

Every scenario adds 100 shelters. Only the equity-constrained strategy changes its selections when the target changes.

The exported website requires an internet connection but does not require Python or a running Colab session.

## Data Sources

- [MTA Bus GTFS](https://www.mta.info/developers): stops, routes, and scheduled service.
- [NYC Bus Stop Shelters](https://data.cityofnewyork.us/Transportation/Bus-Stop-Shelters/t4f2-8md7): shelter inventory.
- ACS 2020–2024: [B08201](https://api.census.gov/data/2024/acs/acs5/groups/B08201.html) for vehicle availability and [B08301](https://api.census.gov/data/2024/acs/acs5/groups/B08301.html) for commuting modes.
- [NYC Heat Vulnerability Index](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-features/hvi/): neighborhood heat vulnerability.
- NYC geographic data: [NTA boundaries](https://data.cityofnewyork.us/City-Government/2020-Neighborhood-Tabulation-Areas-NTAs-/9nt8-h7nd), [tract-to-NTA crosswalk](https://data.cityofnewyork.us/City-Government/2020-Census-Tracts-to-2020-NTAs-and-CDTAs-Equivale/hm78-6dwm), and [borough boundaries](https://data.cityofnewyork.us/City-Government/Borough-Boundaries/gthc-hcne).

## Main Findings

Preliminary shelter coverage is **27.97% among 1,591 classified stops**. Another 116 stops have unresolved matching status and are excluded from coverage calculations.

High-need coverage is **28.70%**, compared with **27.69%** elsewhere. The hypothesized coverage deficit is not supported before or after service adjustment (**H1 and H2**). This does not establish equal provision or a causal relationship.

Under equity-constrained allocation, the 40% and 50% targets cover **2.21% and 22.32% fewer scheduled stop departures**, respectively, than service priority. These are trade-offs in shelter placement, not reductions in bus service.

Matches remain preliminary. Scheduled waits do not represent actual delays, and proposed sites require feasibility assessment.

## Running the Project

**To view:** Open the published website, or download `index.html` and open it in a browser. Charts and allocation scenarios are embedded in the HTML.

**To reproduce the analysis:**

1. Obtain `final.ipynb` and the original input files separately from the website files.
2. Open the notebook in Google Colab and mount Google Drive.
3. Place inputs under `/content/drive/MyDrive/introinformatic/final/`, preserving the expected filenames and folders, or update `PROJECT_DIR`.
4. Run the dependency setup and Parts 1–8 sequentially in the same session.

The analysis uses the service week **November 16–22, 2026**, primarily weekdays 07:00–19:00. Outputs are saved in run-specific `processed_part1` through `processed_part8` folders.

For publication, copy the Part 8 HTML export to `index.html`. Reproducing the reported results requires the original data snapshots.
