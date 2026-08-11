# Netflix Movies and TV Shows — Exploratory Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset. The analysis focuses on understanding the content available on Netflix and identifying patterns related to content type, countries, ratings, release years, genres, and movie duration.

## Dataset

Dataset: Netflix Movies and TV Shows

Source: Kaggle

Dataset Link: https://www.kaggle.com/datasets/shivamb/netflix-shows

The dataset contains information about Netflix titles, including movies and TV shows, directors, cast, countries, dates added, release years, ratings, durations, genres, and descriptions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Project Objectives

- Load and inspect the Netflix dataset
- Identify missing values and duplicate records
- Clean and preprocess the dataset
- Perform Exploratory Data Analysis
- Answer important questions about Netflix content
- Create meaningful data visualizations
- Identify important patterns and trends
- Summarize the findings and insights

## Project Workflow

### Step 1: Load and Inspect the Data

The Netflix dataset was loaded using Pandas. The dataset structure, number of rows and columns, data types, missing values, duplicate records, and statistical summary were examined.

### Step 2: Data Cleaning

The dataset was cleaned by removing duplicate records and handling missing values. Missing director, cast, and country values were replaced with "Unknown". Missing rating values were handled using the most frequent rating. The date_added column was converted into datetime format.

### Step 3: Exploratory Data Analysis

The following questions were analyzed:

1. How many Movies and TV Shows are available?
2. Which countries contribute the most Netflix titles?
3. Which content ratings are most common?
4. How has Netflix content changed across release years?
5. Which genres are most common on Netflix?

### Step 4: Data Visualization

Six different types of visualizations were created:

- Bar Chart — Movies vs TV Shows
- Line Chart — Netflix Content by Release Year
- Histogram — Distribution of Release Years
- Scatter Plot — Movie Duration vs Release Year
- Pie Chart — Movies and TV Shows Distribution
- Heatmap — Correlation Between Numerical Features

### Step 5: Insights

The analysis identifies patterns in Netflix content based on content type, countries, ratings, release years, genres, and movie duration.

The findings provide an overview of the composition and distribution of content available in the dataset.

## Key Findings

- Movies represent a larger share of the Netflix dataset than TV Shows.
- Netflix content comes from a wide range of countries.
- Different content ratings are represented in the Netflix library.
- The dataset shows substantial growth in content during later release years.
- Several genres have significantly higher representation than others.

## Most Surprising Finding

One of the most noticeable findings is the significant growth of Netflix content during the later years of the dataset. The dataset also shows that Netflix has a diverse content library covering multiple countries and genres.

## Project Files

- `NETFLIX.ipynb` — Complete Exploratory Data Analysis notebook
- `netflix_titles.csv` — Dataset used for the analysis
- `README.md` — Project documentation
- `requirements.txt` — Required Python libraries
- `images/` — Project visualization images
- `output/` — Project output files

## Google Colab Notebook

Colab Link:  https://colab.research.google.com/drive/1cBrctAOWzZiHiAgvClsrFJ_DZL6pb6D8?usp=sharing


## Conclusion

This project performed Exploratory Data Analysis on the Netflix Movies and TV Shows dataset using Python. The dataset was inspected, cleaned, and analyzed using Pandas. Multiple visualizations were created using Matplotlib and Seaborn to understand Netflix content patterns. The analysis provided useful insights into content types, countries, ratings, release years, genres, and movie duration.
