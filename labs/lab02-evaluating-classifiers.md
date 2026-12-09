# Lab 2: Evaluating a Classifier

*Week 3 · Pairs*

📓 [Download the notebook](/labs/notebooks/SI486A_Lab02_Evaluating_Classifiers.ipynb ':ignore')

## Goal
Learn to evaluate a classifier with the metrics that match the decision it supports, not just accuracy.

## Data
Notional maintenance records generated inside the notebook, where the task is to predict which parts will fail before the next inspection.

## Tasks
1. Train a logistic regression and a decision tree. Report the accuracy of each.
2. Build a confusion matrix for each model. Compute precision, recall, and false positive rate.
3. Plot the ROC and precision-recall curves.
4. A missed failure costs 50 times as much as an unnecessary inspection. Choose the threshold that minimizes cost on a validation set, and compare it with the default threshold of 0.5 on the test set.
5. Change the cost ratio to 5 to 1 and explain why the "best" model and threshold depend on who pays for which errors.
6. Apply the same reasoning to [Case 0](/cases/case00-patriot.md): in an air defense system, what are the two kinds of error, and who bears the cost of each?

## Brief the Commander
Recommend a model and threshold to a maintenance officer, and state the tradeoff they are accepting.
