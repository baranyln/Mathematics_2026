# Problem 05 Solution

## Problem Statement
Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Definition of Euler's Number $e$:
  The classical sequence limit defining the base of the natural logarithm $e$ is:

$$
\lim_{n\to\infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\dots
$$

- Indeterminate Form $1^\infty$:
  As $n \to \infty$, the base $1 + \frac{1}{n} \to 1$ while the exponent $n \to \infty$. This competition between a base shrinking towards $1$ and an exponent growing towards infinity creates the indeterminate form $1^\infty$, resulting in a finite transcendental constant.
- Limitations of Numerical Induction: Computing finitely many values displays a suggestive numerical trend but cannot establish mathematical truth. A valid proof requires rigorous analytical machinery such as the Monotone Convergence Theorem.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all calculations shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the sequence:

$$
a_n = \left(1 + \frac{1}{n}\right)^n
$$

As $n \to \infty$:
- Base: $1 + \frac{1}{n} \to 1$
- Exponent: $n \to \infty$

This presents the classic indeterminate form:

$$
1^\infty
$$

2. **Numerical Calculations for Increasing $n$:**
We evaluate the terms of the sequence $a_n$ for various sample values of $n$:
- For $n = 1$:

$$
a_1 = \left(1 + \frac{1}{1}\right)^1 = 2^1 = 2.000000
$$

- For $n = 2$:

$$
a_2 = \left(1 + \frac{1}{2}\right)^2 = (1.5)^2 = 2.250000
$$

- For $n = 5$:

$$
a_5 = \left(1 + \frac{1}{5}\right)^5 = (1.2)^5 = 2.488320
$$

- For $n = 10$:

$$
a_{10} = \left(1 + \frac{1}{10}\right)^{10} = (1.1)^{10} \approx 2.593742
$$

- For $n = 50$:

$$
a_{50} = \left(1 + \frac{1}{50}\right)^{50} = (1.02)^{50} \approx 2.691588
$$

- For $n = 100$:

$$
a_{100} = \left(1 + \frac{1}{100}\right)^{100} = (1.01)^{100} \approx 2.704814
$$

- For $n = 1000$:

$$
a_{1000} = \left(1 + \frac{1}{1000}\right)^{1000} = (1.001)^{1000} \approx 2.716924
$$

- For $n = 10000$:

$$
a_{10000} = \left(1 + \frac{1}{10000}\right)^{10000} \approx 2.718146
$$

Comparing with the true value of Euler's number $e$:

$$
e = 2.718281828459\dots
$$

The computed terms increase strictly monotonically and approach $e$ with increasing precision:

$$
a_1 < a_2 < a_5 < a_{10} < a_{50} < a_{100} < a_{1000} < e
$$

3. **Final Evaluation & Explanation of Why Values Do Not Constitute a Proof:**
- **Why a few numerical values do not constitute a proof:**
1. **Finiteness vs. Infinity:** A numerical calculation only tests finitely many integer inputs (such as $n = 1, 2, \dots, 10000$). A sequence contains infinitely many terms ($n \in \mathbb{N}$). No finite sampling can guarantee the behavior of the remaining infinitely many terms for arbitrarily large $n$.
2. **Hidden Oscillations or Late Divergence:** Many sequences appear to stabilize or grow slowly for small $n$ but drastically change behavior later. For example:
   - A sequence such as $b_n = \left(1 + \frac{1}{n}\right)^n + \sin(n/10000)$ would look nearly identical to $a_n$ for small $n$, yet oscillates indefinitely and never converges.
   - A sequence such as $c_n = \ln(\ln(n))$ grows so slowly that for $n = 10^6$ it is only $\approx 2.62$, yet it diverges to $+\infty$ as $n \to \infty$.
3. **Rigorous Proof Requirements:**
To prove that $\lim_{n\to\infty} a_n = e$ exists and is finite, calculus requires analytical proof:
   - **Monotonicity:** Using the binomial theorem or Bernoulli's inequality, one proves that $a_{n+1} > a_n$ for all $n \ge 1$ (the sequence is strictly increasing).
   - **Boundedness:** One proves that $a_n < 3$ for all $n \ge 1$ by expanding $a_n = \sum_{k=0}^n \frac{1}{k!} \left(1 - \frac{1}{n}\right)\dots < \sum_{k=0}^n \frac{1}{k!} < 1 + \sum_{k=1}^n \frac{1}{2^{k-1}} < 3$.
   - **Monotone Convergence Theorem:** Every sequence of real numbers that is bounded above and monotonically increasing must converge to a unique finite limit, formally defined as the number $e$.

## Final Answer

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n = e \approx 2.718281828459\dots
$$
