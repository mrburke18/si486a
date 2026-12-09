# Lab 6: Subgroup Error Rates and Fairness Metrics

*Week 8 · Pairs*

## Goal
Measure how a model's errors fall on different groups, and see why fairness metrics can conflict.

## Data
ProPublica's COMPAS recidivism data ([github.com/propublica/compas-analysis](https://github.com/propublica/compas-analysis)).

## Tasks
1. Reproduce the headline finding: compare false positive and false negative rates of the COMPAS score across race groups.
2. Check calibration by group: among people with the same score, do reoffense rates match?
3. Explain, with numbers from this data, why equal false positive rates and equal calibration cannot both hold when base rates differ.
4. Train your own model. Apply one mitigation, such as group-specific thresholds or reweighting, and report what it changes and what it costs.
5. List two things about the construct ("risk of recidivism") and the label (re-arrest) that no fairness metric can fix.

## Brief the Commander
A judge asks whether this tool is "biased." Give an answer that is honest about which definition you are using.

Save your model. You will document it in [Lab 7](/labs/lab07-model-cards.md).
