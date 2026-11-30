# Problem 09 Solution

## Problem Statement
Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- One-Sided Limits:
  - The right-hand limit $\lim_{x\to c^+} f(x)$ evaluates the behavior of $f(x)$ as $x$ approaches $c$ strictly from values greater than $c$ ($x > c$).
  - The left-hand limit $\lim_{x\to c^-} f(x)$ evaluates the behavior of $f(x)$ as $x$ approaches $c$ strictly from values less than $c$ ($x < c$).
- Infinite Limits and Directional Signs:
  For a quotient $\frac{1}{g(x)}$ where $g(x) \to 0$:
  - If $g(x) > 0$ as $x \to c^+$, then $\lim_{x\to c^+} \frac{1}{g(x)} = +\infty$.
  - If $g(x) < 0$ as $x \to c^-$, then $\lim_{x\to c^-} \frac{1}{g(x)} = -\infty$.
- Criterion for Existence of a Two-Sided Limit:
  The two-sided limit $\lim_{x\to c} f(x)$ exists if and only if both one-sided limits exist and are equal:

$$
\lim_{x\to c} f(x) = L \iff \lim_{x\to c^+} f(x) = \lim_{x\to c^-} f(x) = L
$$

- Definition of a Vertical Asymptote:
  The vertical line $x = c$ is a vertical asymptote of $f(x)$ if at least one of the one-sided limits $\lim_{x\to c^\pm} f(x)$ is $+\infty$ or $-\infty$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the function:

$$
f(x) = \frac{1}{x - 2}
$$

as $x \to 2$.
Substitute $x = 2$:
- Numerator: $1$ (a non-zero constant)
- Denominator: $2 - 2 = 0$

This yields the form:

$$
\frac{1}{0}
$$

Since the denominator approaches zero while the numerator remains fixed at $1$, the magnitude $|f(x)|$ grows without bound towards $\infty$. The sign of the infinity depends on the direction of approach.

2. **Analysis of One-Sided Limits:**
- **Step 1: Compute the right-hand limit as $x \to 2^+$:**
When $x$ approaches $2$ from the right, $x > 2$.
Therefore, the difference $x - 2$ is strictly positive:

$$
x > 2 \implies x - 2 > 0 \implies x - 2 \to 0^+
$$

Evaluating the quotient:

$$
\lim_{x\to2^+} \frac{1}{x - 2} = \frac{1}{0^+} = +\infty
$$

As $x$ gets arbitrarily close to $2$ from above (e.g., $x = 2.1, 2.01, 2.001$), $f(x)$ takes large positive values ($10, 100, 1000$).

- **Step 2: Compute the left-hand limit as $x \to 2^-$:**
When $x$ approaches $2$ from the left, $x < 2$.
Therefore, the difference $x - 2$ is strictly negative:

$$
x < 2 \implies x - 2 < 0 \implies x - 2 \to 0^-
$$

Evaluating the quotient:

$$
\lim_{x\to2^-} \frac{1}{x - 2} = \frac{1}{0^-} = -\infty
$$

As $x$ gets arbitrarily close to $2$ from below (e.g., $x = 1.9, 1.99, 1.999$), $f(x)$ takes large negative values ($-10, -100, -1000$).

- **Step 3: Determine the existence of the two-sided limit:**
Compare the two one-sided limits:

$$
\lim_{x\to2^+} f(x) = +\infty, \qquad \lim_{x\to2^-} f(x) = -\infty
$$

Because the two one-sided limits are not equal:

$$
\lim_{x\to2^+} f(x) \neq \lim_{x\to2^-} f(x)
$$

The two-sided limit **does not exist** (neither as a finite number nor as an unsigned infinity):

$$
\lim_{x\to2} \frac{1}{x - 2} \quad \mathrm{does\ not\ exist}
$$

3. **Final Evaluation & Geometric Interpretation:**
- **Identification of the Vertical Asymptote:**
Because both one-sided limits are infinite ($+\infty$ and $-\infty$), the line:

$$
x = 2
$$

is a **vertical asymptote** of the function $f(x)$.
- **Graph Sketch Description:**
1. The graph of $f(x) = \frac{1}{x - 2}$ is a standard rectangular hyperbola $y = \frac{1}{x}$ shifted horizontally to the right by $2$ units.
2. Draw the vertical dashed line $x = 2$ as the vertical asymptote and the horizontal axis $y = 0$ as the horizontal asymptote (since $\lim_{x\to\pm\infty} \frac{1}{x-2} = 0$).
3. **Right Branch ($x > 2$):** Located in the upper half-plane. As $x$ moves leftward towards $2$, the curve ascends steeply along $x = 2$ towards $+\infty$. For large $x$, it approaches the $x$-axis from above, passing through $(3, 1)$.
4. **Left Branch ($x < 2$):** Located in the lower half-plane. As $x$ moves rightward towards $2$, the curve plunges steeply along $x = 2$ towards $-\infty$. For large negative $x$, it approaches the $x$-axis from below, passing through $(1, -1)$ and having $y$-intercept $(0, -0.5)$.

## Final Answer

$$
\lim_{x\to2^+}\frac1{x-2} = +\infty
$$

$$
\lim_{x\to2^-}\frac1{x-2} = -\infty
$$

The two-sided limit $\lim_{x\to2}\frac1{x-2}$ **does not exist**.

The line $x = 2$ is a **vertical asymptote** of the function.
