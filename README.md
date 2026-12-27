# Multivariable differential calculus

Lecture notes on the derivative of a function of several variables: what it is,
why the partial derivatives alone are not enough, and what it is used for.
Every result comes with a complete proof, and the notions are introduced with
figures, counterexamples and examples with numbers.

- **Read it:** [multivariable-differentiability.pdf](https://github.com/CL-BZH/multivariable-differential-calculus/releases/download/latest/multivariable-differentiability.pdf)
- **Source:** [multivariable-differentiability.tex](multivariable-differentiability.tex)

## Contents

1. **Geometric intuition for the chain rule:** the dependency graph, the
   staircase in the domain, the tangent plane.
2. **Counterexamples at the origin:** functions whose partial derivatives exist
   but for which continuity, the tangent plane or the chain rule fails.
3. **Total differentiability:** the definition, the chain rule with the
   little-$o$ proof, the affine point of view, and the fact that a function that
   obeys the chain rule along every curve is differentiable.
4. **The hierarchy:** which property implies which, with a counterexample for
   each implication that fails.
5. **Maps from $\mathbb{R}^n$ to $\mathbb{R}^m$:** the Jacobian matrix, the
   general chain rule, the distortion of area, and reverse-mode differentiation
   (backpropagation).
6. **Local inversion and optimisation:** the Inverse and Implicit Function
   Theorems, Lagrange multipliers, multipliers as sensitivities, and the
   Karush–Kuhn–Tucker conditions.
7. **Infinite dimensions (optional):** Gateaux and Fréchet derivatives, and what
   changes in Banach spaces.

**Prerequisites:** calculus in one variable (the Mean Value Theorem), linear
algebra (matrices, determinants, rank), and convergence in $\mathbb{R}^n$. The
optional last section uses some functional analysis.

## Build

```
latexmk -pdf multivariable-differentiability.tex
```
