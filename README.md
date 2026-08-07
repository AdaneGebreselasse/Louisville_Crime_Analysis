# Louisville, KY Crime Data Analysis

## Project Overview

This project analyzes the crime data of Louisville, Kentucky, covering the years **2003–2026** (inclusive). The task includes:

- Downloading yearly crime datasets
- Standardize clumns, cleaning and preprocessing the data
- Performing exploratory data analysis (EDA)
- Visualizing crime trends and patterns
- Creating ZIP code–level crime maps using geospatial data
- Crime prevalence by crime categories by zip code
- Correlation of median income to crime count

The project combines crime records with U.S. ZIP code geographic boundary data to analyze spatial crime distribution across Louisville neighborhoods.

---

# Objectives

The main goals of this project are:

- Understand crime trends over time
- Identify high-crime ZIP codes
- Compare attempted vs completed crimes
- Analyze crime categories and frequencies
- Visualize crime distribution geographically
- Practice data cleaning, transformation, and visualization techniques

---

# Data Sources

The crime data for each year can be accessed from this link
https://data.louisvilleky.gov/search?q=crime%20data&tags=lmpd
Since the orginal files are big they are not included in this repo, if youe are interested in downloading the original files to download from the above link, please run download_orginal_crime_data.ipynb code first. In addition to the original crime files, the processed/standardized files are not included in this repo, thus one has to run download_income_information_by_zip.ipynb from top to down.

## Crime Data

Louisville Metro Police Department crime datasets covering years: 2003–2026

The data includes information such as:

- DATE_REPORTED	
- DATE_OCCURRED	
- UOR_DESC (crime description)	
- CRIME_TYPE
- ATT_COMP (Attempted/Completed)
- PREMISE_TYPE	
- BLOCK_ADDRESS	
- CITY	
- ZIP_CODE

---

## Geospatial Data

ZIP code boundary shapefiles were downloaded from (https://www2.census.gov/geo/tiger/TIGER2020/ZCTA5/tl_2020_us_zcta510.zip) and used to generate choropleth maps.

Since both the zipped and unzipped geospatial files are big, they are nexcluded from this Github repo. Therefore, to produce the map that shows crime count by ZIP CODE one has to run download_geodata.ipynb code first. 
---

## Median Income

Median income for each louisville Zip code accessed from this site, https://api.census.gov. This income information is used to see if there is a corelation between median income and crime occurrence. 

# Technologies Used

- Python
- Pandas
- Numpy
- Matplotlib
- Seaborn
- GeoPandas
- mplcursors
- folium
- Requests
- Jupyter Notebook
- sqlite3

---

# Data Cleaning Steps

The following preprocessing steps were performed:

- Standardized column names
- Removed duplicate records
- Handled missing values
- Converted date columns to datetime format
- Filtered invalid ZIP codes
- Aggregated crime counts by category, crime status,  and location

---
## 📊 Database Relationship Diagram

The diagram below shows how the tables in the Louisville Crime Analysis database are related.
The database is not included in this repo due to its size, therefore one hast to create the database and load the dataframs into repective tables. The code that create the database and tables included in download_income_information_by_zip.ipynb. All the SQL code have a where clause that limits the years between 2003 and 2026. 2003 is the year that Louisville Police Department started sharing the crime report to public, but 2003 file looks incomplete and that is why excluded from the analysis. This analysis was done early August 2026, hence the 2026 report is only from January to first week of August, thus 2026 data is not included in the analysis too. 

![Tables Relationship](Tables%20relationship.png)
---
# Analysis Performed

## Exploratory Data Analysis (EDA)

The following EDA were performed.
- Crime counts by year
- Crime counts by crime category
- Attempted vs completed crimes
- Most common crime types


## Geospatial Analysis

To map the crime count by zip codes crime counts by ZIP code was done.

---

# Example Visualizations

In this analysis the following visualizations were implemented.
- Line chart
- Bar charts
- Pie charts
- Scattered plot
- ZIP code choropleth maps

---

# Installation

Clone the repository:

```bash
git clone https://github.com/AdaneGebreselasse/Louisville_Crime_Analysis.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Future Improvements

- Add interactive dashboards using Plotly or Tableau
- Perform predictive crime modeling
- Add machine learning classification models
- Deploy web-based visualizations

---

# License

This project is licensed under the MIT License.

---

# Author

- [@AdaneGebreselasse](https://github.com/AdaneGebreselasse)
