# How-Machines-Learn
Simple Python implementations and practical examples to understand how machines learn from data using Machine Learning algorithms.
A beginner-friendly open-source repository to understand how Machine Learning works through simple Python programs and practical examples.

The objective of this repository is to help students, beginners, and educators understand how machines learn from data, identify patterns, and make predictions using different Machine Learning algorithms.

## Machine Learning Examples

### 1. Linear Regression – Predicting Student Marks

Suppose we want to understand the relationship between the number of hours a student studies and the marks obtained in an examination.

We provide the model with sample data containing study hours and corresponding examination marks.

| Study Hours | Marks Obtained |
|---:|---:|
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 40 |
| 5 | 50 |
| 6 | 60 |

**How does the model learn?**

The Linear Regression algorithm studies the relationship between the given study hours and marks. It identifies a mathematical relationship between these two variables using the training data.

After training, we provide new study-hour values, and the model predicts the expected marks.

**Example prediction:**

- 9.2 study hours → 92 predicted marks
- 8 study hours → 80 predicted marks
- 0 study hours → 0 predicted marks

**Learning objective:** Understand how a machine learning model learns the relationship between numerical input and output data and uses it to predict new values.

*It is important to note that this is a simplified educational example using demo data. Actual examination marks depend on several factors, not just study hours.*

### 2. KNN Classification – Identifying Colours Using RGB Values

Computers represent colours using RGB (Red, Green, Blue) values. Each colour is represented by three numerical values, generally ranging from 0 to 255.

Suppose we want to teach a machine learning model to identify different colours based on their RGB values.

We provide sample RGB values with their corresponding colour names.

| RGB Values | Colour |
|---|---|
| (255, 0, 0) | Red |
| (0, 255, 0) | Green |
| (0, 0, 255) | Blue |
| (255, 255, 0) | Yellow |
| (0, 255, 255) | Cyan |
| (255, 0, 255) | Magenta |

**How does the model learn?**

The K-Nearest Neighbors (KNN) algorithm stores the given training examples. When a new RGB value is provided, it identifies the nearest training example and assigns its corresponding colour label.

**Example prediction:**

- New RGB value: (250, 10, 0)
- Predicted colour: Red

**Learning objective:** Understand how a machine learning model uses similarity between training examples to classify new data into categories.

## Technologies Used

- Python
- Scikit-learn
- Google Colab

## To start with 

1. Clone or download this repository.
2. Open the required Jupyter Notebook in Google Colab.
3. Execute the code cells sequentially.
4. Observe the training process and predictions.

## Installation

Install Scikit-learn using:

```bash
pip install scikit-learn
```

## Contribution

Contributions are welcome!

Students, educators, developers, and beginners are encouraged to contribute simple Machine Learning examples, improvements, and explanations.

The goal is to make Machine Learning easier to understand through practical implementation.

## License

This project is licensed under the MIT License.
