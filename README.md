# Apple Product Sentiment Analysis Using NLP

## Project Overview
This project analyzes customer reviews of Apple products using Natural Language Processing (NLP) techniques.

It uses Python, Pandas, and the NLTK VADER Sentiment Analyzer to calculate sentiment scores and classify customer reviews as positive or negative.

## Objectives
- Analyze customer feedback.
- Perform text data processing.
- Understand sentiment analysis using NLP.
- Calculate compound sentiment scores.
- Classify reviews into positive and negative categories.
- Summarize customer sentiment.

## Technologies Used
- Python
- Pandas
- NLTK
- VADER Sentiment Analyzer
- Jupyter Notebook

## Project Workflow
1. Load customer reviews from a text file.
2. Convert reviews into a Pandas DataFrame.
3. Select 40 customer reviews.
4. Initialize the VADER sentiment analyzer.
5. Calculate compound sentiment scores.
6. Classify reviews as positive or negative.
7. Count positive and negative reviews.
8. Calculate the percentage of positive feedback.

## Results

Based on the 40 reviews analyzed in this notebook:

- Positive Reviews: 24
- Negative Reviews: 16
- Positive Feedback: 60%

## Installation

Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/apple-product-sentiment-analysis.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Download the required NLTK VADER lexicon if it is not already installed:

```python
import nltk
nltk.download('vader_lexicon')
```

## Applications
- Customer feedback analysis
- Product review analysis
- Brand reputation monitoring
- Business intelligence
- Customer satisfaction analysis

## Limitations
- Uses only 40 reviews.
- Uses VADER lexicon-based sentiment analysis.
- Classifies only positive and negative sentiment.
- Results depend on the selected sample of reviews.

## Future Improvements
- Analyze a larger customer review dataset.
- Include neutral sentiment classification.
- Visualize sentiment distribution.
- Compare VADER with machine learning models.
- Develop an interactive sentiment analysis dashboard.

## Author
**Someshwar Kongari**

Aspiring AI/ML Engineer | Data Science | Generative AI | Python

## Topics
python, sentiment-analysis, nlp, nltk, vader, pandas, machine-learning, data-science
