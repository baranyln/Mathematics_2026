# Problem 15 Solution

## Question

For the function

$$
f(x) = x^3 - 3x
$$

the derivative was correctly computed as

$$
f'(x) = 3(x - 1)(x + 1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty, -1) \cup (1, \infty)$, increasing on $(-1, 1)$, has a local minimum at $x = -1$, and a local maximum at $x = 1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies the Intermediate Value Theorem to sign-constant intervals, checks factor signs explicitly, and validates monotonicity with test points in each interval.

## Solution

### Context: Domain, Regularity, Symmetry, and Intercepts

The function $f(x) = x^3 - 3x = x(x^2 - 3)$ is a cubic polynomial with domain $D = \mathbb{R}$, continuous and infinitely differentiable everywhere. It is odd ($f(-x) = -f(x)$), with $y$-intercept $(0, 0)$ and $x$-intercepts $(-\sqrt{3}, 0)$, $(0, 0)$, and $(\sqrt{3}, 0)$. Its limits at infinity are $\lim_{x \to -\infty} f(x) = -\infty$ and $\lim_{x \to +\infty} f(x) = +\infty$, so it has no asymptotes and no global extrema.

### Part 1: Why Identifying the Zeros Alone Fails (and the Student's Error)

Because $f'(x) = 3(x - 1)(x + 1)$ is continuous on $\mathbb{R}$, the Intermediate Value Theorem guarantees that $f'$ cannot change sign without passing through a zero. Therefore, finding the zeros $x = -1$ and $x = 1$ partitions $\mathbb{R}$ into three intervals—$(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$—on each of which $f'$ maintains a **constant sign**.

However, knowing the zeros reveals only **where** sign changes can occur; it does **not** determine **which** sign holds on each interval. Two quadratic functions can share the exact same zeros $-1$ and $1$ yet have completely opposite signs everywhere:

- $p(x) = -3(x - 1)(x + 1)$ (leading coefficient $-3 < 0$, downward-opening parabola) is positive between $-1$ and $1$ and negative outside them.
- $f'(x) = 3(x - 1)(x + 1)$ (leading coefficient $+3 > 0$, upward-opening parabola) is **negative** between $-1$ and $1$ and **positive** outside them.

**The student's error:** The student inverted the entire sign chart by assuming the sign pattern of a downward-opening parabola (positive between the roots, negative outside), forgetting that the leading coefficient of $f'(x) = 3(x - 1)(x + 1) = 3x^2 - 3$ is $+3 > 0$, not negative. Because every sign of $f'$ was reversed, the student also reversed every interval of monotonicity and swapped the local maximum and local minimum.

### Part 2: Correct Sign Chart for $f'(x)$

Inspecting the sign of each factor in $f'(x) = 3(x + 1)(x - 1)$ (with the constant factor $3 > 0$ everywhere):

| Interval / Point | $3$ | $(x + 1)$ | $(x - 1)$ | $f'(x) = 3(x + 1)(x - 1)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :---: | :--- |
| $(-\infty, -1)$ | $+$ | $-$ | $-$ | $+$ | Strictly increasing |
| $x = -1$ | $+$ | $0$ | $-$ | $0$ | Local maximum $(-1, 2)$ |
| $(-1, 1)$ | $+$ | $+$ | $-$ | $-$ | Strictly decreasing |
| $x = 1$ | $+$ | $+$ | $0$ | $0$ | Local minimum $(1, -2)$ |
| $(1, \infty)$ | $+$ | $+$ | $+$ | $+$ | Strictly increasing |

### Part 3: Correct Intervals of Monotonicity and Extrema

From the correct sign chart:

- **Strictly increasing:** on $(-\infty, -1)$ and on $(1, \infty)$ (stated as separate intervals).
- **Strictly decreasing:** on $(-1, 1)$.

Evaluating $f(x) = x^3 - 3x$ at the critical points:

$$
\begin{aligned}
f(-1) &= (-1)^3 - 3(-1) = -1 + 3 = 2, \\
f(1) &= 1^3 - 3(1) = 1 - 3 = -2.
\end{aligned}
$$

By the First Derivative Test:

- At $x = -1$, $f'$ changes sign from $+$ to $-$, so $(-1, 2)$ is a **local maximum**.
- At $x = 1$, $f'$ changes sign from $-$ to $+$, so $(1, -2)$ is a **local minimum**.

Note that the function values also expose the student's error immediately: $f(-1) = 2 > -2 = f(1)$, which would be impossible if $f$ were strictly increasing on $(-1, 1)$. (As an added note from symmetry and $f''(x) = 6x$, $(0, 0)$ is the inflection point.)

### Part 4: Verification with Simple Test Points

Choosing one convenient point in each of the three open intervals and evaluating $f'(x) = 3(x - 1)(x + 1)$:

- **Interval $(-\infty, -1)$, test point $x = -2$:**

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = 9 > 0.
$$

  Since $f'$ has constant sign on $(-\infty, -1)$, $f'(x) > 0$ throughout $(-\infty, -1)$, confirming that $f$ is strictly increasing there.

- **Interval $(-1, 1)$, test point $x = 0$:**

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0.
$$

  Since $f'$ has constant sign on $(-1, 1)$, $f'(x) < 0$ throughout $(-1, 1)$, confirming that $f$ is strictly decreasing there.

- **Interval $(1, \infty)$, test point $x = 2$:**

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = 9 > 0.
$$

  Since $f'$ has constant sign on $(1, \infty)$, $f'(x) > 0$ throughout $(1, \infty)$, confirming that $f$ is strictly increasing there.

Because the derivative transitions from positive to negative at $x = -1$ and from negative to positive at $x = 1$, the test points directly confirm the local maximum at $(-1, 2)$ and the local minimum at $(1, -2)$.

### Graph

![Two-panel plot showing the correct sign of f'(x) = 3(x-1)(x+1) with test points and the corresponding graph of f(x) = x^3 - 3x](images/problem_15_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Student's\;error:} &\quad \mathrm{inverted\;sign\;chart\;(ignored\;positive\;leading\;coefficient}\; 3 > 0\mathrm{)} \\
\mathrm{Sign\;of}\; f': &\quad +\;\mathrm{on}\; (-\infty, -1),\quad -\;\mathrm{on}\; (-1, 1),\quad +\;\mathrm{on}\; (1, \infty) \\
\mathrm{Increasing / decreasing:} &\quad \mathrm{inc.}\; (-\infty, -1) \;\mathrm{and}\; (1, \infty);\quad \mathrm{dec.}\; (-1, 1) \\
\mathrm{Local\;extrema:} &\quad \mathrm{local\;max}\; (-1, 2),\quad \mathrm{local\;min}\; (1, -2) \\
\mathrm{Test\;points:} &\quad f'(-2) = 9 > 0,\quad f'(0) = -3 < 0,\quad f'(2) = 9 > 0
\end{aligned}
$$
