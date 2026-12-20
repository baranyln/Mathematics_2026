# Problem 08 Solution

## Question

For

$$
f(x) = x^4 - 4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution combines parity analysis, the first and second derivative tests, and sign analysis of $f''(x)$ to determine curvature and inflection points.

## Solution

### 1. Domain, Regularity, and Symmetry

As a quartic polynomial, $f(x) = x^4 - 4x^2$ has domain $D = \mathbb{R} = (-\infty, \infty)$ and is continuous and infinitely differentiable everywhere on $\mathbb{R}$.

Checking parity gives

$$
f(-x) = (-x)^4 - 4(-x)^2 = x^4 - 4x^2 = f(x) \quad \mathrm{for\;all}\; x \in \mathbb{R}.
$$

Thus $f$ is an even function, so its graph is symmetric with respect to the $y$-axis.

### 2. Intercepts

The $y$-intercept is $f(0) = 0$, giving $(0, 0)$.

To find the $x$-intercepts, factor $f(x)$:

$$
x^4 - 4x^2 = x^2(x^2 - 4) = x^2(x - 2)(x + 2) = 0,
$$

which yields $x = -2$, $x = 0$ (double root), and $x = 2$. The $x$-intercepts are $(-2, 0)$, $(0, 0)$, and $(2, 0)$.

### 3. Limits and Asymptotes

The leading term $x^4$ dominates as $\lvert x \rvert \to \infty$:

$$
\lim_{x \to \pm\infty} (x^4 - 4x^2) = \lim_{x \to \pm\infty} x^4 \left(1 - \frac{4}{x^2}\right) = +\infty.
$$

Because $f$ is continuous everywhere and $\lim_{x \to \pm\infty} f(x)/x = \pm\infty$, there are no vertical, horizontal, or oblique asymptotes.

### 4. First Derivative, Monotonicity, and Extrema

Differentiating gives

$$
\begin{aligned}
f'(x) &= 4x^3 - 8x \\
      &= 4x(x^2 - 2) \\
      &= 4x(x + \sqrt{2})(x - \sqrt{2}).
\end{aligned}
$$

The critical points are $x = -\sqrt{2}$, $x = 0$, and $x = \sqrt{2}$ (with $\sqrt{2} \approx 1.414$). Analyzing the signs of the three factors over the four resulting intervals yields:

- On $(-\infty, -\sqrt{2})$: $(-)(-)(-) = -$, so $f'(x) < 0$; $f$ is strictly decreasing.
- On $(-\sqrt{2}, 0)$: $(-)(+)(-) = +$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(0, \sqrt{2})$: $(+)(+)(-) = -$, so $f'(x) < 0$; $f$ is strictly decreasing.
- On $(\sqrt{2}, \infty)$: $(+)(+)(+) = +$, so $f'(x) > 0$; $f$ is strictly increasing.

Evaluating $f$ at the critical points:

$$
\begin{aligned}
f(0) &= 0, \\
f(\pm\sqrt{2}) &= (\pm\sqrt{2})^4 - 4(\pm\sqrt{2})^2 = 4 - 8 = -4.
\end{aligned}
$$

By the First Derivative Test (and symmetry):

- $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$ are local minima. Because $\lim_{x \to \pm\infty} f(x) = +\infty$, they are also global minima with $f_{\min} = -4$.
- $(0, 0)$ is a local maximum (not global, since $f$ is unbounded above).

### 5. Second Derivative, Convexity/Concavity, and Inflection Points

Differentiating $f'(x) = 4x^3 - 8x$ gives

$$
\begin{aligned}
f''(x) &= 12x^2 - 8 \\
       &= 4(3x^2 - 2).
\end{aligned}
$$

Setting $f''(x) = 0$ yields the candidate inflection points:

$$
3x^2 - 2 = 0 \implies x^2 = \frac{2}{3} \implies x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3} \approx \pm 0.816.
$$

Analyzing the sign of $f''(x) = 4(3x^2 - 2)$:

- On $\left(-\infty, -\frac{\sqrt{6}}{3}\right)$: $x^2 > \frac{2}{3}$, so $f''(x) > 0$; $f$ is strictly convex (concave upward).
- On $\left(-\frac{\sqrt{6}}{3}, \frac{\sqrt{6}}{3}\right)$: $x^2 < \frac{2}{3}$, so $f''(x) < 0$; $f$ is strictly concave (concave downward).
- On $\left(\frac{\sqrt{6}}{3}, \infty\right)$: $x^2 > \frac{2}{3}$, so $f''(x) > 0$; $f$ is strictly convex (concave upward).

Evaluating $f$ at $x = \pm\frac{\sqrt{6}}{3}$ (using $x^2 = \frac{2}{3}$):

$$
f\left(\pm\frac{\sqrt{6}}{3}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9} \approx -2.222.
$$

Because $f''$ changes sign across both points, the inflection points are

$$
\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right) \quad \mathrm{and} \quad \left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right).
$$

As an independent check, $f''(0) = -8 < 0$ (local maximum) and $f''(\pm\sqrt{2}) = 24 - 8 = 16 > 0$ (local minima).

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, -\sqrt{2})$ | $-$ | $+$ | Strictly decreasing, convex (concave up) |
| $x = -\sqrt{2}$ | $0$ | $16 > 0$ | Local and global minimum $(-\sqrt{2}, -4)$ |
| $\left(-\sqrt{2}, -\frac{\sqrt{6}}{3}\right)$ | $+$ | $+$ | Strictly increasing, convex (concave up) |
| $x = -\frac{\sqrt{6}}{3}$ | $\frac{16\sqrt{6}}{9}$ | $0$ | Inflection point $\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ |
| $\left(-\frac{\sqrt{6}}{3}, 0\right)$ | $+$ | $-$ | Strictly increasing, concave (concave down) |
| $x = 0$ | $0$ | $-8 < 0$ | Local maximum $(0, 0)$ |
| $\left(0, \frac{\sqrt{6}}{3}\right)$ | $-$ | $-$ | Strictly decreasing, concave (concave down) |
| $x = \frac{\sqrt{6}}{3}$ | $-\frac{16\sqrt{6}}{9}$ | $0$ | Inflection point $\left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)$ |
| $\left(\frac{\sqrt{6}}{3}, \sqrt{2}\right)$ | $-$ | $+$ | Strictly decreasing, convex (concave up) |
| $x = \sqrt{2}$ | $0$ | $16 > 0$ | Local and global minimum $(\sqrt{2}, -4)$ |
| $(\sqrt{2}, \infty)$ | $+$ | $+$ | Strictly increasing, convex (concave up) |

### 7. Graph

![Graph of f(x) = x^4 - 4x^2 showing local maximum (0, 0), global minima at (+-sqrt(2), -4), inflection points, and x-intercepts](images/problem_08_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Local\;maximum:} &\quad (0, 0) \\
\mathrm{Local\;(and\;global)\;minima:} &\quad (-\sqrt{2}, -4) \;\mathrm{and}\; (\sqrt{2}, -4) \\
\mathrm{Convex\;(concave\;up):} &\quad \left(-\infty, -\frac{\sqrt{6}}{3}\right) \;\mathrm{and}\; \left(\frac{\sqrt{6}}{3}, \infty\right) \\
\mathrm{Concave\;(concave\;down):} &\quad \left(-\frac{\sqrt{6}}{3}, \frac{\sqrt{6}}{3}\right) \\
\mathrm{Inflection\;points:} &\quad \left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right) \;\mathrm{and}\; \left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right)
\end{aligned}
$$
