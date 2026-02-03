# Movie Recommendation System

## Project Overview
This project implements a Content-Based Movie Recommendation System using Python. 
The system recommends movies similar to a user-selected movie based on content features.

## Dataset
The dataset contains information such as:
- Movie ID
- Title
- Genres
- Overview

Missing values were handled appropriately to ensure smooth text processing.

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Google Colab

##  Methodology
1. Selected important features (genres, overview)
2. Combined text features into a single column
3. Converted text to vectors using CountVectorizer
4. Calculated similarity using Cosine Similarity
5. Recommended top similar movies based on user input


##  Output
The system displays a list of movies similar to the entered movie.

# Author
Anusree p
