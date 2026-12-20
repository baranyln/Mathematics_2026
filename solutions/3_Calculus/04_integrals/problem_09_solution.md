# Problem 09 Solution

## Question

Compute the definite integral

$$
\int_{-1}^{2} x \, dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: blank lines around every display block, `\left[ F(x) \right]_{a}^{b}` evaluation brackets and `\lvert x \rvert` absolute-value delimiters instead of raw vertical bars, and `aligned` derivations. Mathematically, the solution applies the Fundamental Theorem of Calculus and splits the geometric area integral at the zero $x = 0$ where the integrand changes sign.

## Solution

### Step 1: Computing the Definite Integral

The function $f(x) = x$ is continuous on $[-1, 2]$ and has antiderivative $F(x) = \frac{x^2}{2}$. Applying the Fundamental Theorem of Calculus gives

$$
\begin{aligned}
\int_{-1}^{2} x \, dx &= \left[ \frac{x^2}{2} \right]_{-1}^{2} \\
&= \frac{2^2}{2} - \frac{(-1)^2}{2} \\
&= \frac{4}{2} - \frac{1}{2} \\
&= \frac{3}{2}.
\end{aligned}
$$

### Step 2: Finding Where the Graph Crosses the $x$-Axis

Setting $f(x) = 0$ gives the single zero $x = 0$, which lies inside $(-1, 2)$:

- On $[-1, 0)$, $f(x) = x < 0$, so the graph lies **below** the $x$-axis.
- On $(0, 2]$, $f(x) = x > 0$, so the graph lies **above** the $x$-axis.

![Signed integral versus geometric area for f(x) = x on -1 to 2](images/problem_09_area.png)

### Step 3: Computing the Separate Areas Below and Above the $x$-Axis

To compute geometric area, integrate the non-negative function $\lvert x \rvert$ on each subinterval separately.

**Area below the $x$-axis on $[-1, 0]$:**

Since $x \le 0$ on $[-1, 0]$, we have $\lvert x \rvert = -x$:

$$
\begin{aligned}
A_{\mathrm{below}} &= \int_{-1}^{0} \lvert x \rvert \, dx = \int_{-1}^{0} (-x) \, dx \\
&= \left[ -\frac{x^2}{2} \right]_{-1}^{0} \\
&= 0 - \left(-\frac{(-1)^2}{2}\right) \\
&= \frac{1}{2}.
\end{aligned}
$$

Geometrically, this region is a right triangle with vertices $(-1, 0)$, $(0, 0)$, and $(-1, -1)$: base $1$ and height $1$, giving area $\frac{1}{2}(1)(1) = \frac{1}{2}$.

**Area above the $x$-axis on $[0, 2]$:**

Since $x \ge 0$ on $[0, 2]$, we have $\lvert x \rvert = x$:

$$
\begin{aligned}
A_{\mathrm{above}} &= \int_{0}^{2} \lvert x \rvert \, dx = \int_{0}^{2} x \, dx \\
&= \left[ \frac{x^2}{2} \right]_{0}^{2} \\
&= \frac{2^2}{2} - 0 \\
&= 2.
\end{aligned}
$$

Geometrically, this region is a right triangle with vertices $(0, 0)$, $(2, 0)$, and $(2, 2)$: base $2$ and height $2$, giving area $\frac{1}{2}(2)(2) = 2$.

**Total geometric area on $[-1, 2]$:**

$$
A_{\mathrm{total}} = A_{\mathrm{below}} + A_{\mathrm{above}} = \frac{1}{2} + 2 = \frac{5}{2}.
$$

### Step 4: Difference Between Definite Integral and Geometric Area

| Quantity | Formula | Value | Interpretation |
| --- | --- | --- | --- |
| Definite integral | $\int_{-1}^{2} x \, dx = A_{\mathrm{above}} - A_{\mathrm{below}}$ | $\frac{3}{2}$ | Net signed accumulation (regions below the $x$-axis count as negative) |
| Total geometric area | $\int_{-1}^{2} \lvert x \rvert \, dx = A_{\mathrm{above}} + A_{\mathrm{below}}$ | $\frac{5}{2}$ | Sum of unsigned areas (all regions count as positive) |

The definite integral tracks *signed* accumulation: the negative contribution $-\frac{1}{2}$ from $[-1, 0]$ partially cancels the positive contribution $+2$ from $[0, 2]$, leaving $2 - \frac{1}{2} = \frac{3}{2}$. In contrast, total geometric area measures the absolute size of the shaded region regardless of which side of the $x$-axis it occupies, giving $2 + \frac{1}{2} = \frac{5}{2}$.

## Final Answer

$$
\begin{aligned}
\int_{-1}^{2} x \, dx &= \frac{3}{2}, \\
A_{\mathrm{below}} &= \frac{1}{2}, \quad A_{\mathrm{above}} = 2, \quad A_{\mathrm{total}} = \frac{5}{2}
\end{aligned}
$$
