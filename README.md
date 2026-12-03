## Bangla_Book_genre_prediction_using_review_data Overview
- It was a multiclass classification task.
- Created a tool that can categorize the Bengali Book Reviews into 7 different categories (**`Fiction (0), Thriller (1), Children's-Book (2), Political (3), Science-Fiction (4), War (5), and Motivational (6)`**) using **Deep Learning (NLP)**
- It was an NLP competition and the dataset was hosted on Kaggle: [NLP Competition CUET ETE Day 2023](https://www.kaggle.com/competitions/nlp-competition-cuet-ete-day-2023/data) (also on [Mendeley Data](https://data.mendeley.com/datasets/xp92jxr8wn/2))
- **`Word embedding`** feature representation technique is used for extracting the semantic meaning of the words.
- A deep learning model has been built by using a **`CNN - LSTM and also TF-IDF and ML classifiers`**.
- A combination of TF-IDF and Logistic Regression gave the highest 'Macro-F1 score'
- The model performance is evaluated using various evaluation measures such as **` accuracy , precision, recall and macro f1-score`**.
  
## Project Outline 
- Data Preparation
- Data Summary
- Model Development
- Model Evaluation

## Setup
```bash
pip install -r requirements.txt
```
Then open `ete_infixon_NLP.ipynb`. The notebook was originally run on Google Colab.
