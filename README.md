📌 Netflix Movies & TV Shows — Exploratory Data Analysis (EDA)

This project analyzes Netflix’s global catalog of Movies and TV Shows to uncover insights into content trends, genre popularity, ratings, country-wise production, and how Netflix’s library evolved over the years.

Using a dataset of 8,800+ titles, I performed data cleaning, feature engineering, and exploratory data analysis with Python.

🔍 Objectives

Understand the distribution between Movies & TV Shows

Explore the most popular genres globally

Analyze how Netflix content has grown over time

Identify top content-producing countries

Study ratings and audience targeting

Visualize key trends using data storytelling

📁 Project Structure
netflix-eda-analysis/
│
├── data/
│   ├── netflix_titles.csv              # Raw dataset
│   └── .gitkeep
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb          # Day 1 & 2 – Cleaning, preprocessing
│   ├── 02_exploratory_analysis.ipynb   # Day 3 – EDA & visualizations
│   └── .gitkeep
│
├── visuals/                            # All exported plots
│   ├── movie_vs_tv_shows.png
│   ├── genre_distribution.png
│   ├── ratings_distribution.png
│   ├── country_production.png
│   ├── release_year_distribution.png
│   └── .gitkeep
│
├── src/                                # Helper functions (optional future)
│   └── .gitkeep
│
└── README.md                           # Project documentation

📊 Key Insights (Summary)
🎬 1. Movies vs TV Shows

Movies dominate the platform with 6131 titles

TV Shows are growing rapidly with 2676 titles

🎭 2. Most Popular Genres

Top categories:

International Movies – 2752

Dramas – 2427

Comedies – 1674

International TV Shows – 1351

Netflix heavily focuses on international and drama content.

🌍 3. Content Production by Country

Top contributors:

United States – 3689 titles

India – 1046 titles

United Kingdom – 804 titles

A large chunk labeled “Unknown” due to missing metadata

⭐ 4. Content Ratings

Most common ratings:

TV-MA (Mature Audience) – 3207

TV-14 – 2160

TV-PG, R, PG-13 follow

Netflix’s library skews toward teen & adult audiences.

📅 5. How Netflix Content Grew Over Time

A dramatic rise in releases after 2015.
Peak around 2018–2019, followed by a decline in 2020 due to COVID production delays.

This trend clearly shows Netflix’s expansion era.

📈 Visualizations

Below are some key visuals created during EDA:

🔹 Movie vs TV Shows

visuals/movie_vs_tv_shows.png

🔹 Genre Popularity

visuals/genre_distribution.png

🔹 Content Ratings

visuals/ratings_distribution.png

🔹 Country-wise Production

visuals/country_production.png

🔹 Release Year Trend

visuals/release_year_distribution.png

(You can embed them once the images are uploaded to GitHub)

🛠 Tech Stack & Libraries

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Git & GitHub

🚀 How to Run the Project

Clone the repository

git clone https://github.com/aditya003-aky/netflix-eda-analysis.git


Install the dependencies

pip install -r requirements.txt


Open the notebooks

jupyter notebook

📝 Future Work

Build an interactive dashboard (Power BI / Tableau)

Apply clustering to group similar titles

Build a recommendation system

Predict content trends using time-series models

👨‍💻 Author

Aditya Kumar Yadav
Data Analyst & AI/ML Enthusiast
📧 adityaraoadkd211@gmail.com
