# Steam Video Game Reviews: Player Satisfaction and Review Trends

## Project Overview

For my CMP262 Data Science Programming final project, I analyzed Steam game information and player reviews to see how game genre, playtime, and price relate to player recommendations. I also compared the most common words used in positive and negative English-language reviews.

The goal was to identify patterns that could be useful to an independent game development studio. I used Python in Jupyter Notebook to explore and clean the datasets, perform the analysis, and create charts to display the results.

After cleaning and merging the data, the final analysis included **30,039 player reviews across 2,862 games**.

## Dataset

The data comes from the [Steam Dataset 2025](https://github.com/vintagedon/steam-dataset-2025) project. I used two JSON files: one containing Steam application information and one containing player reviews. I filtered out DLC, demos, and other non-game applications, then merged game information with individual reviews using the `appid` field.

The datasets were collected in 2025, but the review timestamps include earlier years. This is a collected sample, not a random sample of all Steam reviews.

## Tools Used

- **Python and Jupyter Notebook:** Writing, running, and documenting the analysis.
- **pandas:** Importing, exploring, cleaning, merging, and aggregating data.
- **Matplotlib:** Creating the charts used to present results.
- **json and pathlib:** Reading JSON files and locating datasets.
- **re and collections.Counter:** Processing review text and counting word occurrences.

## Research Questions

1. How does player satisfaction differ across video game genres?
2. Is playtime associated with whether players recommend a game?
3. Does game price relate to positive recommendations?
4. Which words appear most frequently in positive and negative English reviews?

## Key Findings

- **Genre:** Among the ten most-reviewed genre labels, Casual had the highest positive recommendation rate (**77.63%**), while Free To Play had the lowest (**59.72%**).
- **Playtime:** Positive recommendation rates increased from **60.24%** for reviews written with under one hour played to **85.05%** for 20 to under 100 hours, then declined to **74.81%** for 100 or more hours.
- **Price:** For paid games with USD prices and at least five collected reviews, the mean game-level recommendation rates ranged from **75.18%** for games under $5 to **77.11%** for games priced at $30 or more. The difference was only **1.93 percentage points**.
- **Review text:** Of **15,567 English-language reviews** with text, the most frequent filtered word in positive reviews was **“fun” (3,622 occurrences)**, while **“play” (1,173 occurrences)** was most frequent in negative reviews. Some words appeared frequently in both groups.

These results describe associations in the sample. They do not establish that genre, playtime, or price causes player satisfaction. The text analysis compares word frequencies, not predictions from a sentiment model.

## Repository Files

| File | Description |
| --- | --- |
| `README.md` | Overview of the project, research questions, findings, and files. |
| `Steam Reviews Final Project.ipynb` | Complete Jupyter Notebook containing the exploratory analysis, data cleaning, Python code, charts, and explanations. |
| `Steam Reviews Final Project Summary.docx` | One-page summary covering the tools, questions, findings, recommendations, and future work. |
| `Steam Reviews Final Presentation.pptx` | Final presentation slides covering the four research questions and conclusions. |
| `steam_2025_5k-dataset-games_20250831.json` | Original Steam application metadata dataset. |
| `steam_2025_5k-dataset-reviews_20250901.json` | Original Steam player review dataset. |
| `steam_games_cleaned.csv` | Cleaned game metadata produced by the notebook. |
| `steam_reviews_games_cleaned.csv` | Cleaned and merged individual reviews with game metadata, produced by the notebook. |

## Running the Notebook

1. Download or clone this repository.
2. Make sure the two original JSON files are in the same folder as `Steam Reviews Final Project.ipynb`.
3. Open the notebook in Jupyter Notebook or JupyterLab with Python and the `pandas` and `matplotlib` packages installed.
4. Restart the kernel and run the cells in order. The notebook reads the original JSON files and writes the two cleaned CSV files to the working directory.

## Recommendations and Future Work

If I were presenting the findings to an independent game studio, I would recommend reviewing feedback from players with less than an hour of playtime, looking at negative reviews in context, and monitoring recommendation rates for relevant genres. I would also avoid assuming that higher prices lead to greater satisfaction because the price categories had similar averages.

In future work, I would like to examine common two-word phrases, use a context-aware sentiment analysis model, compare games within the same genre, and analyze a larger, more representative review sample.

## Source

[Steam Dataset 2025 by vintagedon](https://github.com/vintagedon/steam-dataset-2025)
