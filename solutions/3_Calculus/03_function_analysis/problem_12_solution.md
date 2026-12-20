# Problem 12 Solution

## Question

Analyze

$$
f(x) = \lvert x^2 - 4 \rvert.
$$

First sketch $x^2 - 4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` and `cases` with every row on a new line, no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`), and `\lvert`/`\rvert` inside Markdown tables. Mathematically, the solution converts the absolute value to piecewise form, tests differentiability rigorously using one-sided difference quotients, and connects the analytic result to the geometry of reflection across the $x$-axis.

## Solution

### 1. Auxiliary Function $h(x) = x^2 - 4$ and Effect of the Absolute Value

Consider first the auxiliary quadratic function

$$
h(x) = x^2 - 4 = (x - 2)(x + 2).
$$

- Domain: $\mathbb{R}$, smooth and even.
- $x$-intercepts: $(-2, 0)$ and $(2, 0)$.
- Vertex (global minimum): $(0, -4)$.
- Sign: $h(x) \ge 0$ for $\lvert x \rvert \ge 2$, and $h(x) < 0$ for $-2 < x < 2$.

Applying the absolute value leaves every non-negative portion unchanged and reflects every negative portion across the $x$-axis (replacing $y$ by $-y$):

$$
f(x) = \lvert x^2 - 4 \rvert =
\begin{cases}
x^2 - 4, & x \le -2, \\
4 - x^2, & -2 < x < 2, \\
x^2 - 4, & x \ge 2.
\end{cases}
$$

In particular, the downward arc on $(-2, 2)$ with minimum $(0, -4)$ is flipped upward into an arch with peak $(0, 4)$, while the two outer rays on $(-\infty, -2]$ and $[2, \infty)$ stay fixed.

### 2. Domain, Continuity, Symmetry, Intercepts, and Limits

- **Domain:** $D = \mathbb{R} = (-\infty, \infty)$.
- **Continuity:** As the composition of the continuous functions $u \mapsto \lvert u \rvert$ and $x \mapsto x^2 - 4$, $f$ is continuous everywhere on $\mathbb{R}$.
- **Symmetry:** $f(-x) = \lvert (-x)^2 - 4 \rvert = \lvert x^2 - 4 \rvert = f(x)$, so $f$ is **even** (symmetric about the $y$-axis).
- **Intercepts:** $y$-intercept is $f(0) = 4$, giving $(0, 4)$. The $x$-intercepts are $(-2, 0)$ and $(2, 0)$.
- **Sign and range:** $f(x) \ge 0$ everywhere, with range $[0, \infty)$.
- **Limits and asymptotes:** $\lim_{x \to \pm\infty} f(x) = \lim_{x \to \pm\infty} (x^2 - 4) = +\infty$. There are no vertical, horizontal, or oblique asymptotes.

### 3. Differentiability and Points Where $f'$ Does Not Exist

On each open interval $(-\infty, -2)$, $(-2, 2)$, and $(2, \infty)$, $f$ agrees with a polynomial and is therefore smooth:

$$
f'(x) =
\begin{cases}
2x, & x < -2, \\
-2x, & -2 < x < 2, \\
2x, & x > 2.
\end{cases}
$$

At the boundary points $x = -2$ and $x = 2$, the one-sided derivatives must be compared using the definition of the derivative.

**At $x = -2$:**

$$
\begin{aligned}
f'_-(-2) &= \lim_{h \to 0^-} \frac{\bigl((-2 + h)^2 - 4\bigr) - 0}{h} = \lim_{h \to 0^-} \frac{-4h + h^2}{h} = \lim_{h \to 0^-} (-4 + h) = -4, \\
f'_+(-2) &= \lim_{h \to 0^+} \frac{\bigl(4 - (-2 + h)^2\bigr) - 0}{h} = \lim_{h \to 0^+} \frac{4h - h^2}{h} = \lim_{h \to 0^+} (4 - h) = 4.
\end{aligned}
$$

Since $f'_-(-2) = -4 \neq 4 = f'_+(-2)$, **$f'(-2)$ does not exist**.

**At $x = 2$:**

$$
\begin{aligned}
f'_-(2) &= \lim_{h \to 0^-} \frac{\bigl(4 - (2 + h)^2\bigr) - 0}{h} = \lim_{h \to 0^-} \frac{-4h - h^2}{h} = \lim_{h \to 0^-} (-4 - h) = -4, \\
f'_+(2) &= \lim_{h \to 0^+} \frac{\bigl((2 + h)^2 - 4\bigr) - 0}{h} = \lim_{h \to 0^+} \frac{4h + h^2}{h} = \lim_{h \to 0^+} (4 + h) = 4.
\end{aligned}
$$

Since $f'_-(2) = -4 \neq 4 = f'_+(2)$, **$f'(2)$ does not exist**.

**Geometric justification:** The original parabola $h(x) = x^2 - 4$ crosses the $x$-axis transversely (non-tangentially) at $x = -2$ with slope $h'(-2) = -4$ and at $x = 2$ with slope $h'(2) = 4$. Reflecting the negative middle arc across the $x$-axis negates the slope on the inner side of each root while leaving the outer side unchanged. This produces sharp V-shaped **corners** at $(-2, 0)$ and $(2, 0)$, where the left and right one-sided tangent lines meet at nonzero angles with slopes $-4$ and $+4$. Consequently, no single tangent line exists at either point.

### 4. Critical Points, Monotonicity, Extrema, and Concavity

The critical points in $\mathbb{R}$ are:

- $x = 0$, where $f'(0) = 0$;
- $x = -2$ and $x = 2$, where $f'$ does not exist.

Analyzing the sign of $f'(x)$ on the four open intervals:

- On $(-\infty, -2)$: $f'(x) = 2x < 0$, strictly decreasing.
- On $(-2, 0)$: $f'(x) = -2x > 0$, strictly increasing.
- On $(0, 2)$: $f'(x) = -2x < 0$, strictly decreasing.
- On $(2, \infty)$: $f'(x) = 2x > 0$, strictly increasing.

Therefore:

- **Local and global minima:** $(-2, 0)$ and $(2, 0)$ (since $f(x) \ge 0 = f(\pm 2)$ everywhere).
- **Local maximum:** $(0, 4)$ (not global, since $\lim_{x \to \pm\infty} f(x) = +\infty$).

The second derivative on the open intervals where $f$ is smooth is

$$
f''(x) =
\begin{cases}
2, & x < -2 \;\mathrm{or}\; x > 2, \\
-2, & -2 < x < 2.
\end{cases}
$$

- Strictly convex (concave upward) on $(-\infty, -2)$ and $(2, \infty)$.
- Strictly concave (concave downward) on $(-2, 2)$.
- Because $f$ fails to be differentiable at $x = \pm 2$ (no tangent line exists there), $(-2, 0)$ and $(2, 0)$ are sharp corners, **not** inflection points.

### 5. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, -2)$ | $-$ | $+2$ | Strictly decreasing, concave up |
| $x = -2$ | undef. ($f'_- = -4$, $f'_+ = 4$) | undef. | Corner; local and global minimum $(-2, 0)$ |
| $(-2, 0)$ | $+$ | $-2$ | Strictly increasing, concave down |
| $x = 0$ | $0$ | $-2 < 0$ | Local maximum $(0, 4)$ |
| $(0, 2)$ | $-$ | $-2$ | Strictly decreasing, concave down |
| $x = 2$ | undef. ($f'_- = -4$, $f'_+ = 4$) | undef. | Corner; local and global minimum $(2, 0)$ |
| $(2, \infty)$ | $+$ | $+2$ | Strictly increasing, concave up |

### 6. Graphs

![Side-by-side graphs of auxiliary parabola h(x) = x^2 - 4 and reflected curve f(x) = |x^2 - 4| with non-differentiable corners marked](images/problem_12_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain\;and\;parity:} &\quad D = \mathbb{R},\quad \mathrm{even\;function,\;continuous\;everywhere} \\
\mathrm{Non{-}differentiable\;points:} &\quad x = -2 \;\mathrm{and}\; x = 2 \quad (f'_- = -4 \neq 4 = f'_+) \\
\mathrm{Increasing:} &\quad (-2, 0) \;\mathrm{and}\; (2, \infty) \\
\mathrm{Decreasing:} &\quad (-\infty, -2) \;\mathrm{and}\; (0, 2) \\
\mathrm{Local\;and\;global\;minima:} &\quad (-2, 0) \;\mathrm{and}\; (2, 0) \\
\mathrm{Local\;maximum:} &\quad (0, 4) \quad \mathrm{(no\;global\;maximum,\;no\;inflection\;points)}
\end{aligned}
$$
