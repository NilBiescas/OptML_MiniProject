# Project Proposal: Empirical Comparison of Gradient Descent and Quasi-Newton Methods

## Overview
This project focuses on a comparative analysis of standard Gradient Descent (GD) and various Quasi-Newton methods (such as BFGS and L-BFGS) for solving a standard classification problem.

## Related Lecture Material
- **Chapter 2:** Gradient Descent (smooth and strongly convex analysis).
- **Chapter 8:** Quasi-Newton Methods (secant condition, BFGS, L-BFGS).

## Objectives
1. Implement standard Gradient Descent, BFGS, and L-BFGS from scratch.
2. Apply these algorithms to a logistic regression problem on a standard dataset (e.g., MNIST or CIFAR-10).
3. Evaluate and compare the algorithms based on:
   - Convergence speed (number of iterations vs. training loss).
   - Computational cost per iteration (time vs. training loss).
   - Sensitivity to hyperparameters (step size, memory parameter $m$ in L-BFGS).

## Expected Outcomes
A comprehensive report detailing the theoretical differences between first-order and quasi-second-order methods, supported by empirical evidence highlighting the trade-offs between iteration cost and convergence rate.
