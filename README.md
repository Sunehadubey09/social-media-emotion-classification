# Social Media Usage and Emotional Well-Being: Emotion Classification

Predicting a user's dominant emotion (Happiness, Neutral, Anxiety, Sadness, Boredom, Anger) from their social media activity, and showing how **duplicate-driven leakage can make a model look far better than it is**.

![Leaky vs honest accuracy](leaky_vs_honest_accuracy.png)

## Data
[Kaggle: Social Media Usage and Emotional Well-Being](https://www.kaggle.com/datasets/emirhanai/social-media-usage-and-emotional-well-being/): age, gender, platform, daily usage, posts, likes, comments and messages. Place `train.csv`, `val.csv` and `test.csv` in this folder to re-run the notebook.

## The data-quality story
The raw files fail to load as-is. A custom loader fixes swapped Age/Gender values (89 rows), malformed rows, a stray non-data line, a label typo and an invalid value. A duplicate audit then found:
- **800 of 1,000 training rows are exact duplicates**
- **94 of 102 test rows also appear in the training data**
- Only **264 unique users** exist across all files

## Approach
- 7 models: Logistic Regression, KNN, Decision Tree, Random Forest, Gradient Boosting, SVM and a Neural Network (MLP)
- Two evaluations: the **official split** (leaky), and **5-fold cross-validation on de-duplicated data** (honest)
- Random Forest tuned with GridSearchCV

## Key results
- On the official test file, the best models score **97% accuracy**, but this is mostly memorisation of repeated rows.
- On unseen, de-duplicated users, tuned Random Forest reaches about **67% accuracy** across 6 emotions, about 3× chance level (21%). This is the figure that matters.
- **Engagement drives the prediction:** heavy, well-liked users (especially on Instagram) are mostly happy, and light users are mostly bored or neutral. Anxiety and Sadness overlap and are the hardest to tell apart.

![Emotion by platform](emotion_by_platform.png)

## Files
| File | Contents |
|---|---|
| `Capstone_Social_Media_Emotion.ipynb` | Full analysis, with outputs |
| `requirements.txt` | Python dependencies |

**Tools:** Python, pandas, scikit-learn, Matplotlib, Seaborn
