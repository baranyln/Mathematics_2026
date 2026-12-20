# Problem 12 Solution

## Question

Compare the two definite integrals

$$
\int_{-2}^{2} x \, dx
$$

and

$$
\int_{-2}^{2} \lvert x \rvert \, dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: `\lvert x \rvert` instead of raw vertical bars, `\left[ F(x) \right]_{a}^{b}` evaluation brackets, blank lines around display blocks, and `aligned` derivations. Mathematically, the solution uses odd/even symmetry over a symmetric interval $[-a, a]$ together with piecewise splitting of $\lvert x \rvert$ at $x = 0$.

## Solution

### Step 1: Sketch and Symmetry Predictions

Both integrals are evaluated over the symmetric interval $[-2, 2]$.

![Symmetry comparison of f(x) = x and g(x) = absolute value of x on -2 to 2](images/problem_12_symmetry.png)

- **For $f(x) = x$ (odd function):** We have $f(-x) = -x = -f(x)$, so the graph is symmetric with respect to the origin. On $[-2, 0]$, the region lies below the $x$-axis (signed contribution negative); on $[0, 2]$, the congruent triangle lies above the $x$-axis (signed contribution positive). By exact cancellation, the predicted value is

$$
\int_{-2}^{2} x \, dx = 0.
$$

- **For $g(x) = \lvert x \rvert$ (even function):** We have $g(-x) = \lvert -x \rvert = \lvert x \rvert = g(x)$, so the graph is symmetric with respect to the $y$-axis and lies entirely on or above the $x$-axis. Both halves on $[-2, 0]$ and $[0, 2]$ are congruent right triangles of base $2$ and height $2$, each having area $\frac{1}{2}(2)(2) = 2$. Because both contribute positively, the predicted value is

$$
\int_{-2}^{2} \lvert x \rvert \, dx = 2 + 2 = 4.
$$

### Step 2: Explicit Calculation

**First integral:**

Applying the Fundamental Theorem of Calculus directly yields

$$
\begin{aligned}
\int_{-2}^{2} x \, dx &= \left[ \frac{x^2}{2} \right]_{-2}^{2} \\
&= \frac{2^2}{2} - \frac{(-2)^2}{2} \\
&= \frac{4}{2} - \frac{4}{2} \\
&= 0.
\end{aligned}
$$

**Second integral:**

By definition, the absolute value changes formula at $x = 0$:

$$
\lvert x \rvert =
\begin{cases}
-x, & x < 0, \\
x, & x \ge 0.
\end{cases}
$$

Splitting the integral at $x = 0$ yields

$$
\begin{aligned}
\int_{-2}^{2} \lvert x \rvert \, dx &= \int_{-2}^{0} (-x) \, dx + \int_{0}^{2} x \, dx \\
&= \left[ -\frac{x^2}{2} \right]_{-2}^{0} + \left[ \frac{x^2}{2} \right]_{0}^{2} \\
&= \left(0 - \left(-\frac{(-2)^2}{2}\right)\right) + \left(\frac{2^2}{2} - 0\right) \\
&= (0 + 2) + (2 - 0) \\
&= 4.
\end{aligned}
$$

Both results confirm the symmetry predictions exactly.

### Step 3: Explaining the Difference

| Integral | Symmetry on $[-2, 2]$ | Left Half $[-2, 0]$ | Right Half $[0, 2]$ | Result | Meaning |
| --- | --- | --- | --- | --- | --- |
| $\int_{-2}^{2} x \, dx$ | Odd ($f(-x) = -f(x)$) | $-2$ | $+2$ | $0$ | Net signed area (exact cancellation) |
| $\int_{-2}^{2} \lvert x \rvert \, dx$ | Even ($g(-x) = g(x)$) | $+2$ | $+2$ | $4$ | Total geometric area (both halves add) |

Taking the absolute value reflects the negative portion of $y = x$ on $[-2, 0]$ across the $x$-axis so that it becomes positive. Consequently, instead of cancelling the positive contribution on $[0, 2]$ to produce $0$, the two equal triangles reinforce each other to produce $2 \cdot 2 = 4$.

## Final Answer

$$
\int_{-2}^{2} x \, dx = 0, \qquad \int_{-2}^{2} \lvert x \rvert \, dx = 4
$$
