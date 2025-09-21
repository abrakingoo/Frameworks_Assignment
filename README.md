# CORD-19 Research Dataset Explorer

![Python](https://img.shields.io/badge/python-3.7%2B-blue)
![Pandas](https://img.shields.io/badge/pandas-1.3%2B-orange)
![Streamlit](https://img.shields.io/badge/streamlit-1.12%2B-red)

A comprehensive data exploration and visualization project analyzing COVID-19 research papers from the CORD-19 dataset.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technical Implementation](#technical-implementation)
- [Expected Outputs](#expected-outputs)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Project Overview
This project provides:
- Exploratory Data Analysis (EDA) of CORD-19 metadata
- Data cleaning and preprocessing pipeline
- Interactive visualizations
- Streamlit web application for data exploration

## Dataset
The CORD-19 dataset contains metadata about COVID-19 research papers.

**Download Instructions:**
1. Visit [Kaggle CORD-19 Dataset](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge)
2. Download `metadata.csv` (300MB)
3. Place it in a `data/` directory

**Recommended:** Use a sample (first 100,000 rows) for faster processing:
```python
import pandas as pd
df = pd.read_csv('metadata.csv', nrows=100000)