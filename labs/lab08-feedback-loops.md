# Lab 8: Runaway Feedback Loops

*Week 12 · Pairs*

## Goal
Show in simulation how a model's decisions can shape the data it learns from. This lab builds on the systems ideas of stocks, flows, and feedback.

## Background
Suppose patrols are sent where past incidents were recorded, and incidents are recorded only where patrols are. Then the data partly reflects where patrols went. See Ensign et al., "Runaway Feedback Loops in Predictive Policing" (2018).

## Tasks
1. Implement the simulation in the notebook. Two districts have equal true incident rates, and patrols are allocated in proportion to recorded incidents.
2. Run it for 365 days from a slightly unequal starting point. Plot recorded incidents and patrol allocation over time.
3. Draw the stock-and-flow diagram of the system and label the reinforcing loop.
4. Try one fix, such as random allocation of part of the patrols or correcting for discovery rate, and show whether the loop breaks.
5. Name a military system where the same loop could happen, such as ISR tasking, maintenance prioritization, or recruiting.

## Brief the Commander
Explain why the model's data showed what it did, and what the commander should change.
