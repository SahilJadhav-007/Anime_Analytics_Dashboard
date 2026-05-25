# Anime Analytics Dashboard (Power BI)

## Overview

This project is an interactive Power BI dashboard focused on analyzing anime trends, audience engagement, genres, studio performance, and anime popularity up to the year 2023.

The dashboard was designed to transform raw anime and user interaction data into meaningful business-style insights using data modeling, Power Query transformations, DAX measures, and interactive visual storytelling.

The project contains multiple interconnected dashboards with cross-filtering, drillthrough navigation, and dynamic visual interactions that allow users to explore the anime industry from different analytical perspectives.

---

# Dashboard Previews

## 1. General Anime Dashboard

The General Dashboard provides a high-level overview of the anime industry including:
- Total anime produced
- Average anime score
- Genre dominance
- Studio performance
- Popularity vs score analysis
- Anime production growth timeline
- Distribution of anime types

![General Dashboard](Images/General_Anime_Dashboard.png)

---

## 2. Interactive Filtering & Cross-Visualization

The dashboard includes interactive filtering where selecting one visual dynamically updates related visuals across the page.

This enables deeper analytical exploration of:
- Genre distribution
- Studio performance
- Popularity patterns
- Anime categories

![Interactive Dashboard](Images/Particular_Anime_Filteration_Dashboard.png)

---

## 3. Anime Drillthrough Dashboard

The Anime Dashboard allows users to drill through into a specific anime and analyze:
- Anime details
- Viewer engagement
- Completion vs dropped ratio
- Rating distribution
- Popularity metrics
- Audience interaction patterns

![Anime Dashboard](Images/Particular_Anime_Dashboard.png)

---

## 4. Studio Analysis Dashboard

The Studio Dashboard focuses on production studios and their performance within the anime industry.

Insights include:
- Hit vs non-hit ratio
- Studio-wise ratings
- Genre production trends
- Popularity and score relationships
- Production growth across years

![Studio Dashboard](Images/Studio_Dashboard.png)

---

## 5. Data Model Architecture

A relational data model was created using:
- Fact tables
- Dimension tables
- Bridge tables
- Primary and foreign key relationships

The model was designed to support scalable filtering, drillthrough functionality, and optimized dashboard interactions.

![Data Model](Images/Model_Table.png)

---

# Key Features

- Interactive dashboard navigation
- Drillthrough functionality
- Dynamic filtering and cross-highlighting
- KPI cards for quick insights
- Custom dashboard UI design
- Scatterplot analytics
- Genre and studio comparison analysis
- Anime engagement analysis
- Responsive visual storytelling
- Relationship-based data modeling

---

# Tools & Technologies Used

- Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization
- Interactive Dashboard Design

---

# Data Analysis & Insights

## General Industry Insights

- Anime production increased significantly after the early 2000s.
- Higher popularity does not always guarantee higher anime ratings.
- TV series dominate the anime industry compared to OVAs, movies, and specials.
- Certain studios consistently maintain higher average ratings across productions.

---

## Audience Engagement Insights

- Completion rates vary significantly across anime categories.
- Highly rated anime generally demonstrate stronger viewer engagement.
- Some anime maintain high popularity despite moderate ratings.

---

## Studio-Level Insights

- Some studios maintain a higher hit ratio by focusing on fewer but higher-quality productions.
- Genre specialization influences studio performance and audience engagement.
- Studio popularity and anime ratings show observable trends across different production houses.

---

# Data Modeling Approach

The project uses a structured relational model consisting of:
- Dimension tables
- Bridge tables
- Relationship mapping
- One-to-many relationships
- Cross-filtering logic

This architecture improved:
- Dashboard scalability
- Filtering performance
- Drillthrough accuracy
- Visual interaction consistency

---

# Dataset Information

The dataset used for this project was sourced from Kaggle and contains anime-related information including:
- Anime metadata
- User ratings
- Viewer engagement
- Genre information
- Studio details

The dataset was preprocessed and modeled inside Power BI for analytical purposes.

---

# Future Improvements

- Advanced DAX optimization
- Enhanced drillthrough experiences
- Real-time anime data integration
- Recommendation-based analytics
- User demographic segmentation
- Advanced audience retention analysis

---

# Project Files

- `Anime_Dashboard.pbix` → Main Power BI Dashboard
- `Images/` → Dashboard screenshots and previews
- `README.md` → Project documentation

---

# Learning Outcomes

Through this project, I gained hands-on experience in:
- Data modeling
- Dashboard storytelling
- Interactive visualization design
- DAX calculations
- Power Query transformations
- Relational schema building
- Drillthrough implementation
- Cross-visual interaction handling

---

## Project Resources

Due to GitHub file size limitations, the Power BI dashboard file and large datasets are hosted separately on Google Drive.

### Download Files
- [Project Resources Folder](https://drive.google.com/drive/folders/1RvNk7ShcP1mHBreIt1wfDZpzPM6XHePP?usp=drive_link)

# Author

Sahil Jadhav