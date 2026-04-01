# MongoDB — One Piece TCG Analysis

Data collection and analysis of One Piece Trading Card Game cards
using web scraping, MongoDB Atlas, and Python.

Developed as part of the Master's in Data Science at
Universidad Complutense de Madrid.

## Structure

### 1. Data Collection (mongoDB_scraping_optcg.ipynb)
- Web scraping of card data from the official One Piece TCG source
- Data cleaning and formatting
- Export to JSON format

### 2. Analysis (onepiece_tcg_mongodb_analysis.ipynb)
- Data loading into MongoDB Atlas using PyMongo
- NoSQL querying and aggregation pipelines
- Exploratory data analysis on card attributes
- Data visualization

## Files
- `onepiece_cards.json` — scraped dataset (cards, attributes, rarities)
- `mongoDB_scraping_optcg.ipynb` — scraping pipeline
- `onepiece_tcg_mongodb_analysis.ipynb` — analysis notebook

## Tools
Python · PyMongo · MongoDB Atlas · pandas · BeautifulSoup ·
matplotlib · Google Colab

## Note
MongoDB credentials are not included. Replace the `MONGO_URI`
variable in the analysis notebook with your own Atlas connection string.
