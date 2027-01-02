# Multivariable differential calculus

Lecture notes on the derivative of a function of several variables: what it is,
why the partial derivatives alone are not enough, and what it is used for.
Every result of Sections 1 to 6 and of the appendices comes with a complete proof;
the optional Section 7 quotes a few theorems of functional analysis, with
references. The notions are introduced with figures, counterexamples and examples
with numbers.

- **Read it:** [multivariable-differentiability.pdf](https://github.com/CL-BZH/multivariable-differential-calculus/releases/download/latest/multivariable-differentiability.pdf)
- **Source:** [multivariable-differentiability.tex](multivariable-differentiability.tex)

## Contents

1. **Geometric intuition for the multivariable chain rule:** for *C*¹ functions,
   the dependency diagram, the staircase in the domain, the tangent space and
   the tangent plane; then the tangent space in the general case.
2. **A graded sequence of counterexamples at the origin:** functions whose
   partial derivatives exist but for which continuity, the tangent plane or the
   chain rule fails.
3. **Total differentiability and the little-*o* chain rule:** the definition,
   the chain rule without continuous partial derivatives, the affine point of
   view, and the fact that a function that obeys the chain rule along every
   curve is differentiable.
4. **The implication hierarchy:** which property implies which, with a
   counterexample for each implication that fails.
5. **Vector-valued maps and the Jacobian matrix:** the operator norm, the
   general chain rule, the distortion of area, and reverse-mode differentiation
   (backpropagation).
6. **Local inversion, implicit functions, and Lagrange multipliers:** the
   Inverse and Implicit Function Theorems, multipliers as sensitivities, and
   the Karush–Kuhn–Tucker conditions.
7. **What changes in infinite dimensions (optional):** Gateaux and Fréchet
   derivatives, and what changes in Banach spaces.

Appendices:

- **A. The graph of a map:** what continuity and differentiability give, its
  tangent vectors and its dimension.
- **B. The equation of a plane in ℝ³:** from two directions to an equation and
  back, the normal vector, vertical planes.

**Prerequisites:** calculus in one variable (the Mean Value Theorem), linear
algebra (matrices, determinants, rank, linear independence), the Cauchy–Schwarz
inequality, and convergence, continuity and compactness in $\mathbb{R}^n$. The
optional last section uses some functional analysis.

## Build

```
latexmk -pdf multivariable-differentiability.tex
```

## License

MIT; see [`LICENSE`](LICENSE).
