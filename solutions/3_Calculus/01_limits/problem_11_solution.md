# Problem 11 Solution

## Problem Statement
Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Exponential Dominance:
  For bases $a > b > 0$, the exponential term $a^n$ grows exponentially faster than $b^n$ as $n \to \infty$, meaning $\frac{b^n}{a^n} = \left(\frac{b}{a}\right)^n \to 0$.
- Factoring Out from an $n$-th Root:
  Factor the dominant exponential term $a^n$ outside the radical using the power property $(a^n)^{1/n} = a$:

$$
\sqrt[n]{a^n + b^n} = \sqrt[n]{a^n \left(1 + \left(\frac{b}{a}\right)^n\right)} = a \left(1 + \left(\frac{b}{a}\right)^n\right)^{1/n}
$$

- Squeeze Theorem for $n$-th Roots:
  Establish lower and upper bounds using the dominant term:

$$
a \le \sqrt[n]{a^n + b^n} \le \sqrt[n]{2a^n} = a \sqrt[n]{2}
$$

  Since $\lim_{n\to\infty} \sqrt[n]{2} = 1$, the Squeeze Theorem forces the limit to equal $a$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the sequence:

$$
a_n = \sqrt[n]{5^n + 2^n} = (5^n + 2^n)^{1/n}
$$

As $n \to \infty$:
- The base $5^n + 2^n \to \infty$ grows exponentially without bound.
- The root index $n \to \infty$, meaning the outer exponent is $\frac{1}{n} \to 0$.

This presents the indeterminate form:

$$
\infty^0
$$

2. **Algebraic Manipulation & Squeeze Theorem:**
- **Step 1: Identify the dominant term:**
Comparing the two exponential bases $5$ and $2$:
Since $5 > 2 > 0$, the term $5^n$ grows much faster than $2^n$. The ratio of the two terms decays to zero:

$$
\lim_{n\to\infty} \frac{2^n}{5^n} = \lim_{n\to\infty} \left(\frac{2}{5}\right)^n = 0
$$

Thus, $5^n$ is the **dominant term**.

- **Step 2: Factor out $5^n$:**
Factor $5^n$ out from under the radical:

$$
\begin{aligned}
\sqrt[n]{5^n + 2^n} &= \sqrt[n]{5^n \left(1 + \frac{2^n}{5^n}\right)} \\
&= \sqrt[n]{5^n} \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \\
&= 5 \cdot \left(1 + \left(\frac{2}{5}\right)^n\right)^{1/n}
\end{aligned}
$$

- **Step 3: Apply the Squeeze Theorem:**
For all $n \ge 1$, since $2^n > 0$, we have the strict lower bound:

$$
5^n < 5^n + 2^n
$$

Taking the $n$-th root:

$$
5 < \sqrt[n]{5^n + 2^n}
$$

For the upper bound, replace the smaller term $2^n$ with the dominant term $5^n$:

$$
5^n + 2^n < 5^n + 5^n = 2 \cdot 5^n
$$

Taking the $n$-th root:

$$
\sqrt[n]{5^n + 2^n} < \sqrt[n]{2 \cdot 5^n} = \sqrt[n]{2} \cdot \sqrt[n]{5^n} = 5 \sqrt[n]{2}
$$

Combining both inequalities for all $n \ge 1$:

$$
5 < \sqrt[n]{5^n + 2^n} < 5 \sqrt[n]{2}
$$

Evaluate the limits of the bounding sequences as $n \to \infty$:

$$
\lim_{n\to\infty} 5 = 5
$$

$$
\lim_{n\to\infty} \left(5 \sqrt[n]{2}\right) = 5 \cdot \lim_{n\to\infty} 2^{1/n} = 5 \cdot 2^0 = 5 \cdot 1 = 5
$$

By the Squeeze Theorem:

$$
\lim_{n\to\infty} \sqrt[n]{5^n + 2^n} = 5
$$

3. **Final Evaluation & Structural Explanation:**
- **Why the transformation looks different from polynomial quotients:**
1. **Absence of a Denominator:** In a quotient of polynomials $\frac{P(n)}{Q(n)}$, we divide the numerator and denominator by $n^k$ so that powers of $n$ cancel each other out in the ratio, leaving constant leading coefficients. Here, the expression is not a quotient; it is an isolated single radical term.
2. **Exponential Scaling Inside a Root:** The dominant power is an exponential $5^n$ placed inside an $n$-th root radical $(\dots)^{1/n}$. The power of the root $\frac{1}{n}$ precisely cancels the exponent $n$ of the dominant base:

$$
(5^n)^{1/n} = 5
$$

3. **The Sub-Dominant Contribution:** The remaining inside term $1 + (2/5)^n$ approaches $1 + 0 = 1$. The outer exponent $\frac{1}{n}$ approaches $0$. Because $1^0 = 1$, the sub-dominant term $2^n$ has zero effect on the limit value. The $n$-th root of a sum of exponentials simply filters out the largest base.

## Final Answer

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5
$$
