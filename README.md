# YouTube Trending Data - Exploratory Analysis

## 📌 Project Overview
Analysis of YouTube trending data to uncover engagement drivers, timing effects, and category performance using Python in a Kaggle notebook.

## Source Link
👉 **[PythonEDA-Assignmentt](https://www.kaggle.com/code/aadeshdixit11/pythoneda-assignment)**

## ⚙️ ETL Pipeline
- **Data Loading**: Imported key features (video_id, publishedAt, categoryId, views, likes, dislikes, comments).
- **Cleaning & Validation**: Removed duplicates, handled missing/invalid values.
- **Date Standardization**: Converted trending_date & publishedAt to datetime.
- **Integrity Checks**: Rectified negative/impossible values in engagement metrics.

## 📊 Key Insights
- **Engagement Metrics**: Highly skewed distributions; few outliers dominate.
- **Correlation**: Strong link between views & likes; comments = deeper engagement.
- **Category Performance**:
  - Music → Highest views & likes
  - Entertainment → Highest comments
  - Others → Lower engagement

## ⏰ Time-Based Analysis
- Evening uploads (18:00–23:00) perform best.
- Weekend uploads trend more often than weekday ones.
- Timing impacts initial visibility & velocity.

## 🚀 Recommendations
- Focus on **Music & Entertainment** categories.
- Prioritize **active engagement** (likes + comments).
- New creators should leverage **precise upload timing** & aggressive engagement strategies to compete with established channels.
