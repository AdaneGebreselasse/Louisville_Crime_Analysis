# Louisville, KY Crime Data Analysis

## Project Overview

This project analyzes the crime data of Louisville, Kentucky, covering the years **2003–2026** (inclusive). The task includes:

- Downloading yearly crime datasets
- Standardize columns, cleaning and preprocessing the data
- Performing exploratory data analysis (EDA)
- Visualizing crime trends and patterns
- Creating ZIP code–level crime maps using geospatial data
- Crime prevalence by crime categories and by zip code
- Correlation of median income to crime count

The project combines crime records with U.S. ZIP code geographic boundary data to analyze spatial crime distribution across Louisville neighborhoods.

---

# Objectives

The main goals of this project are:

- Practice data cleaning, transformation, and visualization techniques
- Understand crime trends over time (between 2004 and 2025)
- Identify high-crime ZIP codes
- Compare attempted vs completed crimes
- Analyze crime categories and frequencies
- Visualize crime distribution geographically
- - To check if there is any correlation between median income and crime occurrence
- To identify which month, day and time of the day crime is high 

---

# Data Sources

## Crime Data

The crime data for each year can be accessed from this link
https://data.louisvilleky.gov/search?q=crime%20data&tags=lmpd
Since the original files are big, they are not included in this repo, if you are interested in downloading the original files from the above link, please run download_orginal_crime_data.ipynb code first. In addition to the original crime files, the processed/standardized files are not included in this repo, thus one must run download_income_information_by_zip.ipynb from top to down.

Louisville Metro Police Department crime datasets covering years: 2003–2026

The crime data includes the following fields:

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

Since both the zipped and unzipped geospatial files are big, they are excluded from this GitHub repo. Therefore, to produce a map that shows crime count by ZIP CODE one must run download_geodata.ipynb code first. Totally there are ten columns (ZCTA5CE10, GEOID10, CLASSFP10, MTFCC10, FUNCSTAT10, ALAND10, AWATER10, INTPTLAT10, INTPTLON10, geometry) in tl_2020_us_zcta510.shp file, but the key fields that are used in creating a map are ZCTA5CE10 (which renamed ZIP) and geometry (which has the latitude and longitude).   

---

## Median Income

Median income for each Louisville Zip code accessed from this site, https://api.census.gov. This income information is used to see if there is a correlation between median income and crime occurrence.  Year, zip, name and median income are the key fields in the median income dataset.

# Technologies Used

In this project, the following technologies/libraries are used. 
 
            Python                  Matplotlib              mplcursors                  Jupyter Notebook                geopandas 
            Pandas                  Seaborn                 folium                      sqlite3
            Numpy                   GeoPandas               Requests                    glob

---

# Repo Stucture

```
This repo has the following structure

Louisville_Crime_Analysis/
│
├── images/
│   ├── Correlation.png
│   ├── Crime_category.png
│   ├── crime_map.png
│   ├── Crime_Occurrence_time.png
│   ├── line_chart.png
│   └── Tables_relationship.png
│
├── Income_Data/
│   └── louisville_income_by_zip_2020_2024.csv
│
├── NoteBook/
│   ├── crime_data_cleaning_analysis.ipynb
│   ├── download_geodata.ipynb
│   ├── download_income_information_by_zip.ipynb
│   └── download_original_crime_data.ipynb
│
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

---
# Data Cleaning Steps

The following preprocessing steps were performed:

- Standardized column names
- Removed duplicate records
- Handled missing values
- Converted date columns to datetime format
- Filtered invalid ZIP codes


---
## 📊 Database Relationship Diagram

The diagram below shows how the tables in the Louisville Crime Analysis database are related.
The database is not included in this repo due to its size, therefore one hast to create the database and load the data frames into respective tables. The code that creates the database and tables included in crime_data_cleaning_analysis.ipynb file. All the SQL codes have a where clause that limits the years between 2004 and 2025. 2003 is the year that Louisville Police Department started sharing the crime report to public, but 2003 file looks incomplete and that is why 2003 is excluded from the analysis. This analysis was done early August 2026; hence the 2026 report is only from January to first week of August, thus 2026 data is not included in the analysis too. 

![Database Table Relationships](images/Tables_relationship.png)
---
# Exploratory Data Analysis (EDA) Performed

In this project, the following EDA were performed.
- Crime counts by year, month, day and time of a day
- Crime counts by crime category
- Crime count by zip code
- Attempted vs completed crimes
- Most common crime types
- Map that shows the number of counts over 22 years (2004 - 2025) in each Louisville zip code was created
- Correlation between median income and crime count was done

---

# Example Visualizations

In this analysis the following visualizations were used.
- Line chart
- Bar charts
- Pie charts
- Scattered plot
- ZIP code choropleth maps

---

# Key Insights and Findings

Crime numbers increased from 2004 to 2007. The highest number of crimes occurred in 2007, which was 82,538. Between 2008 and 2016 the crime count is rising and falling. Since 2017 crime count has been decreasing except for the little bump in 2021 and 2023 (67,972 and 68,828 respectively).

![Line chart)](images/line_chart.png)

The top four crime prevalent zip codes are 40203, 40214,  40211 and 40219 with crime count of 121495, 113179, 106452, 104374, respectively.
![Crime count by zip codes (Map)](images/crime_map.png)

Most of the crime fall into property crimes category followed by violent crime and other/Administrative crime.
![Crime count by crime category](images/Crime_category.png)

Median income and crime count are negatively correlated.
![Median income and crime count correlation](images/Correlation.png)

In all days of the week, the highest number of crimes occurs around midnight (0:00), higher number of crimes is also occurring between 4:00 (16:00) PM and 10:00 PM (22:00). 
![Most of the crime occurs around midnight (0:00)](images/Crime_Occurrence_time.png)
--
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
