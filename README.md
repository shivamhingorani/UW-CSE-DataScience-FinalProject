# Project — Work on a Data Set

## Overview

An open-ended project applying the full data science workflow to a self-chosen dataset. This submission analyzes a national dataset of US public schools, exploring the distribution of school types and geographic concentration by ZIP code.

## What Was Built

A Jupyter notebook (`publicSchools.ipynb`) paired with a presentation (`Public Schools.pptx`) that:

1. Loads the full public schools dataset and filters to three columns: school type, school name, and ZIP code
2. Groups by school type and counts the number of schools per type, visualized as a bar chart
3. Groups by ZIP code and counts schools per ZIP, visualized as a bar chart
4. Saves a filtered CSV for downstream use

## Concepts

- Selecting and filtering columns with `.filter(items=[...])`
- `groupby` + `.count()` for frequency analysis
- Bar chart visualization for categorical data
- Exporting cleaned data with `.to_csv()`

## Repository Structure

```
Work on a Data Set/
├── publicSchools.ipynb            ← Analysis notebook
├── Public Schools.pptx            ← Presentation of findings
├── Public_Schools.csv             ← Raw national public schools dataset
└── Public_Schools_filtered.csv    ← Filtered output (type, name, ZIP)
```
