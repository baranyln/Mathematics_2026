# Problem 05 Solution

## Question

Analyze the monotonicity and extrema of

$$
f(x) = xe^{-x}.
$$

Also examine the behavior as $x \to \infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution combines the product rule for derivative analysis with L'Hôpital's rule to evaluate the indeterminate limit at $+\infty$.

## Solution

### 1. Domain, Regularity, Symmetry, and Intercepts

Both $x$ and $e^{-x}$ are defined, continuous, and infinitely differentiable on $\mathbb{R}$. Therefore, $f(x) = xe^{-x}$ has domain $D = \mathbb{R} = (-\infty, \infty)$ and is smooth everywhere.

Checking parity gives $f(-x) = -xe^{x}$, which equals neither $f(x)$ nor $-f(x)$, so $f$ is neither even nor odd.

Because $e^{-x} > 0$ for all $x \in \mathbb{R}$, the sign of $f(x)$ matches the sign of $x$:

- $f(x) < 0$ for $x < 0$,
- $f(0) = 0$, giving the unique intercept $(0, 0)$ (both $x$- and $y$-intercept),
- $f(x) > 0$ for $x > 0$.

### 2. Limits and Asymptotes

**Behavior as $x \to -\infty$:** As $x \to -\infty$, $x \to -\infty$ and $e^{-x} \to +\infty$, so

$$
\lim_{x \to -\infty} xe^{-x} = -\infty.
$$

Moreover, $\lim_{x \to -\infty} \frac{f(x)}{x} = \lim_{x \to -\infty} e^{-x} = +\infty$, so there is neither a horizontal nor an oblique asymptote on the left.

**Behavior as $x \to +\infty$:** Rewriting the product as a quotient produces the indeterminate form $\frac{\infty}{\infty}$:

$$
\lim_{x \to +\infty} xe^{-x} = \lim_{x \to +\infty} \frac{x}{e^x}.
$$

Since both numerator and denominator are differentiable and tend to $+\infty$ as $x \to +\infty$, applying L'Hôpital's rule yields

$$
\lim_{x \to +\infty} \frac{x}{e^x} = \lim_{x \to +\infty} \frac{1}{e^x} = 0.
$$

Because $f(x) > 0$ for all $x > 0$, the limit is approached from above ($0^+$). Hence $y = 0$ is a horizontal asymptote as $x \to +\infty$. Since $f$ is continuous everywhere, there are no vertical asymptotes.

**Effect on the right-hand shape of the graph:** After reaching its peak at $x = 1$, exponential decay $e^{-x}$ overwhelms the linear growth factor $x$. Consequently, the graph stays strictly above the $x$-axis for all $x > 0$, decreases continuously toward $0$ without ever crossing the axis again, and flattens progressively as it hugs the horizontal asymptote $y = 0$.

### 3. First Derivative, Monotonicity, and Extrema

Applying the product rule yields

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}(x) \cdot e^{-x} + x \cdot \frac{d}{dx}(e^{-x}) \\
      &= e^{-x} - xe^{-x} \\
      &= (1 - x)e^{-x}.
\end{aligned}
$$

Because $e^{-x} > 0$ for every $x \in \mathbb{R}$, $f'(x) = 0$ if and only if $1 - x = 0$, giving the unique critical point $x = 1$.

- On $(-\infty, 1)$: $1 - x > 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(1, \infty)$: $1 - x < 0$, so $f'(x) < 0$; $f$ is strictly decreasing.

At $x = 1$, the function value is $f(1) = 1 \cdot e^{-1} = e^{-1} \approx 0.368$. Since $f$ increases strictly to the left of $x = 1$ and decreases strictly to the right of $x = 1$, $(1, e^{-1})$ is both the unique local maximum and the global maximum of $f$ on $\mathbb{R}$. Because $\lim_{x \to -\infty} f(x) = -\infty$, there is no global minimum.

### 4. Second Derivative, Concavity, and Inflection Point

Differentiating $f'(x) = (1 - x)e^{-x}$ by the product rule gives

$$
\begin{aligned}
f''(x) &= (-1)e^{-x} + (1 - x)(-e^{-x}) \\
       &= (-1 - 1 + x)e^{-x} \\
       &= (x - 2)e^{-x}.
\end{aligned}
$$

Since $e^{-x} > 0$ everywhere, $f''(x) = 0$ if and only if $x = 2$.

- On $(-\infty, 2)$: $f''(x) < 0$, so $f$ is strictly concave (concave downward).
- On $(2, \infty)$: $f''(x) > 0$, so $f$ is strictly convex (concave upward).

Evaluating at $x = 2$ gives $f(2) = 2e^{-2} \approx 0.271$. Because $f''$ changes sign across $x = 2$, $(2, 2e^{-2})$ is an inflection point. Geometrically, this inflection point is essential to the right-hand asymptotic flattening: after passing $(2, 2e^{-2})$, the graph bends upward so that it decays gently toward $y = 0$ instead of plunging downward into the $x$-axis. Also, $f''(1) = -e^{-1} < 0$ independently confirms the maximum at $x = 1$.

### 5. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 1)$ | $+$ | $-$ | Strictly increasing, concave down |
| $x = 1$ | $0$ | $-e^{-1} < 0$ | Local and global maximum $(1, e^{-1})$ |
| $(1, 2)$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = 2$ | $-e^{-2}$ | $0$ | Inflection point $(2, 2e^{-2})$ |
| $(2, \infty)$ | $-$ | $+$ | Strictly decreasing, concave up, tends to $0^+$ |

### 6. Graph

![Graph of f(x) = x e^{-x} showing global maximum (1, e^{-1}), inflection point (2, 2e^{-2}), and horizontal asymptote y=0 as x goes to infinity](images/problem_05_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Increasing:} &\quad (-\infty, 1) \\
\mathrm{Decreasing:} &\quad (1, \infty) \\
\mathrm{Global\;maximum:} &\quad \left(1, e^{-1}\right) \approx (1, 0.368) \quad \mathrm{(no\;global\;minimum)} \\
\mathrm{Inflection\;point:} &\quad \left(2, 2e^{-2}\right) \approx (2, 0.271) \\
\mathrm{Limit\;as}\; x \to +\infty: &\quad \lim_{x \to +\infty} xe^{-x} = 0^+ \quad \mathrm{(horizontal\;asymptote}\; y = 0\mathrm{)}
\end{aligned}
$$
