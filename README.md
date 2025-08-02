# Sentiment Analysis of Twitter Airline Data  
**Internship Task 4 - Prodigy Infotech**

---

## Project Overview

This project analyzes sentiment patterns in social media data related to US airlines. Using the Twitter US Airline Sentiment dataset, the goal is to understand public opinions and attitudes toward different airlines by performing text preprocessing, sentiment distribution analysis, and visualization through word clouds.

---

## Dataset

- Source: [Twitter US Airline Sentiment on Kaggle](https://www.kaggle.com/crowdflower/twitter-airline-sentiment)  
- File used: `Tweets.csv`

---

## What Has Been Done

- **Data Cleaning:** Removed URLs, special characters, and converted text to lowercase for consistent analysis.
- **Sentiment Distribution:** Visualized the number of positive, neutral, and negative tweets to understand the overall sentiment.
- **Word Cloud Visualizations:** Generated word clouds for general tweets and specifically for negative sentiment tweets to highlight common words and topics.

---

## Visualizations

### Sentiment Distribution

![Sentiment Distribution](screenshots/Sentiment_distribution.png)

---

### Word Cloud of Tweets

![Word Cloud of Tweets](screenshots/WordCloud_Tweets.png)

---

### Word Cloud of Negative Tweets

![Word Cloud of Negative Tweets](screenshots/Negative_Tweets.png)

---

## How to Run

1. Clone the repository  
```bash
git clone https://github.com/YOUR_USERNAME/sentiment-analysis-task4.git
cd sentiment-analysis-task4


2.Install dependencies

bash
Copy
Edit
pip install -r requirements.txt
Run the analysis script

bash
Copy
Edit
python sentiment_analysis.py
Tools & Libraries Used
Python 3

Pandas for data manipulation

Matplotlib & Seaborn for plotting

WordCloud & NLTK for text visualization and preprocessing

Author
Uzain Mohid — Prodigy Infotech Internship Task 4 Submission

Contact
Email: uzainmohid@gmail.com
