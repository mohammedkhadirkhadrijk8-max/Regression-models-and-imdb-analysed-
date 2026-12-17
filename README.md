# IMDB Movie Analysis

Explore movie data, text features and prediction models using IMDB movie metadata.

[Open in Google Colab](https://colab.research.google.com/github/mohammedkhadirkhadrijk8-max/Regression-models-and-imdb-analysed-/blob/main/Regression%20models.ipynb) · [View notebook](Regression%20models.ipynb)

## Running the notebook

Run the cells in order in a fresh Python runtime. The first section downloads the SMS Spam Collection for text classification. For movie regression, upload `IMDB_Movie_Data.csv` with these columns before running the data source cell.

- Runtime (Minutes)
- Votes
- Revenue (Millions)
- Metascore
- Director
- Rating

The notebook reads the file without replacing it. If absent, it generates a labeled synthetic demonstration in memory. Only use real data for project metrics. The regression pipelines learn missing-value replacements on the training split.
