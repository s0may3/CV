# Logistic Regression with Gradient Descent and SGD

Binary logistic regression implemented in NumPy, without a machine learning
library. The notebook trains the same model with gradient descent (GD) and with
stochastic gradient descent (SGD), and compares the two.

Machine Learning lab, University of Genoa. Team: Somayyeh Eslami and Maryam
Bagherirad. The notebook structure and some helper functions were given by the
course.

## The optimization problem

For labels `y` in {0, 1} and predictions `p = sigmoid(Xw)`, the training
minimizes the regularized logistic loss:

```
L(w) = -mean( y log(p) + (1 - y) log(1 - p) ) + (lambda / 2) * ||w||^2
```

- **GD** uses all samples in each step. The step size is computed from the
  largest eigenvalue of `X^T X`.
- **SGD** uses one random sample in each step, with a constant step size.

## Results

Synthetic data with two overlapping Gaussian classes, 200 training and 200 test
samples, lambda = 0.01, random seed 42:

| Method | Iterations | Samples used | Test accuracy |
| --- | --- | --- | --- |
| GD | 317 (stopping criterion met) | 63,400 | 90% |
| SGD | 1000 (maximum reached) | 1,000 | 91% |

The accuracy is almost the same, but SGD used far fewer samples.

## How to run

```
pip install numpy scipy matplotlib jupyter
jupyter notebook logistic_regression_gd_sgd.ipynb
```

## Correction

An earlier version used labels -1/+1 with a loss written for labels 0/1. This
made the loss invalid and reduced the accuracy. The labels are now converted
before training.
