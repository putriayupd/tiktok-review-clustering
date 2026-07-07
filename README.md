# TikTok User Review Clustering Using K-Means and DBSCAN

This project analyzes user reviews of the TikTok application from the Google Play Store using Natural Language Processing (NLP) and unsupervised machine learning. The study compares **K-Means Clustering** and **DBSCAN** to identify common discussion topics and determine the most suitable clustering algorithm for customer review analysis.

---

## Project Overview

Millions of users leave reviews on the Google Play Store every day, providing valuable insights into user satisfaction and application performance. However, manually analyzing thousands of text reviews is inefficient.

This project applies text mining and clustering techniques to automatically group TikTok user reviews into meaningful clusters, helping identify common opinions, user experiences, and discussion topics.

---

## Objectives

- Collect TikTok user reviews from Google Play Store.
- Perform text preprocessing using NLP techniques.
- Convert text into numerical features using TF-IDF.
- Compare K-Means and DBSCAN clustering algorithms.
- Visualize review clusters using cluster plots and word clouds.
- Identify the best clustering method using Silhouette Score.

---

## Dataset

The dataset consists of **1,000 TikTok user reviews** collected from the Google Play Store using web scraping.

Dataset features include:

- Username
- Rating
- Review Date
- Review Text

After preprocessing, **977 valid reviews** were retained for analysis. :contentReference[oaicite:0]{index=0}

---

## Data Collection

User reviews were collected directly from the Google Play Store using the **google-play-scraper** library in Google Colab.

---

## Text Preprocessing

The following Natural Language Processing (NLP) steps were performed:

- Data Cleaning
- Case Folding
- Tokenization
- Stemming
- Stopword Removal
- TF-IDF Feature Extraction

These preprocessing steps transformed raw text into numerical vectors suitable for clustering analysis. :contentReference[oaicite:1]{index=1}

---

## Clustering Models

### K-Means Clustering

The optimal number of clusters was determined using:

- Elbow Method
- Silhouette Score

Results:

- Optimal K = **6**
- Silhouette Score = **0.1086**

---

### DBSCAN

DBSCAN clustering was evaluated using:

- Epsilon (ε) Optimization
- Minimum Samples Optimization

Results:

- Epsilon = **0.75**
- Minimum Samples = **14**
- Number of Clusters = **4**
- Silhouette Score = **0.0943**

---

## Model Comparison

| Model | Silhouette Score | Number of Clusters |
|--------|------------------|--------------------|
| K-Means | **0.1086** | **6** |
| DBSCAN | 0.0943 | 4 |

Based on the Silhouette Score, **K-Means outperformed DBSCAN** and was selected as the final clustering model. :contentReference[oaicite:2]{index=2}

---

## Visualization

The project includes multiple visualizations, including:

- Elbow Plot
- Cluster Plot
- Word Cloud for each cluster
- Word Frequency Analysis
- Cluster Distribution

These visualizations help interpret user discussion topics and understand similarities among reviews.

---

## Key Findings

The clustering results revealed several dominant discussion themes among TikTok users, including:

- General discussions about TikTok
- Positive user experiences
- Reviews containing words such as:
  - Good
  - Nice
  - Love
  - OK

The analysis indicates that most collected reviews express positive opinions toward the application. :contentReference[oaicite:3]{index=3}

---

## Business Impact

This project demonstrates how customer reviews can be transformed into actionable business insights by:

- Understanding customer feedback at scale.
- Identifying common user concerns and positive experiences.
- Supporting product improvement decisions.
- Assisting customer experience monitoring.
- Reducing manual review analysis through automated clustering.

---

## Technologies Used

- R
- RStudio
- Google Colab
- Google Play Scraper
- tidytext
- tm
- SnowballC
- TF-IDF
- K-Means Clustering
- DBSCAN
- ggplot2
- wordcloud

---

## Repository Structure

```
tiktok-review-clustering
│
├── README.md
├── data/
├── notebooks/
├── images/
├── reports/
├── presentation/
└── LICENSE
```

---

## Project Preview

This repository includes:

- Data Crawling Process
- Text Preprocessing Pipeline
- Elbow Plot
- Cluster Plot
- Word Clouds
- Model Comparison
- Final Clustering Results

---

## Key Takeaways

- Collected and processed over **1,000** TikTok user reviews.
- Applied end-to-end NLP preprocessing techniques.
- Converted text into numerical features using TF-IDF.
- Compared two unsupervised learning algorithms.
- Determined that **K-Means (Silhouette Score = 0.1086)** outperformed DBSCAN for clustering TikTok reviews.
- Generated interpretable customer insight through word clouds and cluster visualization.

---

## Author

**Putri Ayu Permata Dewi**

Business Statistics Graduate | Data Analyst | Machine Learning | Business Intelligence
