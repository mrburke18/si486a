# Lab 1: Base Rates and Alert Fatigue

*Week 2 · Pairs*

📓 [Download the notebook](/labs/notebooks/SI486A_Lab01_Base_Rates.ipynb ':ignore')

## Goal
See why a detector that is "99% accurate" can still bury its operators in false alarms. This lab supports [Case 1: ALPRs](/cases/case01-alpr.md).

## Background
An automated license plate reader (ALPR) network compares every plate it scans against a hot list. When the plates of interest are rare, most hits can be false, even with an accurate reader.

## Connection to the anchor case
Patriot's engagement logic was inherited from a program where almost every radar contact would be hostile. In Iraq in 2003, almost every contact was friendly. Keep that in mind as you vary the base rate below. See [Case 0](/cases/case00-patriot.md).

## Data
A synthetic day of ALPR scans generated in the notebook. You control the number of scans, the fraction of plates truly on the hot list, the read error rate, and the match rate.

## Tasks
1. Use Bayes' rule to compute the probability that a hit is a true match, given the base rate and error rates.
2. Simulate 100,000 scans and check your calculation against the simulation.
3. Plot the fraction of true hits as the base rate varies from 1 in 100 to 1 in 1,000,000.
4. A small department scans 20,000 plates per shift and has 2 officers who can each check 20 alerts. Work out whether they can keep up at any base rate, and what false alert rate the system would need.
5. Propose one change to the system (technical or procedural) that would cut false alerts, and show its effect.
6. Apply the same calculation to Patriot: how often is a "hostile" classification right when 99% of contacts are hostile, and when 1% are?

## Brief the Commander
A city council asks whether a 99%-accurate ALPR network will make officers more efficient. Answer them.
