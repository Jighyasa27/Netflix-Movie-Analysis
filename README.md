# 🎬 Netflix Movies Data Analysis Project

This project explores and analyzes a dataset of Netflix movies using Python and pandas. It focuses on visualizing movie popularity, vote averages, and genre trends, including categorizing movies based on their `Vote_Average` into qualitative groups like _not_popular_, _average_, and _popular_.

---

## 📌 Key Features

- ✅ Cleaned and explored movie data from Netflix
- ✅ Categorized movies using `Vote_Average` into labeled bins
- ✅ Analyzed popular genres and release year trends
- ✅ Created visualizations using Seaborn and Matplotlib
- ✅ Assigned color palettes for enhanced category understanding




## 📂 Dataset Overview

The dataset includes:
- `Title`
- `Release_Date`
- `Genre`
- `Popularity`
- `Vote_Count`
- `Vote_Average`

Source: Netflix movie metadata (source could be Kaggle or TMDB export)

---

## 🧠 Vote Category Binning

We categorized the `Vote_Average` into 4 bins:
- **not_popular**
- **below_avg**
- **average**
- **popular**

  

Using quantile-based binning:

```python
def categorize_col(df, col, labels):
    edges = sorted(set([
        df[col].min(),
        df[col].quantile(0.25),
        df[col].quantile(0.5),
        df[col].quantile(0.75),
        df[col].max()
    ]))
    
    if len(edges) - 1 != len(labels):
        labels = labels[:len(edges) - 1]
    
    df[col + '_Category'] = pd.cut(df[col], bins=edges, labels=labels, duplicates='drop')
    return df




📊 Visualizations
🎨 Bar plot of movies per Vote_Average_Category

📈 Trend line of releases over the years

🥧 Pie chart of top genres

🎨 Custom color palette used for categories:



python
Copy code
category_colors = {
    'not_popular': '#FF6B6B',
    'below_avg':  '#FFA94D',
    'average':     '#FFD43B',
    'popular':     '#69DB7C'
}


🚀 Technologies Used
Python 3.10+

pandas

matplotlib

seaborn

Jupyter Notebook




📁 Project Structure
bash
Copy code
netflix-analysis/
│
├── Netflix_Movie_Analysis.ipynb     # Main notebook with code & visuals
├── README.md                        # Project overview and documentation
├── data/
│   └── netflix_movies.csv           # Dataset used
└── images/
    ├── vote_category_chart.png
    └── genre_pie_chart.png


📌 How to Run
Clone this repo

Install requirements: pip install pandas matplotlib seaborn

Open the notebook: Netflix_Movie_Analysis.ipynb

Run all cells to reproduce results


✨ Future Work
Add sentiment analysis on movie reviews (if available)

Build a Streamlit dashboard for interactive exploration

Predict movie popularity using regression
