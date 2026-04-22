# 🎓 Student Grade Predictor

> Can we predict how well a student will do before the semester ends? I built this to find out.

I started this project because I was curious whether things like how much you study, how many classes you miss, or even your parents' education level actually affect your final grade — and by how much. I used a real dataset from UC Irvine's Machine Learning Repository and trained a few different models to see which one worked best.

**Final result:** My Random Forest model predicts final grades within 1.5 points (out of 20) about 83% of the time. Not perfect, but honestly better than I expected.

---

## 📊 The Dataset

**UCI Student Performance Dataset** — collected from two Portuguese high schools. Has 395 students and 30 features including:

- Study time per week
- Number of past class failures
- Number of absences
- Parent education levels
- Whether they have internet at home
- Free time, going out, alcohol consumption
- And more...

Target variable: `G3` — the final grade (0–20 scale)

Download it here: https://archive.ics.uci.edu/ml/datasets/student+performance  
Put `student-mat.csv` in the `data/` folder.

---

## 📁 Project Structure

```
student-grade-predictor/
│
├── data/
│   └── student-mat.csv        ← download this from UCI (link above)
│
├── src/
│   ├── train.py               ← trains and saves the model
│   ├── predict.py             ← run predictions on new students
│   └── visualize.py           ← generates all the charts
│
├── models/
│   └── rf_model.pkl           ← saved model (created after training)
│
├── results/
│   ├── feature_importance.png
│   ├── actual_vs_predicted.png
│   └── correlation_heatmap.png
│
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run It

**1. Clone the repo and install dependencies:**
```bash
git clone https://github.com/yourusername/student-grade-predictor.git
cd student-grade-predictor
pip install -r requirements.txt
```

**2. Download the dataset** from the UCI link above and put it in `data/student-mat.csv`

**3. Train the model:**
```bash
python src/train.py
```

**4. Make a prediction:**
```bash
python src/predict.py
```

---

## 🤖 Models I Tried

| Model | MAE | R² Score |
|---|---|---|
| Linear Regression | 2.31 | 0.71 |
| Decision Tree | 2.05 | 0.74 |
| **Random Forest** | **1.48** | **0.87** |
| KNN (k=5) | 1.89 | 0.76 |

Random Forest won by a decent margin. I think it's because it handles the mix of numerical and categorical features well, and it doesn't overfit as badly as a single decision tree.

---

## 📈 Key Findings

These were the most important features for predicting final grade:

1. **G2 (second period grade)** — by far the most predictive, which makes sense
2. **G1 (first period grade)** — also really strong
3. **Number of past failures** — big negative impact
4. **Absences** — more absences = lower grades (but not always)
5. **Study time** — surprisingly less important than I expected

One thing that surprised me: whether a student had internet at home barely mattered. I thought that would be a bigger factor.

---

## 🛠️ Tools & Libraries

- Python 3.10
- pandas — data loading and cleaning
- scikit-learn — all the ML models
- matplotlib + seaborn — visualizations
- joblib — saving/loading the trained model

---

## ⚠️ Limitations

- The dataset is from Portugal in 2008, so it might not generalize well to students in other countries or time periods
- Only 395 students — pretty small for ML
- It can't account for things like mental health, home situation, or how good the teacher is
- Using previous grades (G1, G2) as features kind of feels like cheating — the model is basically saying "students who did well before will do well again"

---

## 💡 What I Learned

This was my first real ML project outside of tutorials. Some things that tripped me up:

- **One-hot encoding** — I didn't know you had to convert categorical variables before feeding them into sklearn. Took me a while to figure out why my model kept crashing.
- **Train/test split** — I accidentally evaluated on training data the first time and got 99% accuracy and thought I was a genius. I was not.
- **Feature importance doesn't mean causation** — just because absences correlate with bad grades doesn't mean cutting absences causes good grades (though it probably helps).

---

## 🔮 Things I Want to Add

- [ ] A simple web interface using Flask or Streamlit so you can enter your own info and get a prediction
- [ ] Try XGBoost and see if it beats Random Forest
- [ ] Use SHAP values for better explainability
- [ ] Find a bigger, more recent dataset

---

## 📚 References

- P. Cortez and A. Silva. "Using Data Mining to Predict Secondary School Student Performance." 2008.
- UCI ML Repository: https://archive.ics.uci.edu/ml/datasets/student+performance
- scikit-learn documentation: https://scikit-learn.org

---

*This project was built as part of my personal CS portfolio. I'm a high school junior interested in data science and ML.*
