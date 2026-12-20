# Problem 02 Solution

## Question

For $f(x) = x^2 - 4x + 1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding display blocks, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution combines first- and second-derivative extrema classification with algebraic completion of the square to show the equivalence between calculus and quadratic geometry.

## Solution

### 1. Domain, Regularity, Symmetry, and Intercepts

The function $f(x) = x^2 - 4x + 1$ is a quadratic polynomial, so its domain is $D = \mathbb{R} = (-\infty, \infty)$, and it is continuous and infinitely differentiable everywhere on $\mathbb{R}$.

Checking parity gives $f(-x) = x^2 + 4x + 1$, which equals neither $f(x)$ nor $-f(x)$, so $f$ is neither even nor odd. (It is, however, symmetric about the vertical line $x = 2$, as verified below.)

The $y$-intercept is $f(0) = 1$, giving $(0, 1)$. The $x$-intercepts satisfy $x^2 - 4x + 1 = 0$:

$$
x = \frac{4 \pm \sqrt{(-4)^2 - 4(1)(1)}}{2} = \frac{4 \pm \sqrt{12}}{2} = 2 \pm \sqrt{3},
$$

giving $(2 - \sqrt{3}, 0)$ and $(2 + \sqrt{3}, 0)$ (approximately $0.268$ and $3.732$).

Because $\lim_{x \to \pm\infty} (x^2 - 4x + 1) = +\infty$ and $\lim_{x \to \pm\infty} f(x)/x = \pm\infty$, the graph has no vertical, horizontal, or oblique asymptotes.

### 2. Finding the Minimum via the Derivative

Differentiating $f(x) = x^2 - 4x + 1$ yields

$$
\begin{aligned}
f'(x) &= 2x - 4 \\
      &= 2(x - 2).
\end{aligned}
$$

Setting $f'(x) = 0$ gives the unique critical point $x = 2$.

- On $(-\infty, 2)$: $f'(x) = 2(x - 2) < 0$, so $f$ is strictly decreasing.
- On $(2, \infty)$: $f'(x) = 2(x - 2) > 0$, so $f$ is strictly increasing.

The second derivative is constant and positive everywhere:

$$
f''(x) = 2 > 0 \quad \mathrm{for\;all}\; x \in \mathbb{R}.
$$

Thus $f$ is strictly convex (concave upward) on all of $\mathbb{R}$ and has no inflection points. Evaluating $f$ at $x = 2$ gives

$$
f(2) = 2^2 - 4(2) + 1 = 4 - 8 + 1 = -3.
$$

Because $f$ decreases strictly on $(-\infty, 2)$ and increases strictly on $(2, \infty)$, the point $(2, -3)$ is both the unique local minimum and the global minimum of $f$.

### 3. Comparison with the Vertex Form

Completing the square rewrites $f(x)$ in vertex form:

$$
\begin{aligned}
f(x) &= x^2 - 4x + 1 \\
     &= (x^2 - 4x + 4) - 4 + 1 \\
     &= (x - 2)^2 - 3.
\end{aligned}
$$

For every $x \in \mathbb{R}$, $(x - 2)^2 \ge 0$, with equality if and only if $x = 2$. Therefore,

$$
f(x) = (x - 2)^2 - 3 \ge -3 \quad \mathrm{for\;all}\; x \in \mathbb{R},
$$

and the minimum value $-3$ is attained uniquely at the vertex $(2, -3)$. Both methods yield the exact same minimum point $(2, -3)$.

### 4. Why Both Approaches Lead to the Same Point

Any quadratic function with $a \neq 0$ can be written in vertex form as

$$
f(x) = a(x - h)^2 + k,
$$

where $(h, k)$ is the vertex and $x = h$ is the axis of symmetry. Differentiating this general form directly using the chain rule produces

$$
f'(x) = 2a(x - h).
$$

Since $a \neq 0$, the condition $f'(x) = 0$ is algebraically equivalent to $x = h$. Geometrically, a parabola is symmetric about $x = h$, and because it is smooth, the tangent line at the vertex must be horizontal (zero slope). Thus the calculus condition $f'(x) = 0$ identifies the exact same abscissa $x = h = -\frac{b}{2a}$ as completing the square. The sign of $a$ matches the sign of the second derivative $f''(x) = 2a$: for $a > 0$, both methods confirm that $(h, k)$ is a global minimum.

### 5. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 2)$ | $-$ | $+$ | Strictly decreasing, concave up |
| $x = 2$ | $0$ | $2 > 0$ | Local and global minimum / vertex $(2, -3)$ |
| $(2, \infty)$ | $+$ | $+$ | Strictly increasing, concave up |

### 6. Graph

![Graph of f(x) = x^2 - 4x + 1 showing the vertex, axis of symmetry, horizontal tangent, and intercepts](images/problem_02_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Vertex\;form:} &\quad f(x) = (x - 2)^2 - 3 \\
\mathrm{Global\;minimum:} &\quad (2, -3),\quad f_{\min} = f(2) = -3 \\
\mathrm{Global\;maximum:} &\quad \mathrm{none}
\end{aligned}
$$
