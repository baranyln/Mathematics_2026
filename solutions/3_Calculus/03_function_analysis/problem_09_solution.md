# Problem 09 Solution

## Question

Analyze the asymptotes of

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $\lvert x \rvert$.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies polynomial long division to extract the oblique asymptote, explicit one-sided limits for the vertical asymptote, and complete first- and second-derivative verification of the graph's features.

## Solution

### 1. Domain, Regularity, Symmetry, and Intercepts

The denominator vanishes when $x - 1 = 0$, i.e., $x = 1$. Thus the domain is

$$
D = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, \infty).
$$

As a rational function, $f$ is continuous and infinitely differentiable everywhere on $D$.

Because $f(-x) = \frac{x^2 + 1}{-x - 1} = -\frac{x^2 + 1}{x + 1}$ equals neither $f(x)$ nor $-f(x)$, $f$ is neither even nor odd. (From the decomposition derived below, $f(1 + h) + f(1 - h) = 4$ for all $h \neq 0$, so the graph has point symmetry about $(1, 2)$, the intersection of its two asymptotes.)

**Intercepts:**

- The numerator satisfies $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, so there are no $x$-intercepts.
- The $y$-intercept is $f(0) = \frac{0^2 + 1}{0 - 1} = -1$, giving $(0, -1)$.

### 2. Polynomial Long Division

Because the degree of the numerator ($2$) exceeds the degree of the denominator ($1$) by exactly $1$, the function admits an oblique (slant) asymptote. Dividing $x^2 + 1$ by $x - 1$:

1. Divide the leading terms: $\frac{x^2}{x} = x$. Multiply $x(x - 1) = x^2 - x$ and subtract:
   $(x^2 + 1) - (x^2 - x) = x + 1$.
2. Divide the leading terms again: $\frac{x}{x} = 1$. Multiply $1(x - 1) = x - 1$ and subtract:
   $(x + 1) - (x - 1) = 2$.

The quotient is $x + 1$ and the constant remainder is $2$:

$$
x^2 + 1 = (x + 1)(x - 1) + 2.
$$

Therefore, for every $x \neq 1$,

$$
f(x) = \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}.
$$

### 3. Why the Remainder Term Vanishes for Large $\lvert x \rvert$

The vertical distance between the graph $y = f(x)$ and the line $y = x + 1$ is given by the remainder term:

$$
f(x) - (x + 1) = \frac{2}{x - 1}.
$$

The numerator $2$ is fixed and constant, whereas the magnitude of the denominator $\lvert x - 1 \rvert$ grows without bound as $\lvert x \rvert \to \infty$ (by the reverse triangle inequality, $\lvert x - 1 \rvert \ge \lvert x \rvert - 1 \to +\infty$). Therefore,

$$
\left\lvert \frac{2}{x - 1} \right\rvert \le \frac{2}{\lvert x \rvert - 1} \longrightarrow 0 \quad \mathrm{as}\; \lvert x \rvert \to \infty.
$$

Formally,

$$
\lim_{x \to -\infty} \bigl[f(x) - (x + 1)\bigr] = \lim_{x \to -\infty} \frac{2}{x - 1} = 0^-, \qquad
\lim_{x \to +\infty} \bigl[f(x) - (x + 1)\bigr] = \lim_{x \to +\infty} \frac{2}{x - 1} = 0^+.
$$

This proves that $y = x + 1$ is an **oblique asymptote** at both ends: the graph approaches the line from below as $x \to -\infty$ and from above as $x \to +\infty$.

### 4. Vertical and Horizontal Asymptotes

**Vertical asymptote at $x = 1$:** Examining the one-sided limits using the decomposed form:

$$
\begin{aligned}
\lim_{x \to 1^-} \left(x + 1 + \frac{2}{x - 1}\right) &= 2 + (-\infty) = -\infty, \\
\lim_{x \to 1^+} \left(x + 1 + \frac{2}{x - 1}\right) &= 2 + (+\infty) = +\infty.
\end{aligned}
$$

Hence $x = 1$ is a vertical asymptote.

**Horizontal asymptote:** Evaluating the limits at infinity gives

$$
\lim_{x \to -\infty} f(x) = -\infty, \qquad \lim_{x \to +\infty} f(x) = +\infty.
$$

Because neither limit is finite, there is no horizontal asymptote.

### 5. First and Second Derivatives (Complete Verification)

Differentiating $f(x) = x + 1 + 2(x - 1)^{-1}$ yields

$$
f'(x) = 1 - \frac{2}{(x - 1)^2} = \frac{(x - 1)^2 - 2}{(x - 1)^2} = \frac{x^2 - 2x - 1}{(x - 1)^2}.
$$

Setting $f'(x) = 0$ gives $(x - 1)^2 = 2$, so the critical points are

$$
x = 1 - \sqrt{2} \approx -0.414 \quad \mathrm{and} \quad x = 1 + \sqrt{2} \approx 2.414.
$$

Since $(x - 1)^2 > 0$ on $D$, the sign of $f'(x)$ matches the sign of $(x - 1)^2 - 2$:

- On $(-\infty, 1 - \sqrt{2})$: $f'(x) > 0$, strictly increasing.
- On $(1 - \sqrt{2}, 1)$: $f'(x) < 0$, strictly decreasing.
- On $(1, 1 + \sqrt{2})$: $f'(x) < 0$, strictly decreasing.
- On $(1 + \sqrt{2}, \infty)$: $f'(x) > 0$, strictly increasing.

The extrema values are

$$
\begin{aligned}
f(1 - \sqrt{2}) &= (2 - \sqrt{2}) + \frac{2}{-\sqrt{2}} = 2 - 2\sqrt{2} \approx -0.828 \quad \mathrm{(local\;maximum)}, \\
f(1 + \sqrt{2}) &= (2 + \sqrt{2}) + \frac{2}{\sqrt{2}} = 2 + 2\sqrt{2} \approx 4.828 \quad \mathrm{(local\;minimum)}.
\end{aligned}
$$

There are no global extrema.

The second derivative is

$$
f''(x) = \frac{4}{(x - 1)^3}.
$$

- On $(-\infty, 1)$: $f''(x) < 0$, strictly concave (concave downward).
- On $(1, \infty)$: $f''(x) > 0$, strictly convex (concave upward).

There are no inflection points because $x = 1 \notin D$.

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 1 - \sqrt{2})$ | $+$ | $-$ | Strictly increasing, concave down (below $y = x + 1$) |
| $x = 1 - \sqrt{2}$ | $0$ | $-\sqrt{2} < 0$ | Local maximum $(1 - \sqrt{2}, 2 - 2\sqrt{2})$ |
| $(1 - \sqrt{2}, 1)$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = 1$ | undef. | undef. | Vertical asymptote ($-\infty$ left, $+\infty$ right) |
| $(1, 1 + \sqrt{2})$ | $-$ | $+$ | Strictly decreasing, concave up |
| $x = 1 + \sqrt{2}$ | $0$ | $\sqrt{2} > 0$ | Local minimum $(1 + \sqrt{2}, 2 + 2\sqrt{2})$ |
| $(1 + \sqrt{2}, \infty)$ | $+$ | $+$ | Strictly increasing, concave up (above $y = x + 1$) |

### 7. Graph

![Graph of f(x) = (x^2 + 1)/(x - 1) showing vertical asymptote x=1, oblique asymptote y=x+1, and local extrema](images/problem_09_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Division\;form:} &\quad f(x) = x + 1 + \frac{2}{x - 1} \quad (x \neq 1) \\
\mathrm{Vertical\;asymptote:} &\quad x = 1 \\
\mathrm{Oblique\;asymptote:} &\quad y = x + 1 \quad \left(\mathrm{since}\; \lim_{x \to \pm\infty} \frac{2}{x - 1} = 0\right) \\
\mathrm{Horizontal\;asymptote:} &\quad \mathrm{none} \\
\mathrm{Local\;extrema:} &\quad \mathrm{max}\;(1 - \sqrt{2}, 2 - 2\sqrt{2}),\quad \mathrm{min}\;(1 + \sqrt{2}, 2 + 2\sqrt{2})
\end{aligned}
$$
