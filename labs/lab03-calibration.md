# Lab 3: Calibration and Uncertainty

*Week 4 · Pairs*

## Goal
Find out whether a model's confidence means what it says, and show uncertainty honestly to a decision-maker.

## Tasks
1. Train a classifier and plot a reliability diagram. Compute the expected calibration error (ECE).
2. Recalibrate with Platt scaling or isotonic regression on a validation set, and compare the results.
3. Score the provided shifted test set (data from a different environment) and check calibration again. You will study this kind of shift in [Lab 4](/labs/lab04-distribution-shift.md).
4. Build a one-panel "dashboard" plot of a forecast with an uncertainty band. Mark the point where the data source changed.
5. Write the caption a senior leader should read under that plot.

## Brief the Commander
Explain what "the model is 90% confident" does and does not mean for this system.
