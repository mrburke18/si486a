# Lab 9: Adversarial Examples and Membership Inference

*Week 13 · Pairs*

## Goal
Attack a model two ways: fool it, and make it leak information about its training data.

## Data
MNIST or CIFAR-10 and a small pretrained network provided in the notebook.

## Tasks
1. Implement the Fast Gradient Sign Method (FGSM). Plot accuracy against perturbation size ε.
2. Show three adversarial images that a human still classifies correctly.
3. Train an overfit model and a regularized model. Run a confidence-threshold membership inference attack on each and report attack accuracy.
4. Explain the link between overfitting and privacy leakage.
5. Pick one defense (adversarial training, input preprocessing, or regularization) and measure its cost in clean accuracy.

## Brief the Commander
Explain what an adversary who can query this model could learn or do, and what that means for fielding it.
