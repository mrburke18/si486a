# Lab 5: Target Leakage and Overfitting

*Week 7 · Pairs*

## Goal
Build a model that looks excellent in testing and is useless in the field, then find out why.

## Background
AutoML tools search over many models and settings. Two failures are common. Features may encode the answer (target leakage), or the same data may be used both to choose and to evaluate the model. This lab is adapted from a CS 4340 project topic on AutoML in the DoD's analytics platform.

## Tasks
1. Train on the provided dataset, which contains a leaky feature recorded *after* the outcome. Report its suspiciously high accuracy.
2. Find the leaky feature using feature importance and domain reasoning. Remove it and retrain.
3. Write a small "AutoML" loop that tries 200 model and hyperparameter combinations and picks the best score on the *test set*. Compare that score with the same model's score on a fresh holdout set.
4. Repeat with a proper train/validation/test split, and explain the difference.
5. Write three workflow rules an analyst could follow to prevent both failures.

## Brief the Commander
A vendor reports 97% accuracy. List the questions you would ask before believing it.
