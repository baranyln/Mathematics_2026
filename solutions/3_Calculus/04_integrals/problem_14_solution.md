# Problem 14 Solution

## Question

Let $f$ be the piecewise-defined function

$$
f(x) =
\begin{cases}
x + 1, & -1 \le x < 1, \\
2, & 1 \le x \le 3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3} f(x) \, dx,
$$

and verify the result geometrically.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: every `cases` row on a new line ending in `\\`, blank lines before and after display blocks, `\left[ F(x) \right]_{a}^{b}` evaluation brackets, and `aligned` derivations. Mathematically, the solution applies additivity of the definite integral over adjacent subintervals:

$$
\int_{a}^{c} f(x) \, dx = \int_{a}^{b} f(x) \, dx + \int_{b}^{c} f(x) \, dx.
$$

## Solution

### Step 1: Graph of $f(x)$ and Choosing the Split Point

The rule defining $f(x)$ changes at $x = 1$:

- On $[-1, 1)$, $f(x) = x + 1$ is a line segment connecting $(-1, 0)$ toward $(1, 2)$.
- On $[1, 3]$, $f(x) = 2$ is a horizontal line segment from $(1, 2)$ to $(3, 2)$.

Checking the behavior at the boundary $x = 1$:

$$
\lim_{x \to 1^-} f(x) = \lim_{x \to 1^-} (x + 1) = 2 = f(1).
$$

Therefore, $f$ is actually **continuous** on the entire interval $[-1, 3]$ (it has a corner at $(1, 2)$, not a jump discontinuity). Even though $f$ is continuous, the definite integral must be split at

$$
x = 1
$$

because two distinct analytical expressions govern $f$ on $[-1, 1)$ and $[1, 3]$. Note that assigning or modifying a function's value at the single boundary point $x = 1$ does not affect the value of the definite integral over $[-1, 1]$.

![Piecewise function f(x) on -1 to 3 decomposed into a triangle and a rectangle](images/problem_14_piecewise.png)

### Step 2: Computing the Definite Integral

Splitting the integral at $x = 1$ gives

$$
\int_{-1}^{3} f(x) \, dx = \int_{-1}^{1} (x + 1) \, dx + \int_{1}^{3} 2 \, dx.
$$

**First subinterval $[-1, 1]$:**

$$
\begin{aligned}
\int_{-1}^{1} (x + 1) \, dx &= \left[ \frac{x^2}{2} + x \right]_{-1}^{1} \\
&= \left(\frac{1^2}{2} + 1\right) - \left(\frac{(-1)^2}{2} + (-1)\right) \\
&= \left(\frac{1}{2} + 1\right) - \left(\frac{1}{2} - 1\right) \\
&= \frac{3}{2} - \left(-\frac{1}{2}\right) \\
&= \frac{4}{2} \\
&= 2.
\end{aligned}
$$

**Second subinterval $[1, 3]$:**

$$
\begin{aligned}
\int_{1}^{3} 2 \, dx &= \left[ 2x \right]_{1}^{3} \\
&= 2(3) - 2(1) \\
&= 6 - 2 \\
&= 4.
\end{aligned}
$$

**Sum of both contributions:**

$$
\int_{-1}^{3} f(x) \, dx = 2 + 4 = 6.
$$

### Step 3: Geometric Verification

Because $f(x) \ge 0$ throughout $[-1, 3]$, the definite integral equals the exact area between the graph and the $x$-axis. As shown in the figure, the region decomposes into two elementary polygons:

| Subinterval | Geometric Shape | Dimensions | Area |
| --- | --- | --- | --- |
| $[-1, 1]$ | Right triangle with vertices $(-1, 0)$, $(1, 0)$, $(1, 2)$ | Base $b = 1 - (-1) = 2$, height $h = 2$ | $A_1 = \frac{1}{2}bh = \frac{1}{2}(2)(2) = 2$ |
| $[1, 3]$ | Rectangle with vertices $(1, 0)$, $(3, 0)$, $(3, 2)$, $(1, 2)$ | Width $w = 3 - 1 = 2$, height $h = 2$ | $A_2 = wh = (2)(2) = 4$ |

Adding the two areas gives

$$
A_{\mathrm{total}} = A_1 + A_2 = 2 + 4 = 6.
$$

Equivalently, the combined region is a single trapezoid with parallel horizontal bases $b_1 = 3 - (-1) = 4$ (bottom) and $b_2 = 3 - 1 = 2$ (top) and height $h = 2$:

$$
A_{\mathrm{trapezoid}} = \frac{b_1 + b_2}{2} \cdot h = \frac{4 + 2}{2} \cdot 2 = 6.
$$

The geometric area matches the analytical integral exactly.

## Final Answer

$$
\int_{-1}^{3} f(x) \, dx = 6
$$
