# Lab 4: Monitoring for Distribution Shift

*Week 5 · Pairs*

## Goal
Detect when a deployed model is seeing data unlike its training data, before its accuracy quietly drops.

## Data
A model trained on sensor data from one environment, then a stream of inputs that gradually shifts (season, sensor drift, a new operating area).

## Tasks
1. Train the model and record its test accuracy.
2. Score the shifted stream in weekly batches and plot accuracy over time. (In the field you will not have these labels.)
3. Build a label-free monitor: compare each batch's feature distributions with the training data, using a two-sample Kolmogorov–Smirnov test or the population stability index.
4. Set an alarm threshold. Report how many weeks of warning it gives before accuracy drops below an acceptable level.
5. Decide who receives the alarm and what they are able to do about it (retrain, restrict use, pull the model). Patriot's software was built for one environment and fielded in another; say how your monitor would have helped, or not.

## Brief the Commander
Explain how you will know when this model can no longer be trusted, and who acts on that warning.
