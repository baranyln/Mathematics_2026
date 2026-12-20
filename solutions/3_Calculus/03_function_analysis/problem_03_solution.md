# Problem 03 Solution

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x) = \frac{x + 1}{x - 2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution follows the rational-function analysis procedure: denominator restrictions, decomposition via division, one-sided and infinite limits for asymptotes, derivative sign analysis on disjoint intervals, and concavity classification.

## Solution

### 1. Domain, Regularity, and Symmetry

The denominator vanishes when $x - 2 = 0$, i.e., $x = 2$. Therefore, the domain is

$$
D = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty).
$$

As a rational function, $f$ is continuous and infinitely differentiable everywhere on $D$.

Checking parity gives

$$
f(-x) = \frac{-x + 1}{-x - 2} = \frac{x - 1}{x + 2},
$$

which equals neither $f(x)$ nor $-f(x)$, so $f$ is neither even nor odd.

Rewriting $f(x)$ via polynomial division reveals its shifted-hyperbola structure:

$$
f(x) = \frac{(x - 2) + 3}{x - 2} = 1 + \frac{3}{x - 2}.
$$

From this form, for any $h \neq 0$,

$$
f(2 + h) + f(2 - h) = \left(1 + \frac{3}{h}\right) + \left(1 - \frac{3}{h}\right) = 2,
$$

so the graph has central (point) symmetry about $(2, 1)$.

### 2. Intercepts (Zeros)

The $x$-intercept (zero) occurs where the numerator vanishes within the domain:

$$
x + 1 = 0 \implies x = -1 \in D,
$$

giving $(-1, 0)$.

The $y$-intercept is

$$
f(0) = \frac{0 + 1}{0 - 2} = -\frac{1}{2},
$$

giving $\left(0, -\frac{1}{2}\right)$.

### 3. Limits and Asymptotes

**Vertical asymptote at $x = 2$:** Examining the one-sided limits as $x \to 2$ gives

$$
\begin{aligned}
\lim_{x \to 2^-} \frac{x + 1}{x - 2} &= \lim_{x \to 2^-} \left(1 + \frac{3}{x - 2}\right) = -\infty, \\
\lim_{x \to 2^+} \frac{x + 1}{x - 2} &= \lim_{x \to 2^+} \left(1 + \frac{3}{x - 2}\right) = +\infty.
\end{aligned}
$$

Hence the line $x = 2$ is a vertical asymptote.

**Horizontal asymptote at $y = 1$:** Evaluating the limits as $x \to \pm\infty$ gives

$$
\begin{aligned}
\lim_{x \to -\infty} \frac{x + 1}{x - 2} &= \lim_{x \to -\infty} \left(1 + \frac{3}{x - 2}\right) = 1^-, \\
\lim_{x \to +\infty} \frac{x + 1}{x - 2} &= \lim_{x \to +\infty} \left(1 + \frac{3}{x - 2}\right) = 1^+.
\end{aligned}
$$

Thus $y = 1$ is a horizontal asymptote at both ends: the graph approaches $y = 1$ from below as $x \to -\infty$ and from above as $x \to +\infty$. Because finite horizontal asymptotes exist at both $\pm\infty$, there are no oblique asymptotes.

### 4. First Derivative, Monotonicity, and Extrema

Applying the quotient rule (or differentiating $1 + 3(x - 2)^{-1}$) yields

$$
\begin{aligned}
f'(x) &= \frac{1 \cdot (x - 2) - (x + 1) \cdot 1}{(x - 2)^2} \\
      &= \frac{x - 2 - x - 1}{(x - 2)^2} \\
      &= -\frac{3}{(x - 2)^2}.
\end{aligned}
$$

For every $x \in D$, $(x - 2)^2 > 0$, so $f'(x) < 0$ everywhere on $D$. There are no critical points in $D$ and no local or global extrema.

- On $(-\infty, 2)$: $f'(x) < 0$, so $f$ is strictly decreasing.
- On $(2, \infty)$: $f'(x) < 0$, so $f$ is strictly decreasing.

Monotonicity must be stated on each interval separately, not on the union $(-\infty, 2) \cup (2, \infty)$: for example, $0 < 3$, yet $f(0) = -\frac{1}{2} < 4 = f(3)$.

### 5. Second Derivative and Concavity

Differentiating $f'(x) = -3(x - 2)^{-2}$ gives

$$
f''(x) = \frac{6}{(x - 2)^3}.
$$

- On $(-\infty, 2)$: $(x - 2)^3 < 0$, so $f''(x) < 0$; the graph is strictly concave (concave downward).
- On $(2, \infty)$: $(x - 2)^3 > 0$, so $f''(x) > 0$; the graph is strictly convex (concave upward).

Although the concavity switches sign across $x = 2$, the function is undefined at $x = 2$, so there are no inflection points.

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 2)$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = 2$ | undef. | undef. | Vertical asymptote ($-\infty$ from left, $+\infty$ from right) |
| $(2, \infty)$ | $-$ | $+$ | Strictly decreasing, concave up |

### 7. Graph

![Graph of f(x) = (x+1)/(x-2) with vertical asymptote x=2, horizontal asymptote y=1, intercepts, and center of symmetry](images/problem_03_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain:} &\quad D = (-\infty, 2) \cup (2, \infty) \\
\mathrm{Intercepts:} &\quad (-1, 0) \;\mathrm{and}\; \left(0, -\frac{1}{2}\right) \\
\mathrm{Asymptotes:} &\quad x = 2 \;\mathrm{(vertical)},\quad y = 1 \;\mathrm{(horizontal)} \\
\mathrm{Decreasing:} &\quad (-\infty, 2) \;\mathrm{and}\; (2, \infty) \;\mathrm{(separately)} \\
\mathrm{Extrema\;and\;inflection\;points:} &\quad \mathrm{none}
\end{aligned}
$$
