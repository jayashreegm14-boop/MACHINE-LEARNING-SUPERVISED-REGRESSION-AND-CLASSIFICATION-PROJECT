# 🤖 Machine Learning Basics Practice

Hands-on machine learning projects using **Python, NumPy, Pandas, Matplotlib and scikit-learn**. Each notebook covers one core algorithm, from raw math to a trained model.

## 📌 Project Overview

This repository has four mini projects:

1. **KNN Fruit Classification**: classifies a fruit as Apple or Orange from its weight and size.
2. **Logistic Regression**: predicts pass/fail from study hours and plots the sigmoid curve.
3. **Linear Regression from Scratch**: calculates mean, slope and intercept manually, then predicts distance from travel hours.
4. **House Price Prediction**: linear regression with scikit-learn on a 50,000-row housing dataset.

## ❓ Problem Statement

Many beginners use `model.fit()` without knowing what happens inside it.

These projects aim to build intuition first: how a model makes decisions, how a line is fitted, and how predictions are made. After that, the same ideas are applied with scikit-learn on larger data.

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- scikit-learn
- Google Colab / Jupyter Notebook

## ⚙️ How It Works

### 1. KNN Fruit Classification
1. Create a small dataset of weight and size for Apples and Oranges.
2. Train `KNeighborsClassifier(n_neighbors=3)`.
3. Take weight and size as user input.
4. The model finds the 3 nearest fruits and predicts by majority vote.
5. Plot all points with the new point marked as a star.

### 2. Logistic Regression
1. Use study hours (1 to 10) and pass/fail labels (0 or 1).
2. Split the data with `train_test_split` (80/20).
3. Train `LogisticRegression` and predict on the test set.
4. Plot the sigmoid curve with a 0.5 decision threshold.

### 3. Linear Regression from Scratch
1. Store hours and distance in Python lists.
2. Calculate the mean of X and Y.
3. Calculate the slope: `m = Σ(x - x̄)(y - ȳ) / Σ(x - x̄)²`
4. Calculate the intercept: `c = ȳ - m * x̄`
5. Predict with `Y = m * X + c`. The model learns `Y = 20 * X`, so 14 hours gives 280 km.

### 4. House Price Prediction
1. Load `house_price_50k.csv` with Pandas.
2. Explore the data with `head()` and `tail()`.
3. Train a `LinearRegression` model on features like area, bedrooms, age and distance.
4. Plot actual prices against the regression line.

## 💡 My Learnings

- KNN makes decisions purely from distance, so the choice of K matters.
- The sigmoid curve turns a number into a probability, and the threshold turns it into a class.
- Writing slope and intercept by hand made linear regression finally click.
- Real datasets have many features, so plotting a single regression line needs care.
- Visualizing results catches mistakes that raw numbers hide.

## 🌍 Real-World Use Cases

- Product and image classification (KNN)
- Pass/fail, spam and churn prediction (logistic regression)
- Forecasting travel time, sales and demand (linear regression)
- Real estate price estimation
- Recommendation systems

## 🚀 Getting Started

```bash
git clone https://github.com/[your-username]/machine-learning-basics-practice.git
cd machine-learning-basics-practice
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook
```

Open any notebook and run the cells in order.

## 📸 Screenshots

| KNN classification | Sigmoid curve |
|---|---|
| ![KNN](screenshots/knn.png) | ![Sigmoid](screenshots/sigmoid.png) |

| Linear regression (scratch) | House price model |
|---|---|
| ![Scratch](screenshots/linear_scratch.png) | ![House](screenshots/house_price.png) |

## 🔮 Future Improvements

- Add accuracy, MSE and R² evaluation to every notebook
- Scale features and compare multiple models for house prices
- Try different K values for KNN
- Add a confusion matrix for logistic regression

## 🤝 Feedback

Suggestions are welcome. Feel free to open an issue or a pull request.
