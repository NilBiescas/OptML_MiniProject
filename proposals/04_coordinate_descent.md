# Project Proposal: Coordinate Descent for Large-Scale Regularized Optimization

## Overview
Coordinate Descent methods can be highly efficient for large-scale problems where evaluating the full gradient is expensive. This project investigates different coordinate selection strategies.

## Related Lecture Material
- **Chapter 9:** Coordinate Descent (randomized, importance sampling, steepest/greedy coordinate descent).

## Objectives
1. Implement Randomized Coordinate Descent, Importance Sampling Coordinate Descent, and Steepest (Greedy) Coordinate Descent.
2. Test these algorithms on a large-scale optimization problem (e.g., Ridge Regression or SVM with a large number of features $d$).
3. Compare the performance of uniform sampling versus importance sampling based on the coordinate-wise Lipschitz constants $L_i$.

## Expected Outcomes
A detailed comparison of coordinate selection strategies. The report should confirm whether importance sampling or the greedy approach yields the theoretical speedups over uniform randomized selection in practice.
