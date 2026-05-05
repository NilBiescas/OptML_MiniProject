# Project Proposal: Handling Non-differentiable Objectives: Subgradient vs. Proximal Methods

## Overview
Many machine learning models involve non-differentiable objective functions (e.g., $\ell_1$ regularization, hinge loss). This project compares two main approaches for optimizing such functions: Subgradient Descent and Proximal Gradient Descent.

## Related Lecture Material
- **Chapter 3:** Projected and Proximal Gradient Descent.
- **Chapter 4:** Subgradient Descent.

## Objectives
1. Implement Subgradient Descent and Proximal Gradient Descent.
2. Apply both algorithms to an $\ell_1$-regularized problem (e.g., LASSO without constraints, purely penalized).
3. Evaluate the convergence rates ($\mathcal{O}(1/\varepsilon^2)$ for subgradient vs. $\mathcal{O}(1/\varepsilon)$ for proximal).
4. Analyze the ability of both methods to produce exactly sparse solutions (exactly zero weights).

## Expected Outcomes
An empirical verification of the theoretical convergence rates, demonstrating why Proximal Gradient Descent is generally preferred over Subgradient Descent for composite objective functions involving simple non-differentiable terms like the $\ell_1$-norm.
