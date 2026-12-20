# Problem 11 Solution

## Question

For

$$
f_a(x) = x^3 - 3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution performs a parametric bifurcation analysis of $f_a'(x) = 3(x^2 - a)$ and $f_a''(x) = 6x$ over the three cases $a < 0$, $a = 0$, and $a > 0$.

## Solution

### 1. Domain, Regularity, Symmetry, and End Behavior

For every real parameter $a \in \mathbb{R}$, $f_a(x) = x^3 - 3ax$ is a cubic polynomial with domain $D = \mathbb{R} = (-\infty, \infty)$, continuous and infinitely differentiable everywhere on $\mathbb{R}$.

Checking parity gives

$$
f_a(-x) = (-x)^3 - 3a(-x) = -(x^3 - 3ax) = -f_a(x).
$$

Hence every function in the family is **odd** (symmetric about the origin).

For every $a \in \mathbb{R}$:

- $y$-intercept: $f_a(0) = 0$, giving $(0, 0)$.
- $x$-intercepts: $x(x^2 - 3a) = 0$, which yields only $x = 0$ when $a \le 0$ (a triple root at $a = 0$) and three distinct roots $x = -\sqrt{3a}, 0, \sqrt{3a}$ when $a > 0$.
- Limits: $\lim_{x \to -\infty} f_a(x) = -\infty$ and $\lim_{x \to +\infty} f_a(x) = +\infty$, with no vertical, horizontal, or oblique asymptotes.

### 2. First and Second Derivatives

Differentiating with respect to $x$ (treating $a \in \mathbb{R}$ as a constant parameter) gives

$$
\begin{aligned}
f_a'(x) &= 3x^2 - 3a = 3(x^2 - a), \\
f_a''(x) &= 6x.
\end{aligned}
$$

Notably, $f_a''(x) = 6x$ is independent of $a$. Thus, for **every** $a \in \mathbb{R}$:

- On $(-\infty, 0)$: $f_a''(x) < 0$, strictly concave (concave downward).
- On $(0, \infty)$: $f_a''(x) > 0$, strictly convex (concave upward).
- The unique inflection point is always $(0, 0)$.

Critical points satisfy $f_a'(x) = 0$, i.e.,

$$
x^2 = a.
$$

The number of real solutions depends strictly on the sign of $a$.

### 3. Case Analysis by Parameter $a$

#### Case 1: $a < 0$

Since $x^2 \ge 0 > a$ for every $x \in \mathbb{R}$, we have $x^2 - a > 0$ and therefore

$$
f_a'(x) = 3(x^2 - a) > 0 \quad \mathrm{for\;all}\; x \in \mathbb{R}.
$$

- **Critical points:** $0$.
- **Monotonicity:** strictly increasing on $(-\infty, \infty)$.
- **Extrema:** none (neither local nor global).
- **Slope at the inflection point $(0, 0)$:** $f_a'(0) = -3a > 0$, so the curve passes through the origin with a strictly positive slope.

#### Case 2: $a = 0$

The function reduces to $f_0(x) = x^3$, with derivative

$$
f_0'(x) = 3x^2 \ge 0 \quad \mathrm{for\;all}\; x \in \mathbb{R},
$$

which vanishes uniquely at $x = 0$.

- **Critical points:** $1$ (at $x = 0$).
- **Monotonicity:** strictly increasing on $(-\infty, \infty)$ (because $f_0'(x) > 0$ for all $x \neq 0$ and $f_0$ is continuous at $0$).
- **Character of $x = 0$:** since $f_0'(x)$ does not change sign (positive on both sides), $(0, 0)$ is **not** an extremum. Because $f_0''(x) = 6x$ changes sign from $-$ to $+$ across $0$, $(0, 0)$ is a **horizontal (stationary) inflection point** (saddle point).

#### Case 3: $a > 0$

Factoring the derivative over $\mathbb{R}$ gives

$$
f_a'(x) = 3(x^2 - a) = 3(x + \sqrt{a})(x - \sqrt{a}).
$$

- **Critical points:** $2$ (at $x = -\sqrt{a}$ and $x = \sqrt{a}$).
- **Sign of $f_a'(x)$ and monotonicity:**
  - On $(-\infty, -\sqrt{a})$: $f_a'(x) > 0$, strictly increasing.
  - On $(-\sqrt{a}, \sqrt{a})$: $f_a'(x) < 0$, strictly decreasing.
  - On $(\sqrt{a}, \infty)$: $f_a'(x) > 0$, strictly increasing.
- **Function values and character of critical points:**

$$
\begin{aligned}
f_a(-\sqrt{a}) &= (-\sqrt{a})^3 - 3a(-\sqrt{a}) = -a\sqrt{a} + 3a\sqrt{a} = 2a\sqrt{a}, \\
f_a(\sqrt{a}) &= (\sqrt{a})^3 - 3a(\sqrt{a}) = a\sqrt{a} - 3a\sqrt{a} = -2a\sqrt{a}.
\end{aligned}
$$

  - At $x = -\sqrt{a}$: $f_a'$ changes from $+$ to $-$ and $f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$, so $(-\sqrt{a}, 2a\sqrt{a})$ is a **local maximum**.
  - At $x = \sqrt{a}$: $f_a'$ changes from $-$ to $+$ and $f_a''(\sqrt{a}) = 6\sqrt{a} > 0$, so $(\sqrt{a}, -2a\sqrt{a})$ is a **local minimum**.
  - No global extrema exist because $\lim_{x \to \pm\infty} f_a(x) = \pm\infty$.

### 4. Why the Structure of the Graph Changes

Geometrically, the parameter $a$ shifts the upward-opening parabola $y = f_a'(x) = 3x^2 - 3a$ vertically by $-3a$:

- For $a < 0$, the entire parabola lies strictly above the $x$-axis, so the slope of $f_a$ is strictly positive everywhere.
- At the critical value $a = 0$, the vertex of the parabola touches the $x$-axis tangentially at $(0, 0)$, creating a single instant of zero slope without any reversal of direction.
- For $a > 0$, the parabola drops below the $x$-axis between $-\sqrt{a}$ and $\sqrt{a}$, creating a negative-slope middle interval flanked by positive-slope outer intervals. This produces both a local maximum and a local minimum, and as $a$ increases further, the extrema separate horizontally ($\pm\sqrt{a}$) and grow apart vertically ($\pm 2a\sqrt{a}$).

This transition at $a = 0$ is a classic pitchfork/saddle-node-type change in the critical-point structure of a cubic family.

### 5. Parameter Case Summary Table

| Parameter Case | Number of Critical Points | Critical Point(s) and Character | Monotonicity | Inflection Point |
| :--- | :---: | :--- | :--- | :--- |
| $a < 0$ | $0$ | None | Strictly increasing on $\mathbb{R}$ | $(0, 0)$ (positive slope $-3a$) |
| $a = 0$ | $1$ | $(0, 0)$: stationary inflection point (no extremum) | Strictly increasing on $\mathbb{R}$ | $(0, 0)$ (zero slope) |
| $a > 0$ | $2$ | $(-\sqrt{a}, 2a\sqrt{a})$: local max; $(\sqrt{a}, -2a\sqrt{a})$: local min | Inc. $(-\infty, -\sqrt{a})$, dec. $(-\sqrt{a}, \sqrt{a})$, inc. $(\sqrt{a}, \infty)$ | $(0, 0)$ (negative slope $-3a$) |

### 6. Graph

![Family of cubic functions f_a(x) = x^3 - 3ax for a = -1, 0, and 1 illustrating the three parameter cases](images/problem_11_graph.png)

## Final Answer

$$
\begin{aligned}
a < 0: &\quad 0 \;\mathrm{critical\;points,\;no\;extrema,\;strictly\;increasing\;on}\; \mathbb{R} \\
a = 0: &\quad 1 \;\mathrm{critical\;point\;at}\; (0, 0) \;\mathrm{(horizontal\;inflection\;point,\;no\;extremum)} \\
a > 0: &\quad 2 \;\mathrm{critical\;points:}\; \mathrm{local\;max}\; (-\sqrt{a}, 2a\sqrt{a}),\quad \mathrm{local\;min}\; (\sqrt{a}, -2a\sqrt{a})
\end{aligned}
$$
