# Predict IMDB movie rating

Project inspired by Chuan Sun [work](https://www.kaggle.com/deepmatrix/imdb-5000-movie-dataset) without Scrappy

Main question : How can we tell the greatness of a movie before it is released in cinema?
# 🎬 Predict IMDb Movie Rating

## ❓ Main Question
**How can we tell how good a movie will be before it is released in cinemas?**

## 📌 Objective
Collect movie data from the web, turn it into a clean dataset, and analyze which factors (cast, director, budget, genre, awards) relate to a movie's IMDb rating.

## 📂 Data Sources
- **IMDb** – cast, directors, production companies, awards, genres, description, IMDb rating
- **The Numbers** – movie budgets and worldwide gross

## 🛠 Tools Used
Python • Pandas • NumPy • Matplotlib • JSON • Jupyter Notebook

## ⚙️ Project Workflow

### Part 1 – Data Collection & Parsing
- **`parser.py`** – scrapes and parses movie data from IMDb and The Numbers
- **`imdb_movie_content.py`** – extracts detailed movie content (cast, directors, awards, etc.)
- Output saved as JSON files: `movie_budget.json`, `genre.json` and `movie_contents.json`

To create the movie_contents.json file:
```bash
python3 parser.py nb_elements
```

### Part 2 – Data Wrangling & Transformation
- Loaded the JSON files into Pandas DataFrames
- Handled missing values and fixed data types (e.g. budget and gross as numbers)
- Merged the movie content, budget and genre data into one dataset
- Created new features such as profit and genre categories

### Part 3 – Exploratory Data Analysis
**`Exploration.ipynb`** – studies correlations between variables, for example:
- Are **movie awards** correlated with **worldwide gross**?
- Does a well-liked movie also have a well-liked **cast**?
- How do **budget** and **genre** relate to IMDb rating?

## 📊 Key Insights
- Movies with more **awards and nominations** tend to have higher IMDb ratings
- A **bigger budget** does not always mean a higher rating
- **Cast and director popularity** show a positive relationship with movie ratings
- Some **genres** (e.g. drama, documentary) score higher on average than others

## 📁 Files
| File | Purpose |
|------|---------|
| `parser.py` | Scrapes and parses movie data |
| `imdb_movie_content.py` | Extracts IMDb movie details |
| `movie_budget.json` | Budget & gross data |
| `genre.json` | Genre data |
| `Exploration.ipynb` | Data wrangling & analysis notebook |

## 🙏 Credits
Project inspired by Chuan Sun's IMDb movie data work, rebuilt without Scrapy.

## 🚀 Next Steps
- Build regression models (Linear Regression, Random Forest) to predict IMDb rating
- Add NLP on movie descriptions to improve predictions
## First Part - Parsing data

The first part aims to parse data from the imdb and the numbers websites : casting information, directors, production companies, awards, genres, budget, gross, description, imdb_rating, etc.  
To create the movie_contents.json file :  
``python3 parser.py nb_elements``  

## Second Part - Data Analysis

The second part is to analyze the dataframe and observe correlation between variables. For example, are the movie awards correlated to the worlwide gross ? Does the more a movie is a liked, the more the casting is liked ? 
See the jupyter notebook file.  

![Correlation Matrix]

As we can see in the pictures above, the imdb score is correlated to the number of awards and the gross but not really to the production budget and the number of facebook likes of the casting.  
Obviously, domestic and worlwide gross are highly correlated. However, the more important the production budget, the more important the gross.  
As it is shown in the notebook, the budget is not really correlated to the number of awards.  
What's funny is that the popularity of the third most famous actor is more important for the IMDB score than the popularity of the most famous score (Correlation 0.2 vs 0.08).  
(Many other charts in the Jupyter notebook)

## Third Part - Predict the IMDB score

Machine Learning to predict the IMDB score with the meaningful variables.  
Using a Random Forest algorithm (500 estimators). 
![Most important features]

