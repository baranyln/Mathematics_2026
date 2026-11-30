# Problem 06 Solution

## Problem Statement
Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Function Limits at Infinity:
  For a rational function $\frac{P(x)}{Q(x)}$ as $x \to \infty$, divide every term in the numerator and denominator by the highest power of $x$ present in the denominator ($x^2$).
- Reciprocal Powers Principle:
  For any real power $k > 0$ and constant $c \in \mathbb{R}$:

$$
\lim_{x\to\infty} \frac{c}{x^k} = 0
$$

- Heine's Definition of Function Limits:
  A function limit $\lim_{x\to\infty} f(x) = L$ holds if and only if for every sequence $x_n \to \infty$, the sequence of values converges to the same limit: $\lim_{n\to\infty} f(x_n) = L$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the rational function:

$$
f(x) = \frac{3x^2 - x + 1}{5x^2 + 4x - 2}
$$

As $x \to \infty$:
- Numerator: $3x^2 - x + 1 \to \infty$
- Denominator: $5x^2 + 4x - 2 \to \infty$

This presents the indeterminate form:

$$
\frac{\infty}{\infty}
$$

2. **Algebraic Manipulation & Limit Laws:**
Divide both the numerator and the denominator by the highest power of $x$, which is $x^2$:

$$
\begin{aligned}
\lim_{x\to\infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} &= \lim_{x\to\infty} \frac{\frac{3x^2 - x + 1}{x^2}}{\frac{5x^2 + 4x - 2}{x^2}} \\
&= \lim_{x\to\infty} \frac{\frac{3x^2}{x^2} - \frac{x}{x^2} + \frac{1}{x^2}}{\frac{5x^2}{x^2} + \frac{4x}{x^2} - \frac{2}{x^2}} \\
&= \lim_{x\to\infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}
\end{aligned}
$$

Evaluate the limits of the individual terms using $\lim_{x\to\infty} \frac{1}{x} = 0$ and $\lim_{x\to\infty} \frac{1}{x^2} = 0$:

$$
\lim_{x\to\infty} \left(3 - \frac{1}{x} + \frac{1}{x^2}\right) = 3 - 0 + 0 = 3
$$

$$
\lim_{x\to\infty} \left(5 + \frac{4}{x} - \frac{2}{x^2}\right) = 5 + 0 - 0 = 5 \neq 0
$$

By the quotient law for limits:

$$
\lim_{x\to\infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}} = \frac{3}{5}
$$

3. **Final Evaluation & Comparison with Exercise 1:**
- **What stays the same:**
  1. **Algebraic Technique:** The mechanical procedure of dividing through by the highest power of the variable ($x^2$ or $n^2$) is completely identical.
  2. **Dominant Terms:** The behavior is dictated strictly by the ratio of leading quadratic coefficients $\frac{3}{5}$. Lower-degree terms ($\frac{1}{x}, \frac{1}{x^2}$) decay to $0$.
  3. **Limit Laws:** The arithmetic laws for sums, differences, and quotients operate under the same structural rules.
- **What changes:**
  1. **Discrete vs. Continuous Domain:** In Exercise 1, the variable $n$ is restricted to discrete natural numbers $\mathbb{N} = \{1, 2, 3, \dots\}$. In Exercise 6, the argument $x$ is a continuous real variable traversing all real numbers $\mathbb{R}$ towards $+\infty$.
  2. **Strength of the Statement:** A function limit $\lim_{x\to\infty} f(x) = L$ is a stronger statement than a sequence limit. By Heine's theorem, the existence of the continuous limit guarantees that along *any* unbounded sequence of points $x_n \to \infty$ (integers, half-integers, irrational points, etc.), the sequence $f(x_n)$ converges to $\frac{3}{5}$.

## Final Answer

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3}{5}
$$
