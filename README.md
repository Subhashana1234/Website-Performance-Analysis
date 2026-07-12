
## 📌 Project Overview
This project analyzes website performance using Google Analytics data. The objective is to understand user behavior, traffic sources, engagement, and website performance through data cleaning, exploratory data analysis (EDA), and visualizations.

The project answers several business questions related to website traffic and user engagement using Python and Google Colab.

## 🎯 Business Questions

This analysis answers the following questions:

- What patterns or trends can be observed in website sessions and users over time?
- Which marketing channel brings the highest number of users?
- Which channel has the highest average engagement time?
- How does engagement rate vary across different traffic channels?
- Which channels generate more engaged sessions than non-engaged sessions?
- During which hours does each channel receive the highest traffic?
- Is there a relationship between website sessions and engagement rate over time?

---

## 📂 Dataset

The dataset is exported from **Google Analytics** and contains information such as:

- Channel Group
- Date & Hour
- Users
- Sessions
- Engaged Sessions
- Average Engagement Time
- Engagement Rate
- Events per Session
- Event Co

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Imported CSV dataset
- Converted the first row into column headers
- Renamed columns
- Converted DateHour to datetime format
- Converted numerical columns to numeric data types
- Created an Hour column for time-based analysis
- Performed data validation and descriptive statistics

---

## 📊 Visualizations

### 📈 Sessions and Users Over Time
Analyzes how website sessions and users change over time.

### 👥 Total Users by Channel
Compares the total number of users across traffic channels.

### ⏱ Average Engagement Time by Channel
Shows average user engagement time for each marketing channel.

### 📦 Engagement Rate Distribution
Compares engagement rates using boxplots.

### 📊 Engaged vs Non-Engaged Sessions
Analyzes the difference between engaged and non-engaged sessions.

### 🔥 Traffic by Hour and Channel
Visualizes hourly traffic patterns using a heatmap.

### 📉 Engagement Rate vs Sessions Over Time
Compares engagement rate with website sessions over time.

Open the notebook in Jupyter Notebook or Google Colab.


## 📈 Key Insights

- Website traffic changes throughout the day with noticeable peak periods.
- Organic Social and Direct channels contribute a significant portion of users.
- Engagement time varies considerably across marketing channels.
- Engagement rate differs between channels, highlighting opportunities for optimization.
- Heatmap analysis identifies the busiest hours for each traffic source.
- Comparing sessions and engagement rate helps evaluate traffic quality, not just quantity.

## 💡 Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis (EDA)
- Data Visualization
- Time Series Analysis
- Business Insight Generation
- Google Analytics Data Analysis
- Python Programming

## 📚 Libraries

- pandas
- numpy
- matplotlib
- seaborn

If you found this project useful, consider giving it a ⭐ on GitHub!
