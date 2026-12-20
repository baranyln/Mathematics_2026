# Problem 14 Solution

## Question

It is known that

$$
f'(x) = (x - 1)(x + 2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x
$$

verify that $g'(x) = (x - 1)(x + 2)$, and compare the specific graph with the earlier qualitative sketch.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution reconstructs monotonicity, extrema locations, and concavity directly from $f'(x)$ and $f''(x)$, then verifies the specific antiderivative $g(x)$ and relates it to the general family $g(x) + C$.

## Solution

### 1. Reconstructing Monotonicity, Extrema, and Concavity from $f'(x)$

Because $f'(x) = (x - 1)(x + 2) = x^2 + x - 2$ is defined everywhere on $\mathbb{R}$, any function $f$ with this derivative is differentiable—and therefore continuous—on all of $\mathbb{R}$. Its domain is $D = \mathbb{R}$, and it has no vertical asymptotes.

**Critical points:** Setting $f'(x) = 0$ yields

$$
(x - 1)(x + 2) = 0 \implies x = -2 \quad \mathrm{or} \quad x = 1.
$$

**Sign of $f'(x)$ and monotonicity:** The quadratic $f'(x) = (x - 1)(x + 2)$ opens upward, so analyzing the factor signs across the three intervals gives:

- On $(-\infty, -2)$: $(x - 1) < 0$ and $(x + 2) < 0$, so $f'(x) > 0$; $f$ is **strictly increasing**.
- On $(-2, 1)$: $(x - 1) < 0$ and $(x + 2) > 0$, so $f'(x) < 0$; $f$ is **strictly decreasing**.
- On $(1, \infty)$: $(x - 1) > 0$ and $(x + 2) > 0$, so $f'(x) > 0$; $f$ is **strictly increasing**.

**Locations of local extrema:** By the First Derivative Test:

- At $x = -2$: $f'$ changes sign from $+$ to $-$, so $f$ has a **local maximum** at $x = -2$.
- At $x = 1$: $f'$ changes sign from $-$ to $+$, so $f$ has a **local minimum** at $x = 1$.

Notice that $f'(x)$ determines only the $x$-coordinates of the extrema and the qualitative shape—not the exact $y$-values—because adding any constant $C \in \mathbb{R}$ leaves the derivative unchanged.

**Concavity and inflection point from $f''(x)$:** Differentiating $f'(x) = x^2 + x - 2$ yields

$$
f''(x) = 2x + 1.
$$

Setting $f''(x) = 0$ gives the unique inflection $x$-coordinate $x = -\frac{1}{2}$ (which is also the exact midpoint of $-2$ and $1$):

- On $\left(-\infty, -\frac{1}{2}\right)$: $f''(x) < 0$, strictly concave (concave downward).
- On $\left(-\frac{1}{2}, \infty\right)$: $f''(x) > 0$, strictly convex (concave upward).

Moreover, $f''(-2) = -3 < 0$ confirms the local maximum at $x = -2$, and $f''(1) = 3 > 0$ confirms the local minimum at $x = 1$. Since $f'(x) \to +\infty$ as $x \to \pm\infty$, $f(x) \to -\infty$ as $x \to -\infty$ and $f(x) \to +\infty$ as $x \to +\infty$, so there are no global extrema.

### 2. Verification of $g(x)$

For

$$
g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x,
$$

differentiating term by term yields

$$
\begin{aligned}
g'(x) &= \frac{3x^2}{3} + \frac{2x}{2} - 2 \\
      &= x^2 + x - 2 \\
      &= (x - 1)(x + 2) \\
      &= f'(x).
\end{aligned}
$$

Thus $g'(x) = (x - 1)(x + 2)$ identically on $\mathbb{R}$. By the Mean Value Theorem, any function $f$ satisfying $f'(x) = (x - 1)(x + 2)$ on $\mathbb{R}$ has the form

$$
f(x) = g(x) + C = \frac{x^3}{3} + \frac{x^2}{2} - 2x + C
$$

for some real constant $C$.

### 3. Exact Features of $g(x)$ and Comparison with the Qualitative Sketch

Evaluating $g$ at the key points fixes all vertical positions:

$$
\begin{aligned}
g(-2) &= \frac{(-2)^3}{3} + \frac{(-2)^2}{2} - 2(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3} \approx 3.333, \\
g\left(-\frac{1}{2}\right) &= \frac{(-1/2)^3}{3} + \frac{(-1/2)^2}{2} - 2\left(-\frac{1}{2}\right) = -\frac{1}{24} + \frac{1}{8} + 1 = \frac{13}{12} \approx 1.083, \\
g(1) &= \frac{1^3}{3} + \frac{1^2}{2} - 2(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6} \approx -1.167.
\end{aligned}
$$

**Intercepts of $g$:**

- $y$-intercept: $g(0) = 0$, giving $(0, 0)$.
- $x$-intercepts: $g(x) = x\left(\frac{x^2}{3} + \frac{x}{2} - 2\right) = \frac{x}{6}(2x^2 + 3x - 12) = 0$, giving $x = 0$ and

$$
x = \frac{-3 \pm \sqrt{9 - 4(2)(-12)}}{4} = \frac{-3 \pm \sqrt{105}}{4} \quad (\approx -3.312 \;\mathrm{and}\; 1.812).
$$

**Comparison:** The specific curve $y = g(x)$ corresponds to the choice $C = 0$ in the family $f(x) = g(x) + C$ (anchored at the origin). It has the exact same monotonicity intervals, the exact same extrema abscissas ($x = -2$ and $x = 1$), the exact same inflection abscissa ($x = -\frac{1}{2}$), and the exact same vertical span between extrema ($g(-2) - g(1) = \frac{10}{3} + \frac{7}{6} = \frac{9}{2}$) as every other qualitative sketch derived from $f'(x)$. Different choices of $C$ simply translate the entire curve vertically without altering its shape.

### 4. Variation and Concavity Summary Table

| Interval / Point | $f'(x) = g'(x)$ | $f''(x) = g''(x)$ | Behavior of $f(x) = g(x) + C$ | Value for $g(x)$ ($C = 0$) |
| :--- | :---: | :---: | :--- | :--- |
| $(-\infty, -2)$ | $+$ | $-$ | Strictly increasing, concave down | $(-\infty, \frac{10}{3})$ |
| $x = -2$ | $0$ | $-3 < 0$ | Local maximum | $\left(-2, \frac{10}{3}\right)$ |
| $\left(-2, -\frac{1}{2}\right)$ | $-$ | $-$ | Strictly decreasing, concave down | $\left(\frac{13}{12}, \frac{10}{3}\right)$ |
| $x = -\frac{1}{2}$ | $-\frac{9}{4}$ | $0$ | Inflection point | $\left(-\frac{1}{2}, \frac{13}{12}\right)$ |
| $\left(-\frac{1}{2}, 1\right)$ | $-$ | $+$ | Strictly decreasing, concave up | $\left(-\frac{7}{6}, \frac{13}{12}\right)$ |
| $x = 1$ | $0$ | $3 > 0$ | Local minimum | $\left(1, -\frac{7}{6}\right)$ |
| $(1, \infty)$ | $+$ | $+$ | Strictly increasing, concave up | $\left(-\frac{7}{6}, \infty\right)$ |

### 5. Graph

![Graph of the antiderivative family g(x) + C for C = -2, 0, 2 highlighting g(x) with its extrema and inflection point](images/problem_14_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Increasing:} &\quad (-\infty, -2) \;\mathrm{and}\; (1, \infty) \\
\mathrm{Decreasing:} &\quad (-2, 1) \\
\mathrm{Extrema\;locations:} &\quad \mathrm{local\;max\;at}\; x = -2,\quad \mathrm{local\;min\;at}\; x = 1 \\
\mathrm{Inflection\;location:} &\quad x = -\frac{1}{2} \\
\mathrm{Verification:} &\quad g'(x) = x^2 + x - 2 = (x - 1)(x + 2) = f'(x) \\
\mathrm{Extrema\;of}\; g: &\quad \left(-2, \frac{10}{3}\right) \;\mathrm{(max)},\quad \left(1, -\frac{7}{6}\right) \;\mathrm{(min)}
\end{aligned}
$$
