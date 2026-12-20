# Problem 10 Solution

## Question

Perform a complete analysis of

$$
f(x) = \frac{x}{x^2 + 1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution executes every stage of complete curve analysis in sequence: domain, parity, zeros, infinite limits, first derivative, second derivative, summary table, and graph.

## Solution

### 1. Domain and Regularity

The denominator satisfies $x^2 + 1 \ge 1 > 0$ for every real number $x$, so it never vanishes. Therefore, the domain is

$$
D = \mathbb{R} = (-\infty, \infty).
$$

As a rational function with a strictly positive denominator, $f$ is continuous and infinitely differentiable everywhere on $\mathbb{R}$.

### 2. Symmetry

Replacing $x$ by $-x$ gives

$$
f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x) \quad \mathrm{for\;all}\; x \in \mathbb{R}.
$$

Thus $f$ is an **odd function**, and its graph is symmetric with respect to the origin $(0, 0)$.

### 3. Zeros, Intercepts, and Sign

Because $x^2 + 1 > 0$, $f(x) = 0$ if and only if $x = 0$. Hence $(0, 0)$ is the unique $x$-intercept and also the $y$-intercept ($f(0) = 0$).

The sign of $f(x)$ matches the sign of $x$:

- $f(x) < 0$ for $x < 0$,
- $f(0) = 0$,
- $f(x) > 0$ for $x > 0$.

### 4. Limits and Asymptotes

Dividing numerator and denominator by $x^2$ gives

$$
\lim_{x \to \pm\infty} \frac{x}{x^2 + 1} = \lim_{x \to \pm\infty} \frac{1/x}{1 + 1/x^2} = 0.
$$

Specifically, considering the sign of $f(x)$:

- $\lim_{x \to -\infty} f(x) = 0^-$ (approached from below),
- $\lim_{x \to +\infty} f(x) = 0^+$ (approached from above).

Therefore, $y = 0$ is a horizontal asymptote at both ends. Because $f$ is continuous on $\mathbb{R}$, there are no vertical asymptotes, and because finite horizontal asymptotes exist at both $\pm\infty$, there are no oblique asymptotes.

### 5. First Derivative, Monotonicity, and Extrema

Applying the quotient rule yields

$$
\begin{aligned}
f'(x) &= \frac{1 \cdot (x^2 + 1) - x \cdot (2x)}{(x^2 + 1)^2} \\
      &= \frac{1 - x^2}{(x^2 + 1)^2} \\
      &= \frac{(1 - x)(1 + x)}{(x^2 + 1)^2}.
\end{aligned}
$$

Because $(x^2 + 1)^2 > 0$ everywhere, the sign of $f'(x)$ is determined by $1 - x^2$. The critical points are $x = -1$ and $x = 1$.

- On $(-\infty, -1)$: $1 - x^2 < 0$, so $f'(x) < 0$; $f$ is strictly decreasing.
- On $(-1, 1)$: $1 - x^2 > 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(1, \infty)$: $1 - x^2 < 0$, so $f'(x) < 0$; $f$ is strictly decreasing.

Evaluating at the critical points:

$$
f(-1) = \frac{-1}{(-1)^2 + 1} = -\frac{1}{2}, \qquad f(1) = \frac{1}{1^2 + 1} = \frac{1}{2}.
$$

Because $f$ decreases to $-\frac{1}{2}$ from $0^-$, increases from $-\frac{1}{2}$ to $\frac{1}{2}$, and decreases from $\frac{1}{2}$ back toward $0^+$:

- $\left(-1, -\frac{1}{2}\right)$ is both a local minimum and the **global minimum**.
- $\left(1, \frac{1}{2}\right)$ is both a local maximum and the **global maximum**.

The range of $f$ is $\left[-\frac{1}{2}, \frac{1}{2}\right]$. (Note also that $f'(0) = 1$, so the curve crosses the origin at a $45^\circ$ angle.)

### 6. Second Derivative, Convexity/Concavity, and Inflection Points

Differentiating $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2}$ via the quotient rule gives

$$
\begin{aligned}
f''(x) &= \frac{-2x(x^2 + 1)^2 - (1 - x^2) \cdot 2(x^2 + 1)(2x)}{(x^2 + 1)^4} \\
       &= \frac{2x\bigl[-(x^2 + 1) - 2(1 - x^2)\bigr]}{(x^2 + 1)^3} \\
       &= \frac{2x(-x^2 - 1 - 2 + 2x^2)}{(x^2 + 1)^3} \\
       &= \frac{2x(x^2 - 3)}{(x^2 + 1)^3} \\
       &= \frac{2x(x + \sqrt{3})(x - \sqrt{3})}{(x^2 + 1)^3}.
\end{aligned}
$$

Since $(x^2 + 1)^3 > 0$ for all $x \in \mathbb{R}$, the zeros of $f''$ are $x = -\sqrt{3}$, $x = 0$, and $x = \sqrt{3}$ (with $\sqrt{3} \approx 1.732$). Evaluating the sign on each subinterval:

- On $(-\infty, -\sqrt{3})$: $x < 0$ and $x^2 - 3 > 0$, so $f''(x) < 0$; strictly concave (concave down).
- On $(-\sqrt{3}, 0)$: $x < 0$ and $x^2 - 3 < 0$, so $f''(x) > 0$; strictly convex (concave up).
- On $(0, \sqrt{3})$: $x > 0$ and $x^2 - 3 < 0$, so $f''(x) < 0$; strictly concave (concave down).
- On $(\sqrt{3}, \infty)$: $x > 0$ and $x^2 - 3 > 0$, so $f''(x) > 0$; strictly convex (concave up).

Evaluating $f$ at $x = \pm\sqrt{3}$ and $x = 0$:

$$
f(-\sqrt{3}) = -\frac{\sqrt{3}}{4} \approx -0.433, \qquad f(0) = 0, \qquad f(\sqrt{3}) = \frac{\sqrt{3}}{4} \approx 0.433.
$$

Since $f''$ changes sign across each of these points, all three are inflection points:

$$
\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right), \qquad (0, 0), \qquad \left(\sqrt{3}, \frac{\sqrt{3}}{4}\right).
$$

As a consistency check, $f''(-1) = \frac{2(-1)(-2)}{8} = \frac{1}{2} > 0$ (local minimum) and $f''(1) = \frac{2(1)(-2)}{8} = -\frac{1}{2} < 0$ (local maximum).

### 7. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, -\sqrt{3})$ | $-$ | $-$ | Strictly decreasing, concave down, tends to $0^-$ as $x \to -\infty$ |
| $x = -\sqrt{3}$ | $-\frac{1}{8}$ | $0$ | Inflection point $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$ |
| $(-\sqrt{3}, -1)$ | $-$ | $+$ | Strictly decreasing, concave up |
| $x = -1$ | $0$ | $\frac{1}{2} > 0$ | Local and global minimum $\left(-1, -\frac{1}{2}\right)$ |
| $(-1, 0)$ | $+$ | $+$ | Strictly increasing, concave up |
| $x = 0$ | $1$ | $0$ | Zero and inflection point $(0, 0)$ |
| $(0, 1)$ | $+$ | $-$ | Strictly increasing, concave down |
| $x = 1$ | $0$ | $-\frac{1}{2} < 0$ | Local and global maximum $\left(1, \frac{1}{2}\right)$ |
| $(1, \sqrt{3})$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = \sqrt{3}$ | $-\frac{1}{8}$ | $0$ | Inflection point $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ |
| $(\sqrt{3}, \infty)$ | $-$ | $+$ | Strictly decreasing, concave up, tends to $0^+$ as $x \to +\infty$ |

### 8. Graph

![Graph of f(x) = x/(x^2 + 1) showing odd symmetry, global extrema, three inflection points, and horizontal asymptote y=0](images/problem_10_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain\;and\;parity:} &\quad D = \mathbb{R},\quad \mathrm{odd\;function} \\
\mathrm{Zero\;and\;intercepts:} &\quad (0, 0) \\
\mathrm{Horizontal\;asymptote:} &\quad y = 0 \quad (\lim_{x \to -\infty} f(x) = 0^-,\; \lim_{x \to +\infty} f(x) = 0^+) \\
\mathrm{Increasing / decreasing:} &\quad \mathrm{inc.}\; (-1, 1);\quad \mathrm{dec.}\; (-\infty, -1) \;\mathrm{and}\; (1, \infty) \\
\mathrm{Global\;extrema:} &\quad \mathrm{min}\;\left(-1, -\frac{1}{2}\right),\quad \mathrm{max}\;\left(1, \frac{1}{2}\right) \\
\mathrm{Convex / concave:} &\quad \mathrm{convex}\; (-\sqrt{3}, 0) \cup (\sqrt{3}, \infty);\quad \mathrm{concave}\; (-\infty, -\sqrt{3}) \cup (0, \sqrt{3}) \\
\mathrm{Inflection\;points:} &\quad \left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right),\quad (0, 0),\quad \left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)
\end{aligned}
$$
