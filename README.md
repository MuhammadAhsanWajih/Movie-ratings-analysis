Movie Ratings Analysis using PySpark

Overview

This project explores and analyzes movie rating data using Apache PySpark. The goal of the project is to apply Big Data concepts to a real-world dataset and perform meaningful analysis on movies, user ratings, genres, and viewing trends.

The analysis was carried out using PySpark DataFrames in Jupyter Notebook, with visualizations created using Matplotlib.

---

Objectives

Load and process large datasets using PySpark

Perform data cleaning and transformation

Analyze movie ratings and user behavior

Identify top-rated and most popular movies

Visualize insights using charts and graphs

---

Technologies Used

Python

Apache PySpark

Jupyter Notebook

Pandas

Matplotlib

Git & GitHub

---

Dataset

The project uses the MovieLens dataset provided by GroupLens Research.

Dataset Source:  
:contentReference[oaicite:0]{index=0}

Files used:

movies.csv

ratings.csv

---

Features and Analysis

Data Processing

Loaded CSV datasets using Spark DataFrames

Inferred schemas automatically

Performed joins and aggregations

Ratings Analysis

Calculated average ratings for each movie

Identified top-rated movies

Found the most rated movies

Genre Analysis

Extracted and analyzed movie genres

Counted movies by genre category

Visualized genre distribution

User Analysis

Identified the most active users

Analyzed user rating patterns

Data Visualization

The project includes multiple visualizations such as:

Top Rated Movies

Rating Distribution

Genre Distribution

Most Active Users

---

Project Structure

```text
Movie_Ratings_Analysis/
│
├── data/
│   ├── movies.csv
│   └── ratings.csv
│
├── notebooks/
│   └── movie_analysis.ipynb
│
├── screenshots/
│
├── top_movies.csv
│
└── README.md
