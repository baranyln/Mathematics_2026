# Problem 01 Solution

## Question

Analyze the monotonicity and extrema of

$$
f(x) = x^3 - 3x^2 + 2.
$$

Sketch the graph based on the results and mark the critical points.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies the complete curve-analysis workflow: domain and regularity, symmetry, intercepts, end-behavior limits, first-derivative sign analysis for monotonicity and local extrema, and second-derivative sign analysis for concavity and inflection points.

## Solution

### 1. Domain, Regularity, and Symmetry

The function $f(x) = x^3 - 3x^2 + 2$ is a cubic polynomial, so it has no denominator, radical, or logarithmic restrictions. Its natural domain is

$$
D = \mathbb{R} = (-\infty, \infty).
$$

As a polynomial, $f$ is continuous and infinitely differentiable everywhere on $\mathbb{R}$.

Checking parity gives

$$
f(-x) = (-x)^3 - 3(-x)^2 + 2 = -x^3 - 3x^2 + 2.
$$

Because $f(-x) \neq f(x)$ and $f(-x) \neq -f(x)$ identically, $f$ is neither even nor odd and has no symmetry about the $y$-axis or the origin.

### 2. Intercepts

The $y$-intercept occurs at $x = 0$:

$$
f(0) = 0^3 - 3(0)^2 + 2 = 2,
$$

which gives the point $(0, 2)$.

To find the $x$-intercepts, solve $x^3 - 3x^2 + 2 = 0$. Observing that $x = 1$ satisfies $1 - 3 + 2 = 0$, polynomial division by $(x - 1)$ yields

$$
x^3 - 3x^2 + 2 = (x - 1)(x^2 - 2x - 2).
$$

Applying the quadratic formula to $x^2 - 2x - 2 = 0$ gives

$$
x = \frac{2 \pm \sqrt{(-2)^2 - 4(1)(-2)}}{2} = \frac{2 \pm \sqrt{12}}{2} = 1 \pm \sqrt{3}.
$$

Thus the three $x$-intercepts are $(1 - \sqrt{3}, 0)$, $(1, 0)$, and $(1 + \sqrt{3}, 0)$, with approximations $1 - \sqrt{3} \approx -0.732$ and $1 + \sqrt{3} \approx 2.732$.

### 3. Limits and Asymptotes

The leading term $x^3$ dominates for large $\lvert x \rvert$:

$$
\begin{aligned}
\lim_{x \to -\infty} (x^3 - 3x^2 + 2) &= \lim_{x \to -\infty} x^3 \left(1 - \frac{3}{x} + \frac{2}{x^3}\right) = -\infty, \\
\lim_{x \to +\infty} (x^3 - 3x^2 + 2) &= \lim_{x \to +\infty} x^3 \left(1 - \frac{3}{x} + \frac{2}{x^3}\right) = +\infty.
\end{aligned}
$$

Because $f$ is continuous on $\mathbb{R}$, it has no vertical asymptotes. Because both limits at infinity are infinite and

$$
\lim_{x \to \pm\infty} \frac{f(x)}{x} = \lim_{x \to \pm\infty} \left(x^2 - 3x + \frac{2}{x}\right) = +\infty,
$$

$f$ has neither horizontal nor oblique asymptotes.

### 4. First Derivative, Monotonicity, and Extrema

Differentiating term by term yields

$$
\begin{aligned}
f'(x) &= 3x^2 - 6x \\
      &= 3x(x - 2).
\end{aligned}
$$

Because $f'$ is defined everywhere on $\mathbb{R}$, the critical points occur exclusively where $f'(x) = 0$:

$$
3x(x - 2) = 0 \implies x = 0 \quad \mathrm{or} \quad x = 2.
$$

These two points partition $\mathbb{R}$ into three open intervals. Evaluating the factor signs shows:

- On $(-\infty, 0)$: $x < 0$ and $x - 2 < 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(0, 2)$: $x > 0$ and $x - 2 < 0$, so $f'(x) < 0$; $f$ is strictly decreasing.
- On $(2, \infty)$: $x > 0$ and $x - 2 > 0$, so $f'(x) > 0$; $f$ is strictly increasing.

The function values at the critical points are

$$
\begin{aligned}
f(0) &= 0^3 - 3(0)^2 + 2 = 2, \\
f(2) &= 2^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2.
\end{aligned}
$$

By the First Derivative Test:

- At $x = 0$, $f'$ changes sign from $+$ to $-$, so $(0, 2)$ is a local maximum.
- At $x = 2$, $f'$ changes sign from $-$ to $+$, so $(2, -2)$ is a local minimum.

Because $\lim_{x \to -\infty} f(x) = -\infty$ and $\lim_{x \to +\infty} f(x) = +\infty$, $f$ has no global maximum and no global minimum.

### 5. Second Derivative, Concavity, and Inflection Points

Differentiating $f'(x) = 3x^2 - 6x$ gives

$$
\begin{aligned}
f''(x) &= 6x - 6 \\
       &= 6(x - 1).
\end{aligned}
$$

Setting $f''(x) = 0$ yields the candidate inflection point $x = 1$.

- On $(-\infty, 1)$: $f''(x) < 0$, so $f$ is strictly concave (concave downward).
- On $(1, \infty)$: $f''(x) > 0$, so $f$ is strictly convex (concave upward).

Evaluating at $x = 1$ gives $f(1) = 1 - 3 + 2 = 0$. Since $f''$ changes sign across $x = 1$ and $f$ is continuous there, $(1, 0)$ is an inflection point. The Second Derivative Test independently confirms the extrema: $f''(0) = -6 < 0$ (local maximum) and $f''(2) = 6 > 0$ (local minimum).

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 0)$ | $+$ | $-$ | Strictly increasing, concave down |
| $x = 0$ | $0$ | $-6 < 0$ | Local maximum $(0, 2)$ |
| $(0, 1)$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = 1$ | $-3$ | $0$ | Inflection point $(1, 0)$ |
| $(1, 2)$ | $-$ | $+$ | Strictly decreasing, concave up |
| $x = 2$ | $0$ | $6 > 0$ | Local minimum $(2, -2)$ |
| $(2, \infty)$ | $+$ | $+$ | Strictly increasing, concave up |

### 7. Graph

![Graph of f(x) = x^3 - 3x^2 + 2 with extrema, inflection point, and intercepts marked](images/problem_01_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Increasing:} &\quad (-\infty, 0) \;\mathrm{and}\; (2, \infty) \\
\mathrm{Decreasing:} &\quad (0, 2) \\
\mathrm{Local\;maximum:} &\quad (0, 2) \\
\mathrm{Local\;minimum:} &\quad (2, -2) \\
\mathrm{Global\;extrema:} &\quad \mathrm{none} \\
\mathrm{Inflection\;point:} &\quad (1, 0)
\end{aligned}
$$
