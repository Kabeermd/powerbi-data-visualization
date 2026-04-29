# UK CO2 Emissions — Power BI Dashboard

Interactive Power BI dashboard analysing UK domestic CO2 emissions and household energy efficiency across property types, regions, and time periods. Built using Energy Performance Certificate (EPC) data.

## Overview

This project visualises patterns in UK domestic CO2 emissions and energy ratings, enabling stakeholders to identify which property types and regions are most in need of energy efficiency improvements.

## Dashboard Features

- **ArcGIS Map** — Spatial visualisation of CO2 emissions by UK region
- **Property Type Analysis** — Emissions and EPC ratings broken down by house type (detached, semi-detached, flat, terraced, etc.)
- **Time Series** — Trends in energy efficiency improvements over time
- **Drill-Through Pages** — Interactive cross-filtering and page-level drill-through for detailed regional exploration
- **KPI Cards** — Summary statistics for average energy efficiency and CO2 output

## Data Transformation

Power Query (M language) transformations applied to raw EPC data:
- Null handling and type casting
- Column normalisation and feature engineering
- Aggregation for regional and property-type groupings

## Files

| File | Description |
|------|-------------|
| `uk_co2_emissions_dashboard.pbix` | Main interactive Power BI dashboard |
| `data_transformation.pbix` | Power Query data cleaning and transformation steps |
| `Kabeer_Coursework_DescriptionSheet.docx` | Project brief and dataset description |

## Tech Stack

- Microsoft Power BI Desktop
- Power Query (M language)
- DAX measures and calculated columns
- ArcGIS for Power BI
