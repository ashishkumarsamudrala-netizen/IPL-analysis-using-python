# 🏏 IPL Cricket Data Analysis Using Python

## 📌 Project Overview

Cricket is not just a game of numbers; it is a game of strategy, performance, consistency, and decision-making.

This project focuses on analysing the Indian Premier League (IPL) using Python to uncover meaningful insights from historical match-level and ball-by-ball cricket data.

The objective is to go beyond basic statistics and understand how teams perform across seasons, how toss decisions influence match outcomes, which players contribute most to batting and bowling, and how IPL matches are distributed geographically across India.

Using Python-based data analysis, exploratory data analysis (EDA), statistical calculations, and visualisations, this project transforms raw cricket data into meaningful insights.

---

## 🎯 Project Objectives

The primary objectives of this project are:

- Analyse IPL match trends and performance across different seasons.
- Identify the most successful teams based on total match victories.
- Understand the relationship between toss decisions and match outcomes.
- Identify top-performing batsmen based on total runs and strike rate.
- Evaluate bowlers using wickets, economy rate, and dot-ball percentage.
- Analyse changes in average runs scored per match across seasons.
- Examine the seasonal performance trends of leading batsmen.
- Visualise the geographical distribution of IPL matches across Indian cities.
- Extract meaningful insights from cricket data to support analytical decision-making.

---

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Python | Core programming and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Folium | Interactive geographical mapping |
| Jupyter Notebook | Writing and executing analysis |

---

## 📂 Dataset Description

The project uses two datasets:

**1. matches.csv**

Contains match-level information, including:
- Match ID
- Season
- City
- Teams participating
- Toss winner
- Toss decision
- Match winner
- Match result
- Winning margin

**2. deliveries.csv**

Contains ball-by-ball information, including:
- Match ID
- Batsman
- Bowler
- Runs scored by batsman
- Total runs
- Ball number
- Wicket information

These datasets provide two different levels of analysis:

- Match-level analysis helps understand team performance and match outcomes.
- Ball-level analysis provides detailed insights into individual batting and bowling performances.

---

## 🔍 Project Workflow

### 1. Data Loading & Initial Exploration

- Imported the required Python libraries.
- Loaded the match-level and ball-by-ball datasets using Pandas.
- Examined the first few records using `head()`.
- Checked dataset structure using `info()`.
- Used `describe()` to understand numerical distributions.
- Examined dataset dimensions using `shape`.

### 2. Feature Engineering

Created additional analytical columns to improve the depth of analysis.

**Match-level feature engineering:**
- `win_by_runs`: Identifies the winning margin for matches won by runs.
- `win_by_wickets`: Identifies the winning margin for matches won by wickets.
- `is_no_result`: Identifies matches recorded as having no result.
- `toss_winner_match_winner`: Checks whether the toss-winning team also won the match.

**Ball-level feature engineering:**
- `is_boundary`: Identifies boundaries (4s and 6s).
- `is_dot_ball`: Identifies deliveries resulting in zero total runs.
- `is_single`: Identifies singles.
- `is_double`: Identifies doubles.
- `is_triple`: Identifies triples.
- `is_wicket_ball`: Identifies deliveries recorded as wicket deliveries.
- `over`: Extracts the over number from the ball column.

### 3. Match-Level Exploratory Data Analysis

Analysed team and match performance through the following questions:

- How many matches were played in each IPL season?
- Which teams have recorded the highest number of victories?
- Does winning the toss increase the probability of winning the match?
- What is the distribution of different match result types?
- How do team victories vary across different IPL seasons?

Visualisations included:
- Matches played per season.
- Top 10 most successful IPL teams.
- Toss winner versus match winner.
- Distribution of match result types.
- Season-wise team victory analysis.

### 4. Player Performance Analysis

**Batting Analysis**

Evaluated batting performance using:
- Total runs scored by each batsman.
- Balls faced.
- Batting strike rate.
- Boundary counts.
- Top batsmen based on total runs.

Strike rate was calculated using:

`Strike Rate = (Total Runs / Balls Faced) × 100`

Also applied a minimum balls-faced threshold of 500 to make player comparisons more meaningful.

**Bowling Analysis**

Evaluated bowling performance using:
- Total wickets recorded.
- Runs conceded.
- Economy rate.
- Dot-ball percentage.

Economy rate calculation used in the notebook:

`Economy Rate = (Runs Conceded / Balls Bowled) × 6`

Dot-ball percentage:

`Dot Ball Percentage = (Dot Balls / Total Balls) × 100`

Visualisations were created to compare leading wicket-taking bowlers.

### 5. Advanced Analysis: Combining Match-Level and Ball-Level Data

Merged the two datasets using the match ID.

This allowed match-level information such as season, winner, and toss decision to be analysed alongside ball-by-ball scoring information.

The combined dataset was used to explore:

- Average runs scored per match across IPL seasons.
- Total runs scored according to toss decisions.
- Seasonal run-scoring trends of the top five batsmen.
- How individual batting performances change across seasons.

### 6. Geographical Analysis

Used Folium to create an interactive map of India showing the geographical distribution of IPL matches.

The analysis involved:
- Grouping matches by city.
- Calculating the number of matches hosted in each city.
- Assigning geographical coordinates to recognised cities.
- Representing match distribution through circle markers.
- Using marker sizes to indicate the relative number of matches.

This provides a geographical perspective on IPL hosting patterns.

---

## 📊 Key Insights & Findings

The following insights were identified through the analysis:

### 1. Team Performance
- Certain IPL teams have consistently outperformed others across multiple seasons.
- Team performance varies from season to season, reflecting changes in team composition, strategy, and playing conditions.
- Historical victories provide a useful way to understand team consistency.

### 2. Toss Impact
- Winning the toss does not guarantee winning the match.
- The toss decision provides strategic flexibility, but match outcomes also depend on team strength, pitch conditions, and execution.
- The decision to bat or field first should be considered alongside match conditions.

### 3. Batting Performance
- The highest run scorer is not necessarily the most efficient batsman.
- Strike rate provides additional context beyond total runs.
- Evaluating batsmen using both runs and strike rate gives a more balanced understanding of performance.
- Applying a minimum balls-faced threshold helps avoid misleading comparisons based on small samples.

### 4. Bowling Performance
- Wicket count alone does not provide a complete picture of bowling effectiveness.
- Economy rate and dot-ball percentage provide additional information about a bowler's ability to restrict scoring.
- A bowler can contribute significantly by controlling runs even without taking many wickets.

### 5. Seasonal Trends
- Average runs per match show an increasing trend across the seasons analysed.
- Top batsmen demonstrate different performance patterns across seasons.
- Analysing player performance season by season helps identify consistency and changes in scoring contribution.

### 6. Geographical Distribution
- IPL matches are concentrated in major Indian cities.
- The geographical map highlights the distribution of match-hosting locations.
- Match-hosting patterns provide an additional perspective on the geographical reach of the tournament.

---

## 📈 Visualisations Included

The project includes the following visualisations:

1. Number of matches played per season.
2. Top 10 most successful IPL teams.
3. Toss winner versus match winner.
4. Distribution of match result types.
5. Top 10 batsmen by total runs.
6. Top 10 bowlers by wickets.
7. Average runs per match across seasons.
8. Total runs based on toss decisions.
9. Season-wise performance of the top five batsmen.
10. Interactive geographical distribution of IPL matches across India.

---

## 💡 Business & Analytical Value

Although this project focuses on cricket, the analytical approach is applicable to real-world data analytics.

The project demonstrates how raw data can be converted into useful information by:

- Identifying performance patterns.
- Comparing entities using multiple metrics.
- Understanding relationships between different variables.
- Analysing trends over time.
- Using visualisations to communicate findings.
- Combining multiple datasets to generate deeper insights.

The key learning from this project is that data analysis is not just about creating charts or calculating totals. It is about asking meaningful questions, selecting the right metrics, and interpreting the results to understand what is happening and why.

---

## 🏁 Conclusion

This IPL Cricket Data Analysis project provided an opportunity to explore real-world sports data using Python and develop an end-to-end analytical workflow.

By analysing match-level and ball-by-ball data, the project explored team performance, toss impact, batting efficiency, bowling effectiveness, seasonal scoring patterns, and geographical match distribution.

One of the major takeaways was that individual performance cannot be evaluated using a single metric. For example, total runs alone do not explain batting efficiency, just as wickets alone do not completely represent bowling effectiveness.

Combining multiple performance indicators provides a more meaningful understanding of the game.

Overall, this project strengthened my practical understanding of:

- Python programming for data analysis.
- Data cleaning and exploration.
- Feature engineering.
- Exploratory Data Analysis (EDA).
- Grouping, aggregation, and data merging.
- Statistical calculations.
- Data visualisation using Matplotlib and Seaborn.
- Interactive geographical visualisation using Folium.
- Extracting insights and communicating analytical findings.

This project demonstrates my ability to approach a dataset systematically, investigate analytical questions, and transform raw data into meaningful insights.

---

## 💻 How to Download & Run This Project

Follow these steps to download and run the project on your local machine.

### Step 1: Download the Repository

Option 1: Download ZIP

1. Open this GitHub repository.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.

Option 2: Clone using Git

Open your terminal or command prompt and execute:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd YOUR_PROJECT_FOLDER
```

### Step 2: Install Python

Download and install Python from:

https://www.python.org/downloads/

Python 3 is required to execute the notebook.

### Step 3: Install Required Libraries

Run the following command in your terminal:

```bash
pip install numpy pandas matplotlib seaborn folium jupyter
```

### Step 4: Arrange the Project Files

Make sure your project folder contains the following files:

```text
IPL-Cricket-Analysis/
│
├── ipl cricket analysis.ipynb
├── matches.csv
├── deliveries.csv
└── README.md
```

**Important:** The CSV files must be placed in the same directory as the notebook because the notebook loads them using their filenames.

### Step 5: Launch Jupyter Notebook

Run:

```bash
jupyter notebook
```

Open the `ipl cricket analysis.ipynb` file from the Jupyter interface.

### Step 6: Execute the Notebook

- Select the notebook.
- Execute the cells sequentially.
- Make sure both CSV datasets are available.
- Review the analysis, charts, and results.

The interactive Folium map can be viewed in the notebook output or saved separately as an HTML file.

---

## 📌 Future Improvements

Some potential improvements to extend this project include:

- Analyse player performance under different match conditions.
- Compare batting performance while chasing versus batting first.
- Analyse powerplay, middle-over, and death-over performance.
- Compare team win percentages across seasons.
- Evaluate batting and bowling performance using more precise cricket-specific metrics.
- Build an interactive dashboard using Power BI or Streamlit.
- Develop predictive models to estimate match outcomes.

---

## 👨‍💻 Project Information

**Project:** IPL Cricket Data Analysis Using Python

**Domain:** Sports Analytics

**Programming Language:** Python

**Environment:** Jupyter Notebook

**Analysis Type:** Exploratory Data Analysis (EDA)

**Visualisation Tools:** Matplotlib, Seaborn, Folium

**Datasets:** matches.csv and deliveries.csv

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**ASHISH KUMAR SAMUDRALA**
