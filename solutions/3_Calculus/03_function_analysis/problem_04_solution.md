# Problem 04 Solution

## Question

Analyze

$$
f(x) = \frac{1}{x^2 - 1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies domain factorization, parity checking, one-sided and infinite limits, sign analysis, and first/second derivative tests across three disjoint intervals.

## Solution

### 1. Domain, Regularity, and Symmetry

Factoring the denominator gives $x^2 - 1 = (x - 1)(x + 1)$, which vanishes at $x = -1$ and $x = 1$. Therefore, the domain consists of three disjoint open intervals:

$$
D = \mathbb{R} \setminus \{-1, 1\} = (-\infty, -1) \cup (-1, 1) \cup (1, \infty).
$$

As a rational function, $f$ is continuous and infinitely differentiable everywhere on $D$.

Checking parity gives

$$
f(-x) = \frac{1}{(-x)^2 - 1} = \frac{1}{x^2 - 1} = f(x) \quad \mathrm{for\;all}\; x \in D.
$$

Thus $f$ is an even function, so its graph is symmetric with respect to the $y$-axis.

### 2. Intercepts and Sign of $f(x)$

Since the numerator is the nonzero constant $1$, there are no $x$-intercepts (no real zeros). The $y$-intercept occurs at $x = 0$:

$$
f(0) = \frac{1}{0^2 - 1} = -1,
$$

giving $(0, -1)$.

The sign of $f(x) = \frac{1}{(x + 1)(x - 1)}$ is determined entirely by the denominator:

- On $(-\infty, -1)$: $x + 1 < 0$ and $x - 1 < 0$, so $x^2 - 1 > 0$ and $f(x) > 0$.
- On $(-1, 1)$: $x + 1 > 0$ and $x - 1 < 0$, so $x^2 - 1 < 0$ and $f(x) < 0$.
- On $(1, \infty)$: $x + 1 > 0$ and $x - 1 > 0$, so $x^2 - 1 > 0$ and $f(x) > 0$.

### 3. Limits and Asymptotes

**Vertical asymptotes at $x = -1$ and $x = 1$:** Using the signs of $x^2 - 1$ on each side of the excluded points:

$$
\begin{aligned}
\lim_{x \to -1^-} \frac{1}{x^2 - 1} &= +\infty, & \lim_{x \to -1^+} \frac{1}{x^2 - 1} &= -\infty, \\
\lim_{x \to 1^-} \frac{1}{x^2 - 1} &= -\infty, & \lim_{x \to 1^+} \frac{1}{x^2 - 1} &= +\infty.
\end{aligned}
$$

Hence $x = -1$ and $x = 1$ are both vertical asymptotes.

**Horizontal asymptote at $y = 0$:** As $x \to \pm\infty$, $x^2 - 1 \to +\infty$, so

$$
\lim_{x \to -\infty} \frac{1}{x^2 - 1} = 0^+, \qquad \lim_{x \to +\infty} \frac{1}{x^2 - 1} = 0^+.
$$

Thus $y = 0$ is a horizontal asymptote approached from above at both ends. There are no oblique asymptotes.

### 4. First Derivative, Monotonicity, and Extrema

Writing $f(x) = (x^2 - 1)^{-1}$ and applying the chain rule gives

$$
f'(x) = -(x^2 - 1)^{-2} \cdot (2x) = -\frac{2x}{(x^2 - 1)^2}.
$$

Since $(x^2 - 1)^2 > 0$ for all $x \in D$, the sign of $f'(x)$ is opposite to the sign of $x$, and the unique critical point in $D$ is $x = 0$.

- On $(-\infty, -1)$: $x < 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(-1, 0)$: $x < 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(0, 1)$: $x > 0$, so $f'(x) < 0$; $f$ is strictly decreasing.
- On $(1, \infty)$: $x > 0$, so $f'(x) < 0$; $f$ is strictly decreasing.

At $x = 0$, $f'$ changes sign from $+$ to $-$, so $(0, -1)$ is a local maximum. Because the range of $f$ is $(-\infty, -1] \cup (0, \infty)$ and $f$ approaches $\pm\infty$ near $x = \pm 1$, there are no global extrema.

### 5. Second Derivative and Concavity

Differentiating $f'(x) = -2x(x^2 - 1)^{-2}$ by the quotient rule gives

$$
\begin{aligned}
f''(x) &= \frac{-2(x^2 - 1)^2 - (-2x) \cdot 2(x^2 - 1)(2x)}{(x^2 - 1)^4} \\
       &= \frac{-2(x^2 - 1) + 8x^2}{(x^2 - 1)^3} \\
       &= \frac{6x^2 + 2}{(x^2 - 1)^3} \\
       &= \frac{2(3x^2 + 1)}{(x^2 - 1)^3}.
\end{aligned}
$$

Because $2(3x^2 + 1) \ge 2 > 0$ for all $x \in \mathbb{R}$, the sign of $f''(x)$ matches the sign of $x^2 - 1$:

- On $(-\infty, -1)$: $f''(x) > 0$, strictly convex (concave upward).
- On $(-1, 1)$: $f''(x) < 0$, strictly concave (concave downward).
- On $(1, \infty)$: $f''(x) > 0$, strictly convex (concave upward).

In particular, $f''(0) = -2 < 0$ confirms the local maximum at $(0, -1)$. Because the concavity changes only across the excluded points $x = \pm 1$, there are no inflection points.

### 6. Why Each Interval Must Be Analyzed Separately

The Mean Value Theorem—which guarantees that $f' > 0$ implies $f$ is strictly increasing and $f' < 0$ implies $f$ is strictly decreasing—requires a function to be continuous on a closed interval and differentiable on the corresponding open interval. The vertical asymptotes at $x = -1$ and $x = 1$ break the domain $D$ into three disconnected components across which the function jumps between $+\infty$ and $-\infty$.

Consequently, monotonicity statements cannot bridge an asymptote. For instance, although $f'(x) > 0$ on both $(-\infty, -1)$ and $(-1, 0)$, the function is not increasing on $(-\infty, -1) \cup (-1, 0)$ because $-2 < 0$ yet

$$
f(-2) = \frac{1}{3} > -1 = f(0).
$$

Similarly, although $f'(x) < 0$ on both $(0, 1)$ and $(1, \infty)$, $f$ is not decreasing on their union because $0 < 2$ yet $f(0) = -1 < \frac{1}{3} = f(2)$.

### 7. Variation and Concavity Summary Table

| Interval / Point | Sign of $f(x)$ | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $(-\infty, -1)$ | $+$ | $+$ | $+$ | Strictly increasing, concave up |
| $x = -1$ | undef. | undef. | undef. | Vertical asymptote ($+\infty$ left, $-\infty$ right) |
| $(-1, 0)$ | $-$ | $+$ | $-$ | Strictly increasing, concave down |
| $x = 0$ | $-1$ | $0$ | $-2 < 0$ | Local maximum $(0, -1)$ |
| $(0, 1)$ | $-$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = 1$ | undef. | undef. | undef. | Vertical asymptote ($-\infty$ left, $+\infty$ right) |
| $(1, \infty)$ | $+$ | $-$ | $+$ | Strictly decreasing, concave up |

### 8. Graph

![Graph of f(x) = 1/(x^2 - 1) showing vertical asymptotes x=-1 and x=1, horizontal asymptote y=0, and local maximum (0, -1)](images/problem_04_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain:} &\quad (-\infty, -1) \cup (-1, 1) \cup (1, \infty) \\
\mathrm{Asymptotes:} &\quad x = -1,\; x = 1 \;\mathrm{(vertical)},\quad y = 0 \;\mathrm{(horizontal)} \\
\mathrm{Sign:} &\quad f(x) > 0 \;\mathrm{on}\; (-\infty, -1) \cup (1, \infty);\quad f(x) < 0 \;\mathrm{on}\; (-1, 1) \\
\mathrm{Increasing:} &\quad (-\infty, -1) \;\mathrm{and}\; (-1, 0) \;\mathrm{(separately)} \\
\mathrm{Decreasing:} &\quad (0, 1) \;\mathrm{and}\; (1, \infty) \;\mathrm{(separately)} \\
\mathrm{Local\;maximum:} &\quad (0, -1) \quad \mathrm{(no\;global\;extrema)}
\end{aligned}
$$
