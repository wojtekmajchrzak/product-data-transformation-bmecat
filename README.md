# Product Data Transformation & BMEcat Export Pipeline

## Overview

An end-to-end data processing pipeline built with **Azure Databricks, Python, SQL and PySpark**.

The project demonstrates how product data can be transformed, normalized and exported into a **BMEcat XML file** for external system integration.

## Pipeline Architecture

The solution consists of two main stages:

### 1. Data Preparation
- Reading and processing source product data.
- Applying transformations using SQL and PySpark.
- Normalizing ETIM product attributes.
- Preparing structured data in the Gold layer.

**Output:** `gold.etim_data_ready` (Delta table)

### 2. BMEcat XML Generation
- Reading prepared data from the Gold layer.
- Grouping products by EAN.
- Mapping ETIM classes and features.
- Building the BMEcat PRODUCT structure.
- Generating the final XML file.

**Feature system:** ETIM 11.0  
**Output:** BMEcat XML

## Source Table Requirements

The Gold table must contain the following columns:

- `ean`
- `etim_class`
- `feature_code`
- `feature_value`
- `feature_value_to`

All columns must use the STRING data type.

Source data must be normalized and ready for BMEcat generation.

## Technologies

- Azure Databricks
- Python
- PySpark
- SQL
- Delta Lake
- XML
- Git / GitHub

## Project Structure

```text
product-data-transformation-bmecat/
│
├── data/
│   ├── silver/
│   │   ├── etim_data_source.csv
│   │   └── etim_data.csv
│   │
│   └── gold/
│       └── etim_data_ready.csv
│
├── notebooks/
│   ├── normalize_etim_attribute_data.ipynb
│   └── etim_bmecat_generator.ipynb
│
├── output/
│   └── bmecat_output.xml
│
├── README.md
└── .gitignore
