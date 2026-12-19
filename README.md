# Music Streaming Analytics Dashboard | Power BI

## Project Overview

This project analyses music streaming data from January 2024 to December 2025 using Power BI. It explores listening trends, audience behaviour, engagement, retention, and music performance through interactive dashboards.

The goal is to understand how listeners engage with music and identify patterns across genres, artists, tracks, demographics, devices, and subscription types.

## Tools Used

- Microsoft Power BI
- DAX

## Dataset & Data Modelling

The dataset contains **50,000 listening records** covering two years of music streaming activity.

The data model follows a fact-and-dimension structure.

### Tables Used

| Table | Purpose |
|---|---|
| `fact_listens` | Contains individual listening records and related activity details. |
| `dim_date` | Contains date-related information for analysing time-based trends. |
| `dim_user` | Contains listener details such as age group, gender, and subscription type. |
| `dim_track` | Contains track, artist, album, and genre information. |
| `dim_device` | Contains device and operating system information. |
| `dim_geo` | Contains geographical information such as country. |

### Relationships

The `fact_listens` table is connected to the dimension tables using their corresponding keys.

These relationships allow the report to analyse listening activity across different dimensions, including:

- Date and time
- Users and demographics
- Tracks, artists, albums, and genres
- Devices and operating systems
- Countries and geographical locations

## DAX Measures

A total of **16 DAX measures** were created to calculate the key metrics used throughout the dashboard.

| Measure | Purpose |
|---|---|
| `ACTIVE LISTENERS` | Counts unique listeners who generated listening activity. |
| `COMPLETION RATE` | Measures the percentage of listening records marked as completed. |
| `COUNTRIES REACHED` | Counts the distinct countries represented in the listening data. |
| `DISCOVERY RATE` | Measures the share of first-time listens to tracks by users. |
| `FREE-TIER ACTIVE LISTENERS` | Counts active listeners using the free subscription. |
| `Listens per Active Listener` | Calculates the average number of listens per active listener. |
| `PREMIUM ACTIVE LISTENERS` | Counts active listeners using the premium subscription. |
| `REPEAT LISTEN RATE` | Measures the percentage of repeat listens. |
| `SKIP RATE` | Measures the percentage of listening records marked as skipped. |
| `TOTAL ARTISTS` | Counts the distinct artists in the dataset. |
| `TOTAL GENERE` | Counts the distinct music genres in the dataset. |
| `TOTAL LISTENING MINUTES` | Calculates the total listening time in minutes. |
| `TOTAL SESSIONS` | Counts the unique listening sessions. |
| `TOTAL STREAMS` | Counts the total listening records. |
| `TOTAL TRACKS` | Counts the distinct tracks in the dataset. |
| `TOTAL USERS` | Counts the distinct users in the dataset. |

## Dashboard Pages & Visualisations

### 1. Executive Overview

Provides a high-level summary of music streaming activity.

**Key Metrics:**
- Total Streams
- Active Listeners
- Total Sessions
- Total Listening Minutes

**Visualisations:**
- Monthly Streaming Trends – Line Chart
- Average Listening Duration Over Time – Line Chart
- Streams by Music Genre – Bar Chart
- Listening Distribution by Country – Bar Chart
- Stream Share by Subscription Type – Donut Chart

### 2. Listener & Engagement Analysis

Explores audience demographics and how listeners engage with music across different categories.

**Key Metrics:**
- Total Users
- Premium Active Listeners
- Free-Tier Active Listeners
- Countries Reached

**Visualisations:**
- Audience Distribution by Age Group – Pie Chart
- Subscription Distribution Across Age Groups – Ribbon Chart
- Listening Share by Device Type – Treemap
- Listening Activity by Country – Map

### 3. Engagement & Retention

Examines listening behaviour through discovery, completion, repeat listening, and skipping patterns.

**Key Metrics:**
- Discovery Rate
- Completion Rate
- Repeat Listen Rate
- Skip Rate

**Visualisations:**
- Weekly Listening Patterns – Line and Column Chart
- Discovery & Repeat Listening by Subscription – Stacked Bar Chart
- Completion & Skip Rates by Operating System – Clustered Column Chart
- Genre-Wise Listening & Skip Rate – Scatter Chart

### 4. Music Performance & Trends

Analyses music performance across artists, tracks, albums, genres, and listener demographics.

**Key Metrics:**
- Total Streams
- Unique Artists
- Unique Tracks
- Total Genres

**Visualisations:**
- Top 5 Artists by Streams – Bar Chart
- Top 5 Songs by Streams – Clustered Column Chart
- Album Performance Analysis – Decomposition Tree
- Genre Preferences by Gender – 100% Stacked Column Chart
- Genre Listening Patterns by Age Group – Matrix
- Key Music Insights – Smart Narrative

### 5. Insights & Findings

Highlights findings identified through the analysis using Power BI's Key Influencers visual.

The page explores factors associated with total listening activity and presents supporting comparisons and audience segments.

## Key Project Features

- Interactive dashboards with slicers for exploring the data.
- A connected fact-and-dimension data model.
- DAX measures for calculating key performance indicators.
- Multiple visualisation types to explore different aspects of listening behaviour.
- Drill-down analysis using a Decomposition Tree.
- Key Influencers analysis to identify factors associated with listening activity.
- Smart Narrative for summarising analytical findings.

## Conclusion

This project demonstrates the use of Power BI, data modelling, DAX, and data visualisation to analyse music streaming activity. It provides an interactive view of listening trends, audience engagement, retention, and music performance across different dimensions.
