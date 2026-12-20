# Problem 13 Solution

## Question

Perform a complete analysis of

$$
f(x) = \frac{\ln x}{x}, \qquad x > 0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, only `$...$` and `$$...$$` delimiters, blank lines surrounding every display block, `aligned` for multiline derivations, and no GitHub-incompatible macros (`\text`, `\boxed`, `\operatorname`, `\color`). Mathematically, the solution applies domain checking, boundary limits (including L'Hôpital's rule), first- and second-derivative tests, and a synthesis of which features are essential to determine the curve's true shape.

## Solution

### 1. Domain, Regularity, and Symmetry

Both $\ln x$ and $\frac{1}{x}$ require $x > 0$ (and $x \neq 0$ for the denominator), so the domain is

$$
D = (0, \infty).
$$

On $(0, \infty)$, $f$ is a quotient of smooth functions with a strictly positive denominator, so it is continuous and infinitely differentiable everywhere on $D$. Because $D$ is not symmetric about $0$, $f$ is neither even nor odd.

### 2. Intercepts and Sign

Because $0 \notin D$, there is no $y$-intercept.

The $x$-intercept satisfies $\ln x = 0$, which gives $x = 1 \in D$, i.e., $(1, 0)$.

Since the denominator $x$ is strictly positive on $D$, the sign of $f(x)$ matches the sign of $\ln x$:

- On $(0, 1)$: $\ln x < 0$, so $f(x) < 0$.
- At $x = 1$: $f(1) = 0$.
- On $(1, \infty)$: $\ln x > 0$, so $f(x) > 0$.

### 3. Behavior at the Ends of the Domain (Limits and Asymptotes)

**Left endpoint ($x \to 0^+$):** As $x \to 0^+$, $\ln x \to -\infty$ and $\frac{1}{x} \to +\infty$. This is not an indeterminate form; the product diverges to $-\infty$:

$$
\lim_{x \to 0^+} \frac{\ln x}{x} = \lim_{x \to 0^+} (\ln x) \cdot \frac{1}{x} = (-\infty)(+\infty) = -\infty.
$$

Therefore, the $y$-axis ($x = 0$) is a right-sided **vertical asymptote**.

**Right endpoint ($x \to +\infty$):** Both $\ln x \to +\infty$ and $x \to +\infty$, yielding an $\frac{\infty}{\infty}$ indeterminate form. Because both numerator and denominator are differentiable on $(0, \infty)$ with nonzero denominator derivative, L'Hôpital's rule applies:

$$
\lim_{x \to +\infty} \frac{\ln x}{x} = \lim_{x \to +\infty} \frac{1/x}{1} = \lim_{x \to +\infty} \frac{1}{x} = 0.
$$

Since $f(x) > 0$ for all $x > 1$, the limit is approached from above ($0^+$). Thus $y = 0$ is a **horizontal asymptote** as $x \to +\infty$, and there is no oblique asymptote.

### 4. First Derivative, Monotonicity, and Extrema

Applying the quotient rule yields

$$
\begin{aligned}
f'(x) &= \frac{\frac{1}{x} \cdot x - (\ln x) \cdot 1}{x^2} \\
      &= \frac{1 - \ln x}{x^2}.
\end{aligned}
$$

Because $x^2 > 0$ on $(0, \infty)$, $f'(x) = 0$ if and only if $1 - \ln x = 0$, i.e., $\ln x = 1$, which gives the unique critical point

$$
x = e \approx 2.718.
$$

Analyzing the sign of $f'(x)$:

- On $(0, e)$: $\ln x < 1$, so $1 - \ln x > 0$ and $f'(x) > 0$; $f$ is strictly increasing.
- On $(e, \infty)$: $\ln x > 1$, so $1 - \ln x < 0$ and $f'(x) < 0$; $f$ is strictly decreasing.

Evaluating at $x = e$ gives

$$
f(e) = \frac{\ln e}{e} = \frac{1}{e} = e^{-1} \approx 0.368.
$$

Since $f$ increases strictly on $(0, e)$ and decreases strictly on $(e, \infty)$, the point $\left(e, \frac{1}{e}\right)$ is both the unique local maximum and the **global maximum** on $(0, \infty)$. Because $\lim_{x \to 0^+} f(x) = -\infty$, there is no global minimum. (The range is $\left(-\infty, \frac{1}{e}\right]$.)

### 5. Second Derivative, Concavity, and Inflection Point

Differentiating $f'(x) = \frac{1 - \ln x}{x^2}$ by the quotient rule gives

$$
\begin{aligned}
f''(x) &= \frac{\left(-\frac{1}{x}\right) x^2 - (1 - \ln x)(2x)}{x^4} \\
       &= \frac{-x - 2x + 2x\ln x}{x^4} \\
       &= \frac{x(2\ln x - 3)}{x^4} \\
       &= \frac{2\ln x - 3}{x^3}.
\end{aligned}
$$

Because $x^3 > 0$ on $(0, \infty)$, setting $f''(x) = 0$ yields

$$
2\ln x - 3 = 0 \implies \ln x = \frac{3}{2} \implies x = e^{3/2} = e\sqrt{e} \approx 4.482.
$$

Analyzing the sign of $f''(x)$:

- On $(0, e^{3/2})$: $2\ln x - 3 < 0$, so $f''(x) < 0$; strictly concave (concave downward).
- On $(e^{3/2}, \infty)$: $2\ln x - 3 > 0$, so $f''(x) > 0$; strictly convex (concave upward).

Evaluating $f$ at $x = e^{3/2}$:

$$
f(e^{3/2}) = \frac{\ln(e^{3/2})}{e^{3/2}} = \frac{3}{2}e^{-3/2} \approx 0.335.
$$

Because $f''$ changes sign across $e^{3/2}$, the point $\left(e^{3/2}, \frac{3}{2}e^{-3/2}\right)$ is an **inflection point**. As an independent check, $f''(e) = \frac{2 - 3}{e^3} = -\frac{1}{e^3} < 0$ confirms the maximum at $x = e$.

### 6. Information Necessary for a Correct Sketch

Accurately representing $f(x) = \frac{\ln x}{x}$ requires all of the following elements together—omitting any one distorts the shape:

1. **Domain $x > 0$:** keeps the curve strictly in the right half-plane.
2. **Vertical asymptote $\lim_{x \to 0^+} f(x) = -\infty$:** shows the steep downward plunge near the $y$-axis (rather than terminating at $(0, 0)$).
3. **Zero and sign change at $(1, 0)$:** anchors the transition from negative values on $(0, 1)$ to positive values on $(1, \infty)$ (with slope $f'(1) = 1$).
4. **Global maximum $\left(e, \frac{1}{e}\right)$:** locates the unique peak and its modest height ($\approx 0.368$).
5. **Horizontal asymptote $\lim_{x \to +\infty} f(x) = 0^+$:** prevents drawing the curve as crossing the $x$-axis again or leveling off at a positive constant.
6. **Inflection point $\left(e^{3/2}, \frac{3}{2}e^{-3/2}\right)$:** explains the transition from arching downward over the peak to flattening upward as it approaches $y = 0$.

### 7. Variation and Concavity Summary Table

| Interval / Point | $f'(x)$ | $f''(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $x \to 0^+$ | $+\infty$ | $-\infty$ | Vertical asymptote $x = 0^+$ ($f(x) \to -\infty$) |
| $(0, 1)$ | $+$ | $-$ | Strictly increasing, concave down, $f(x) < 0$ |
| $x = 1$ | $1$ | $-3$ | Unique zero $(1, 0)$ |
| $(1, e)$ | $+$ | $-$ | Strictly increasing, concave down, $f(x) > 0$ |
| $x = e$ | $0$ | $-e^{-3} < 0$ | Local and global maximum $\left(e, \frac{1}{e}\right)$ |
| $(e, e^{3/2})$ | $-$ | $-$ | Strictly decreasing, concave down |
| $x = e^{3/2}$ | $-\frac{1}{2}e^{-3}$ | $0$ | Inflection point $\left(e^{3/2}, \frac{3}{2}e^{-3/2}\right)$ |
| $(e^{3/2}, \infty)$ | $-$ | $+$ | Strictly decreasing, concave up, tends to $0^+$ |

### 8. Graph

![Graph of f(x) = ln(x)/x on (0, infinity) showing vertical asymptote x=0, horizontal asymptote y=0, maximum (e, 1/e), inflection point, and zero (1, 0)](images/problem_13_graph.png)

## Final Answer

$$
\begin{aligned}
\mathrm{Domain\;and\;zero:} &\quad D = (0, \infty),\quad (1, 0) \\
\mathrm{Asymptotes:} &\quad x = 0^+ \;(\lim_{x \to 0^+} f(x) = -\infty),\quad y = 0 \;(\lim_{x \to +\infty} f(x) = 0^+) \\
\mathrm{Increasing / decreasing:} &\quad \mathrm{inc.}\; (0, e);\quad \mathrm{dec.}\; (e, \infty) \\
\mathrm{Global\;maximum:} &\quad \left(e, \frac{1}{e}\right) \approx (2.718, 0.368) \quad \mathrm{(no\;global\;minimum)} \\
\mathrm{Inflection\;point:} &\quad \left(e^{3/2}, \frac{3}{2}e^{-3/2}\right) \approx (4.482, 0.335)
\end{aligned}
$$
