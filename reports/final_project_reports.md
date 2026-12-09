# BAN 6003 FInal Project: Movies and Audience Ratings
# Grace Wimer
# BAN 6003-ON1
# December 8th 2026

# Executive summary
The project reviews movie data to see what factors could be related to higher audience ratings. The main goal was to identify what characteristics would explain the reason why some movies have higher ratings than others.

The final ABT has 9.082 movies and 32 columns. After cleaning and preparing the data, 1,300 movies were included in the analysis. 510 had high user ratings and 790 had low user ratings.

The analysis included data cleaning, combining, SQL work, and preparing the final dataset. The analysis looks at characteristics like genre, release year, runtime, budget, and language. The results give a picture for which characteristics have relation to higher ratings.

# Business problem and analytical question
The specific business question that was looked at was what factors are associated with higher user ratings? 

The reason I chose to look at this is because I wanted to look at what causes movies reviews to differ. There is a wide range of characteristics that can make an impact in the ratings but I wanted to dive into seeing what characteristics I thought would make a difference. Looking at this information can help businesses improve or make informed decisions on future movies.

# Data source and raw data description
For this project five datasets were used to review ratings and movie details. The datasets were loaded into Python with the use of pandas and those datasets included: credits, keywords, links, movies, and ratings. The credits_curated.csv dataset has cast and crew details, the keywords_curated.csv dataset has keywords that relate to the movies, the link.csv dataset has the identifiers to connect movie records with external movie datasets, the movies_metadata.csv dataset has general information about the tacos, and lastly the ratings.csv dataset has the detains on the ratings. All of these details will help with Identifying what characteristics impact movie ratings.

# Data profiling summary
The datasets that were reviewed to check their size, missing values, structure, and duplicate records. They range from 9,082 and 99,810 rows wihich contained 2 and 21 columns. The review found missing information for four of the datasets. Keywords had the most missing values. There were no duplicate rows. Doing this has helped identify issues and see what needed to be reviewed first.

# Cleaning and transformation summary
I cleaned and prepared the dataset before I combined then in my final ABT. The dublicates were checked and the final ABT did not include duplicate movie ID's. I reviewed the missing values as well and did not fill the values in with incorrect information. 

I reviewed the data types and made changes when needed when it came to numeric values, categories, and dates. I converted the text fields for genres into lists and then created the primary genre and release year variables. Additional variables that were in the final ABT were has_revenue, high_user_rating, and rating_target_eligible. The ratings were grouped by movieId and in order to be used there had to be at least 20 ratings. For the ratings to be considered high they had to have a 3.75 or higher. Making these changes helped create a consistent dataset.

# Integration, database, SQL and ABT construction
The project combines five  datasets, those being: credits, keywords, links, movies, and ratings. The links dataset had movie ID's connected with external identifiers which is why records were matched correctly. Ratings were grouped by MovieId before it was joined to make sure there were no duplicates. My final ABT has 9,082 rows and 32 columns and each row is a representation of one movie. The key is movieId and has additional identifiers like tmdbId and imdb_id. My final check confirms 9,082 movie ID's and no duplicaes. The completed ABT has the information to analyze what factors are associated with higher audience ratings.

# Data dictionary and final ABT checks
For the data dictionary it documented all of the 32 columns in my final ABT which included the meanings and data types. The final check confirmed the 9,082 movie ID's and no duplicates. The missing values were looked at which had 35 missing genres and 761 missing keywords. The target variable which was high_user_rating had 1,300 eligible movies, 510 with a high rating and 790 with a low rating. The leftover 7,782 movies were left out since they did not meet the minimum amount of ratings. Audience rating summaries and post release information were left out to reduce the chance of a data leak. The eligibile data was split 80/20 for a train/test split. This resulted in 1,040 training movies and 260 testing movies.

# Modeling or analytical method
I used a binary classification approach when looking at the movie characteristics and which ones impacted higher ratings. A logistic regression was used to predict high_user_rating, a 1 represented a high rating and a 0 represented a low rating. The explanatory variables were runtime, release year, genre, budget, and language. The numeric values were prepared with a median imputation and scaling and the categorical variables were impoted and converted with a one-hot encoding. The data set was split into 80% training and 20% testing with a stratified split to balance the high and low ratings.

# Results and business interpretation
My logistic regression had a 66.92% accuracy when it came to predicting high and low ratings. The model was best at finding low ratings, having an 80% recall. The high ratings had a 46% recall. My results would suggest that some of the factors can have a part in predicting the ratings but the model was not very successful in finding the high ratings. Businesses and companies can use this information as a place to start when it comes to understanding the preferences but more information should be looked into deeper.

# Limitations, ethics and responsible use
A limitation for this project was that the model had 5 predictors to look at while others could be used such as marketing and demographics. With the model only having a 66.92% accuracy we can see that some of the predictions are not correct. I think that the ratings are going to have biases when it comes to genres and languages. The results from this project should only be a starting point and a business should not rely on the information.

# Business recommendations
My business recommendation is that in the movie industry can use the rating to have a better understanding of what the audience prefrences are. Based on the results of this project, runtime, release year, genre, budget, and language can all play a role in the movie ratings. I would use the results as a place to start and continue researching. I think that a future analysis should add more factors such as marketing and demographics.

# AI Disclosure
AI was used to assist with debugging python code and troubleshooting coding errors. I used AI to help with formatting and organizing my report.