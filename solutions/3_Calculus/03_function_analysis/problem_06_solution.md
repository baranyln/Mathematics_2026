# Problem 06 Solution

## Question

Analyze the domain, zero, and monotonicity of

$$
f(x) = \ln x - x + 1.
$$

Explain why the analysis must begin with the domain.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution begins with the logarithmic domain constraint, evaluates boundary limits, and uses the first and second derivatives to establish both monotonicity and the uniqueness of the zero.

## Solution

### 1. Why the Analysis Must Begin with the Domain

The natural logarithm $\ln x$ is defined over the real numbers strictly for positive arguments ($x > 0$). Therefore, the domain of $f(x) = \ln x - x + 1$ is

$$
D = (0, \infty).
$$

Beginning with the domain is essential because subsequent calculus tools produce formulas that appear valid outside $D$. Specifically, the derivative formula

$$
f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}
$$

is algebraically defined for all $x \neq 0$, including negative numbers. Without first restricting the domain to $(0, \infty)$, one could mistakenly include $(-\infty, 0)$ in sign charts, evaluate invalid limits as $x \to 0^-$ or $x \to -\infty$, or misstate the intervals of monotonicity. Every theorem linking $f'$ and $f''$ to the behavior of $f$ applies strictly on subsets of $D$.

### 2. Regularity and Symmetry

On $(0, \infty)$, both $\ln x$ and $-x + 1$ are continuous and infinitely differentiable, so $f$ is smooth everywhere on $(0, \infty)$.

Because $D = (0, \infty)$ is not symmetric with respect to $0$ (if $x > 0$, then $-x \notin D$), $f$ is neither even nor odd.

### 3. Limits and Asymptotes

**Boundary behavior as $x \to 0^+$:** As $x \to 0^+$, $\ln x \to -\infty$ and $-x + 1 \to 1$, so

$$
\lim_{x \to 0^+} (\ln x - x + 1) = -\infty.
$$

Hence the line $x = 0$ is a right-sided vertical asymptote.

**End behavior as $x \to +\infty$:** Factoring out $x$ yields

$$
\lim_{x \to +\infty} (\ln x - x + 1) = \lim_{x \to +\infty} x \left(\frac{\ln x}{x} - 1 + \frac{1}{x}\right).
$$

By L'Hôpital's rule, $\lim_{x \to +\infty} \frac{\ln x}{x} = \lim_{x \to +\infty} \frac{1/x}{1} = 0$. Therefore, the parenthetical factor tends to $-1$, and

$$
\lim_{x \to +\infty} f(x) = -\infty.
$$

There is no horizontal asymptote as $x \to +\infty$. Checking for an oblique asymptote $y = mx + b$ gives

$$
m = \lim_{x \to +\infty} \frac{f(x)}{x} = -1,
$$

but

$$
b = \lim_{x \to +\infty} \bigl(f(x) - (-x)\bigr) = \lim_{x \to +\infty} (\ln x + 1) = +\infty.
$$

Since $b$ is not finite, there is no oblique asymptote either.

### 4. First Derivative, Monotonicity, Extrema, and Uniqueness of the Zero

Differentiating on $(0, \infty)$ gives

$$
f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}.
$$

Because $x > 0$ on $D$, the denominator is always strictly positive, so the sign of $f'(x)$ matches the sign of $1 - x$. The unique critical point is $x = 1 \in D$.

- On $(0, 1)$: $1 - x > 0$, so $f'(x) > 0$; $f$ is strictly increasing.
- On $(1, \infty)$: $1 - x < 0$, so $f'(x) < 0$; $f$ is strictly decreasing.

Evaluating at $x = 1$:

$$
f(1) = \ln 1 - 1 + 1 = 0.
$$

Because $f$ strictly increases from $-\infty$ up to $0$ on $(0, 1)$ and strictly decreases from $0$ back down to $-\infty$ on $(1, \infty)$, the point $(1, 0)$ is both the unique local maximum and the global maximum of $f$ on $(0, \infty)$. There is no global minimum.

**Intercepts (zeros):** Since $0 \notin D$, there is no $y$-intercept. Moreover, because $f(x) < f(1) = 0$ for every $x \in (0, \infty) \setminus \{1\}$, the point $x = 1$ is the **unique zero** of $f$, and $f(x) < 0$ everywhere else on its domain. (Equivalently, this proves the classic inequality $\ln x \le x - 1$ for all $x > 0$, with equality if and only if $x = 1$.)

### 5. Second Derivative and Concavity

Differentiating $f'(x) = x^{-1} - 1$ yields

$$
f''(x) = -\frac{1}{x^2} < 0 \quad \mathrm{for\;all}\; x \in (0, \infty).
$$

Thus $f$ is strictly concave (concave downward) throughout its entire domain and has no inflection points. Evaluating $f''(1) = -1 < 0$ independently confirms the maximum at $(1, 0)$.

### 6. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $x \to 0^+$ | $+\infty$ | $-\infty$ | Vertical asymptote $x = 0^+$ ($f(x) \to -\infty$) |
| $(0, 1)$ | $+$ | $-$ | Strictly increasing, concave down, $f(x) < 0$ |
| $x = 1$ | $0$ | $-1 < 0$ | Global maximum and unique zero $(1, 0)$ |
| $(1, \infty)$ | $-$ | $-$ | Strictly decreasing, concave down, $f(x) < 0$ |

### 7. Graph

![Graph of f(x) = ln(x) - x + 1 on (0, infinity) showing vertical asymptote x=0 and global maximum / unique zero (1, 0)](images/problem_06_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain:} &\quad D = (0, \infty) \\
\mathrm{Unique\;zero:} &\quad x = 1 \quad \bigl((1, 0)\bigr) \\
\mathrm{Increasing:} &\quad (0, 1) \\
\mathrm{Decreasing:} &\quad (1, \infty) \\
\mathrm{Global\;maximum:} &\quad (1, 0) \quad \mathrm{(no\;global\;minimum)} \\
\mathrm{Asymptote:} &\quad x = 0 \;\mathrm{(right{-}sided\;vertical\;asymptote)}
\end{aligned}
$$
