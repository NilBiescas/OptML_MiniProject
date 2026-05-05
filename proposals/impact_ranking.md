# Ranking of Project Proposals: Large-Scale Training Efficiency

This document ranks the five proposed semester projects based on their **impact and usefulness in training large-scale machine learning models efficiently**. Efficiency is measured by convergence speed, scalability to high dimensions, and computational cost per iteration.

---

## 1. SGD and Mini-batching on Deep Linear Networks (Project 03)
**Impact: Extremely High**
*   **Rationale:** Stochastic Gradient Descent (SGD) is the absolute industry standard for large models (LLMs, Transformers). Understanding the non-convex landscape, saddle point escape, and the variance-reduction effects of mini-batching is critical. 
*   **Large-Scale Utility:** This project directly simulates the challenges of training deep architectures where the number of parameters $d$ is enormous, and full-gradient methods are impossible.

## 2. Empirical Comparison of GD and Quasi-Newton Methods (Project 01)
**Impact: High**
*   **Rationale:** While standard GD is common, L-BFGS is a powerful alternative for large-scale optimization when memory is available. Understanding when quasi-second-order information (curvature) justifies the extra cost is vital for efficient training.
*   **Large-Scale Utility:** L-BFGS is specifically designed for high-dimensional problems where the full Hessian is too large to store, making it a key tool for large-scale non-stochastic optimization.

## 3. Coordinate Descent for Large-Scale Regularized Optimization (Project 04)
**Impact: Medium-High**
*   **Rationale:** Coordinate descent is exceptionally fast for specific "fat" datasets (where features $d \gg$ samples $n$) and is the core of many state-of-the-art solvers for regularized linear models (like GLMNET).
*   **Large-Scale Utility:** Importance sampling techniques provide theoretical speedups that are highly relevant when certain parameters or features are more influential than others.

## 4. Exploring the Frank-Wolfe Algorithm for Sparse Recovery (Project 02)
**Impact: Medium**
*   **Rationale:** Frank-Wolfe is unique because it is "projection-free." In large-scale constrained problems, calculating a projection (which involves solving a quadratic subproblem) can be much more expensive than the gradient itself.
*   **Large-Scale Utility:** Highly useful for atomic sparsity and nuclear norm constraints (matrix completion) where the Linear Minimization Oracle (LMO) is significantly cheaper than a projection onto the constraint set.

## 5. Subgradient vs. Proximal Methods for Non-differentiable Objectives (Project 05)
**Impact: Medium-Low**
*   **Rationale:** While foundational, these methods are often "inner loops" of larger training systems. Proximal methods are vastly superior to subgradient descent in terms of convergence ($\mathcal{O}(1/\varepsilon)$ vs $\mathcal{O}(1/\varepsilon^2)$).
*   **Large-Scale Utility:** Important for sparse regularization ($\ell_1$), but often limited to specific loss/penalty combinations. In the context of "efficiency," the slow convergence of subgradient methods makes them less favorable for truly massive models.

---

### Summary Table

| Rank | Project Title | Key Efficiency Driver |
| :--- | :--- | :--- |
| **1** | **SGD & Mini-batching** | Variance control & non-convexity |
| **2** | **GD vs. Quasi-Newton** | Curvature & Hessian approximation |
| **3** | **Coordinate Descent** | Feature-wise scalability |
| **4** | **Frank-Wolfe** | Projection-free constraints |
| **5** | **Subgradient vs. Proximal** | Handling non-smoothness |
