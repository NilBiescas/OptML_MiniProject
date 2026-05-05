# Project Proposal: SGD and Mini-batching on Deep Linear Networks

## Overview
Stochastic Gradient Descent (SGD) is the workhorse of modern machine learning. This project investigates the behavior of SGD and its mini-batch variants on a non-convex problem: training a deep linear neural network.

## Related Lecture Material
- **Chapter 5:** Stochastic Gradient Descent (unbiasedness, variance, mini-batch variants).
- **Chapter 6:** Nonconvex functions (trajectory analysis, deep linear neural networks).

## Objectives
1. Formulate the objective function for a deep linear neural network (matrix factorization).
2. Implement standard SGD and Mini-batch SGD.
3. Investigate the effect of the mini-batch size $m$ on the convergence speed and the variance of the gradients.
4. Empirically verify the theoretical trajectory analysis on the simplified non-convex landscape.

## Expected Outcomes
An empirical study showing how variance reduction via mini-batching affects the optimization trajectory in non-convex landscapes, specifically exploring whether larger batches help escape saddle points or flat regions faster.
