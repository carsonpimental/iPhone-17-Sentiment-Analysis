# Reddit Sentiment Analysis of iPhone 17

## Overview

This project analyzes public sentiment surrounding the iPhone 17 by examining Reddit discussions in the weeks following the product’s release. Using natural language processing (NLP) techniques, we quantify sentiment, identify high-engagement discussion themes, and translate unstructured user feedback into actionable product and business insights.

Rather than relying on surveys or controlled feedback channels, this analysis leverages organic online conversations to capture authentic consumer reactions related to product features, durability, and purchase experience.

---

## Business Motivation

Consumer perception plays a critical role in the success of major consumer technology releases. Understanding what users praise, criticize, and repeatedly discuss can help organizations:

* Identify product features driving positive engagement
* Detect recurring pain points and reputational risks
* Improve future product design and customer experience
* Align marketing strategy with consumer priorities

This project aims to provide a structured, data-driven view of how the iPhone 17 is perceived in real-world discussions.

---

## Research Questions

This analysis focuses on three core questions:

* What topics dominate Reddit discussions about the iPhone 17?
* Which features generate the strongest positive sentiment and engagement?
* What recurring complaints drive negative sentiment and pose risks to customer satisfaction?

---

## Data Collection

### Source

* Reddit posts collected using the **PRAW API**

### Scope

* Approximately 2,600 posts
* Posts mentioning “iPhone 17”
* Data collected from multiple high-activity subreddits, including:
  * iPhone
  * iPhone17
  * iPhone17Pro
  * iPhoneography
  * iOSsetups
  * ATT

Non-English and duplicate posts were removed to ensure sentiment accuracy.

---

## Data Preparation

* Removed duplicate posts
* Filtered for posts published after the iPhone 17 release
* Excluded posts with missing or empty text
* Normalized engagement metrics to allow fair comparison

Each post includes:
* Text content
* Sentiment score and label
* Engagement metrics (post count and upvotes)

---

## Methodology

### Sentiment Analysis

* Applied **VADER Sentiment Analysis** via NLTK
* Classified posts into:
  * Positive
  * Neutral
  * Negative
* Sentiment thresholds followed standard VADER cutoffs

### Engagement Metric

To capture not only how often topics are discussed, but how strongly users interact with them, we created a custom **Engagement** metric that combines:

* Number of posts
* Normalized Reddit score (upvotes)

This allowed us to identify themes that generate both discussion volume and community agreement.

### Topic Modeling

* Applied **Latent Dirichlet Allocation (LDA)** separately to:
  * Positive sentiment posts
  * Negative sentiment posts
* Identified five core topics per sentiment
* Topics were interpreted using the most influential words within each cluster

---

## Key Topics Identified

### Positive Sentiment Topics

| Rank | Topic |
|-----|------|
| 1 | Aesthetic and Display |
| 2 | Camera Quality and Battery Performance |
| 3 | Upgrade Value and Purchase Experience |

### Negative Sentiment Topics

| Rank | Topic |
|-----|------|
| 1 | General Device Complaints |
| 2 | AT&T Store, Trade-In, and Ordering Experience |
| 3 | Battery Performance Issues |

Positive sentiment generated the majority of total engagement, indicating that favorable discussions were not only more frequent but also more actively reinforced by the community.

---

## Key Insights

* Users strongly praised the iPhone 17’s **design and display**, including new color options and sharper edges.
* **Camera quality and battery performance** were major drivers of positive sentiment.
* Negative sentiment focused primarily on:
  * Durability concerns
  * Purchase and trade-in issues at third-party retailers, especially AT&T
* Battery performance appeared in both positive and negative discussions, but positive engagement significantly outweighed negative feedback.

---

## Recommendations

Based on the findings:

* Emphasize design, camera improvements, and battery performance in marketing efforts
* Address durability concerns to protect premium brand perception
* Improve coordination with third-party retailers to reduce negative purchase experiences
* Monitor early online sentiment as a leading indicator of customer satisfaction risks

---

## Tech Stack

| Category | Tools |
|--------|------|
| Language | Python |
| Data Collection | PRAW API |
| NLP | NLTK, VADER |
| Topic Modeling | scikit-learn (LDA) |
| Data Analysis | pandas, NumPy |
| Visualization | matplotlib, seaborn |
| Environment | Jupyter Notebook |

---

## Skills Demonstrated

* Natural language processing
* Sentiment analysis
* Topic modeling with LDA
* Feature engineering for engagement metrics
* Translating unstructured text into business insights
* Communicating analytics results to non-technical stakeholders

---

## Final Note

This project demonstrates how social media data can be transformed into actionable intelligence using NLP and unsupervised learning techniques, providing a scalable framework for monitoring consumer sentiment around major product launches.
