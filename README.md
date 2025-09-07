[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/TnJIQ-Y6)
# Data Mining and Machine Learning Group Coursework
## Group Members

> [!IMPORTANT]
> Follow this format: `[Full Name] - @[GitHubUsername] - [HW Matriculation Number]`

1. Jeevesh Joshi - @JeeveshJoshi - H00436050
2. Dhruv Gor - @Dhruvgor - H00483039
3. Aman Singh - @AmanSingh996 - H00481344
4. Shivani Saudagar Sawant - @shivani050 - H00478388
5. Pavana Ramappa Gatnur - @Pavanarg12 -H00478222

## Initial Project Proposal
We are trying to predict the revenue earned by a movie based on various factors available in public dataset like director name, cast, production_company, vote_count etc.

### [MSc Students Only] Research objectives

> [!IMPORTANT]
> How accurately can movie revenues be predicted using machine learning models based on features such as budget, genre, cast, runtime, and production-related metadata?
>  The goal of the project is to predict the movie revenue based on the different features.
> Our Hypothesis:
> Hypothesis 1: 
    Budget Correlation with Revenue [1, 6] The budget of a movie will have the highest
    positive correlation with its revenue compared to other features such as runtime, genre, or ratings.
> Hypothesis 2: 
    Combining Numerical and Categorical Features [2, 4] Machine learning models
    utilizing both numerical and categorical features (e.g., budget, genre, and production company) will
    perform significantly better in predicting revenue than models using only numerical features.
> Hypothesis 3: 
    Audience Ratings and Revenue [3, 12]The inclusion of audience ratings (e.g., IMDb
    scores and vote counts) will significantly improve the accuracy of revenue predictions.

-

### Source of Datasets
1. IMDb Rating, https://www.kaggle.com/datasets/danielgrijalvas/movies, CC0: Public Domain
2. IMDb 5000+ Movies & Multiple Genres Dataset, https://www.kaggle.com/datasets/rakkesharv/imdb-5000-movies-multiple-genres-dataset, CC0: Public Domain
3. IMDB 5000 Movie Dataset, https://www.kaggle.com/datasets/carolzhangdc/imdb-5000-movie-dataset, https://opendatacommons.org/licenses/dbcl/1-0/
4. Top 500 Movies by Production Budget, https://www.kaggle.com/datasets/mitchellharrison/top-500-movies-budget.
5. TMDB 5000 Movie Dataset, https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?select=tmdb_5000_credits.csv.
6. TMDB 5000 Movie Dataset, https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?select=tmdb_5000_movies.csv.

### Milestones
1. Milestone 1(1st Oct-10th Oct): Project Topic, Direction, and Questions.
2. Milestone 2(15th Oct-18th Oct): Data Analysis and Exploration.
3. Milestone 3(21st Oct-3rd Nov): Clustering.
4. Milestone 4(7th Nov-15th Nov): Machine Learning Models.
5. Milestone 5(18th Nov-22nd Nov): Neural Networks.


## Installing the project
Installion List:
1. Install Python 3.8 or higher.
2. Install dependencies using pip:
---bash pip install jupyter
---bash pip install pandas numpy matplotlib seaborn scikit-learn xgboost tensorflow

## Data Preparation Pipeline
1. Load Data
    Read the raw data into a Python environment using pandas.
2. Clean Data
    Drop columns with excessive nulls.
    Fill missing values using mean/median/mode.
    Removal of duplicate rows.
3. Preprocess Data
    Standarized Numerical features.
    Encode categorical variables using one-hot encoding.
    Split the dataset into training and testing sets.

## Coursework Requirements

### R2. Data Analysis and Exploration
    Dropped null values.
    Fixed missing values by filling mean, median and mode.
    EDA performed to find various insight like, top 10 production companies, average revenue by genre, top 10 most popular genres.
    Visualized the graphs for these investigations.


### R3. Clustering
    Implemented k-means Clustering to find relationship between various pair of features.
    Evaluated the clustering itself using silhouette score
    Agglomerative clustering also explored on data features.

### R4.	Baseline Training and Evaluation Experiments
    Experimented and played with various machine learning models to predict the revenue of the movie.
    1. K-Nearest Neighbour
    2. Decision Tree
    3. Random Forest
    4. xgboost
    Performed Evaluation comparison between the results of these experiments by using evaluation metrics.
    Evaluation metrics used are R2, MSE, MAE, RMSE.


### R5. Neural Networks
     Implemented and experimented with Neural Networks on our final dataset to find better prediction. 
     Used Evaluation metrics like R2 score, Mean absolute Error, Mean Squared Error and Root Mean Squared Error to check how better the MLP model is predicting on the dataset.
     Experimented GridSearchCV for finding the best set of hyperparameters for the mlp model.
     
     
