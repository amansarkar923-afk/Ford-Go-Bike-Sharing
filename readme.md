# 🚲 Ford GoBike Sharing System 

# 👨‍💻 Author
**Aman Sarkar**

## 📌 Project Overview

This project analyzes the **Ford GoBike Sharing System Dataset (2018)** to understand customer riding behavior, usage trends, station popularity, ride duration, and commuting patterns. The analysis was performed using **Python**, **Pandas**, and **Matplotlib** through Exploratory Data Analysis (EDA).

The objective of this project is to discover meaningful business insights that can help improve bike availability, customer experience, and operational planning.

---

# 🎯 Objectives

- Analyze bike-sharing usage patterns.
- Identify peak riding months, weekdays, and hours.
- Compare ride behavior between Subscribers and Customers.
- Discover the most popular start and end stations.
- Analyze ride duration distribution.
- Perform multivariate analysis to understand relationships between different variables.

---

# 📂 Dataset

The project consists of **12 CSV files**, representing monthly trip data for the year **2018**.

Each dataset contains information such as:

- Trip Duration
- Start Time
- End Time
- Start Station
- End Station
- User Type
- Bike ID
- Member Gender
- Member Birth Year
- Bike Share Program

---

# 🛠 Technologies Used

- VS Code
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

# 📊 Data Preparation

The following preprocessing steps were performed before analysis:

- Loaded all 12 monthly CSV files.
- Merged all datasets into a single DataFrame.
- Removed rows with missing station information.
- Converted `start_time` and `end_time` into datetime format.
- Created new columns:
  - Month
  - Month Name
  - Day
  - Weekday
  - Hour
  - Ride Duration (Minutes)

---

# 📈 Exploratory Data Analysis

## 1. Total Bike Rides

Calculated the total number of bike trips recorded during 2018.

---

## 2. Monthly Ride Distribution

Analyzed how bike usage changed across different months to identify seasonal trends.

### Insight

- Ride demand varies throughout the year.
- Some months show significantly higher bike usage than others.

---

## 3. User Type Distribution

Compared the number of rides taken by:

- Subscriber
- Customer

### Insight

- Subscribers account for the majority of bike trips.
- Customers represent a smaller portion of total rides.

---

## 4. Bike Share for All Program

Analyzed participation in the Bike Share for All program.

### Insight

- Most rides were not part of the Bike Share for All program.

---

## 5. Hourly Ride Distribution

Analyzed ride frequency during each hour of the day.

### Insight

- Two major demand peaks were observed:
  - Morning (around 8 AM)
  - Evening (around 5 PM)
- This indicates that many users rely on the service for daily commuting.

---

## 6. Weekday Ride Distribution

Compared bike usage across weekdays.

### Insight

- Weekday rides are generally higher than weekend rides.
- This further supports the commuting behavior of users.

---

## 7. Top 10 Start Stations

Identified the most frequently used pickup stations.

### Insight

- Certain stations consistently experience higher ride demand.
- These stations may require additional bike availability during peak hours.

---

## 8. Top 10 End Stations

Identified the most popular destination stations.

### Insight

- Popular destination stations indicate high-demand drop-off locations.
- These locations may require frequent bike redistribution.

---

## 9. Ride Duration Analysis

Converted trip duration from seconds into minutes and analyzed ride length.

### Insight

- Most bike rides are relatively short.
- A small number of extremely long rides (outliers) exist but do not represent typical usage.

---

# 📊 Multivariate Analysis

## 1. User Type vs Ride Duration

Compared average ride duration between Subscribers and Customers.

### Insight

- Customers generally take longer rides.
- Subscribers typically have shorter rides, indicating regular commuting behavior.

---

## 2. User Type vs Hour

Analyzed hourly ride patterns for different user types.

### Insight

- Subscribers have clear morning and evening peaks.
- Customers ride more evenly throughout the day.

---

## 3. Month vs User Type

Compared user types across different months.

### Insight

- Subscriber usage remains consistently high throughout the year.
- Customer rides vary depending on the month.

---

## 4. Weekday vs Hour (Heatmap)

Analyzed bike usage by both weekday and hour.

### Insight

- Weekday mornings and evenings show the highest ride activity.
- Weekend rides are distributed more evenly across daytime hours.
- This pattern strongly indicates commuter usage during weekdays.

---

## 5 .Top statio by User Type
 
Shows top 10 station with most popular among Subscribers

### Insight

- Subscribers and Customers do not always start their trips from the same stations.
- Subscribers tend to use stations located near business districts, office areas, and public transportation hubs,     
  suggesting that they primarily use the bike-sharing service for daily commuting.
- Customers are more likely to begin their rides from stations located near tourist attractions, parks,or recreational   areas, indicating leisure or occasional use.
- Understanding these differences helps the company allocate bikes more efficiently based on the type of users at different locations



---

# 📌 Key Business Insights

- Subscribers are the primary users of the Ford GoBike system.
- Bike demand peaks around commuting hours (8 AM and 5 PM).
- Weekday usage is significantly higher than weekend usage.
- Most rides are short, indicating bikes are primarily used for short-distance travel.
- Certain stations experience consistently high demand and may require better bike allocation.
- Customer rides generally last longer than Subscriber rides.
- Heatmap analysis reveals strong weekday commuting patterns.

---



# ▶️ How to Run the Project

1. Right click on the folder ford-go-bike sharing 



2. choose Open with code option


3. Open the Jupyter Notebook

4. Git link  [ https://github.com/amansarkar923-afk/Ford-Go-Bike-Sharing ]

# 📁 Project Structure

```
Ford-GoBike-Analysis/
│
├── data/
│   ├── January.csv
│   ├── February.csv
│   ├── ...
│   └── December.csv
│
├── analysis.ipynb
├── README.md
```

---




