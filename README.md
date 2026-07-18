# 🌳 Decision Tree Overfitting Demo Using Machine Learning

## 📌 Project Overview

This project demonstrates one of the most important concepts in Machine Learning: **Overfitting in Decision Trees**.

Decision Trees are powerful and easy-to-understand models, but if allowed to grow without restrictions, they can memorize the training data instead of learning general patterns. This notebook shows how an overfitted Decision Tree behaves and explains techniques to control model complexity.

The project uses the **Iris dataset** to compare model performance before and after applying regularization techniques.

---

## 🎯 Objectives

- Understand Decision Tree Classification
- Learn what Overfitting is
- Compare underfitting, proper fitting, and overfitting
- Analyze training and testing accuracy
- Learn techniques to prevent overfitting
- Visualize Decision Tree complexity

---

## 📂 Dataset

**Dataset Used:** `load_iris()`

The Iris dataset is one of the most popular datasets for classification tasks.

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target Classes

- Setosa
- Versicolor
- Virginica

---

## 📖 Concepts Covered

- Decision Tree Classification
- Overfitting
- Underfitting
- Model Complexity
- Tree Depth
- Pruning Concepts
- Bias-Variance Tradeoff
- Model Generalization
- Classification Evaluation

---

## 🛠️ Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## ⚙️ Implementation Steps

### Data Loading

- Load the Iris dataset
- Explore feature distribution
- Understand target classes

### Data Preprocessing

- Split the dataset into training and testing sets

### Model Training

Train a Decision Tree Classifier using different parameter settings.

### Overfitting Demonstration

Experiment with parameters such as:

- max_depth
- min_samples_split
- min_samples_leaf
- criterion

Observe how increasing tree complexity affects model performance.

### Model Evaluation

Evaluate the classifier using:

- Accuracy Score
- Training Accuracy
- Testing Accuracy
- Confusion Matrix
- Classification Report

### Visualization

- Plot the Decision Tree
- Compare simple and complex trees
- Analyze model complexity visually

---

## 🔍 Key Observations

- Deep Decision Trees can perfectly memorize training data.
- High training accuracy does not always mean better performance.
- Overfitted models usually perform poorly on unseen data.
- Limiting tree depth and other parameters improves generalization.
- Finding the right balance between bias and variance is essential for building robust models.

---

## ✅ Advantages

- Clear demonstration of Decision Tree overfitting
- Easy-to-understand implementation
- Uses a well-known dataset
- Explains model complexity with practical examples
- Beginner-friendly notebook for learning Decision Trees

---

## 🏁 Conclusion

This project highlights how **Decision Trees** can easily overfit when allowed to grow without constraints. By comparing different tree configurations, it demonstrates the importance of controlling model complexity to achieve better generalization and reliable performance on unseen data.

---

## 💻 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
