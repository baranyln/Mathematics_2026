# Problem 01 Solution

## Problem Statement
Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Dominant Term Strategy for Limits at Infinity:
  For a rational sequence $\frac{P(n)}{Q(n)}$ where both numerator and denominator grow without bound as $n \to \infty$, divide every term in both numerator and denominator by the highest power of $n$ appearing in the denominator ($n^2$).
- Elementary Limit Laws for Sequences:
  - For any positive power $k > 0$ and constant $c \in \mathbb{R}$:

$$
\lim_{n\to\infty} \frac{c}{n^k} = 0
$$

  - The limit of a quotient equals the quotient of the limits, provided the limit of the denominator is non-zero.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the sequence:

$$
a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
$$

As $n \to \infty$:
- Numerator: $4n^2 - 3n + 1 \to \infty$
- Denominator: $2n^2 + 5n - 7 \to \infty$

Direct evaluation yields the indeterminate form:

$$
\frac{\infty}{\infty}
$$

2. **Algebraic Manipulation & Limit Laws:**
To resolve this indeterminate form, divide both the numerator and the denominator by the highest degree power of $n$, which is $n^2$:

$$
\begin{aligned}
\lim_{n\to\infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} &= \lim_{n\to\infty} \frac{\frac{4n^2 - 3n + 1}{n^2}}{\frac{2n^2 + 5n - 7}{n^2}} \\
&= \lim_{n\to\infty} \frac{\frac{4n^2}{n^2} - \frac{3n}{n^2} + \frac{1}{n^2}}{\frac{2n^2}{n^2} + \frac{5n}{n^2} - \frac{7}{n^2}} \\
&= \lim_{n\to\infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
\end{aligned}
$$

Apply the sum, difference, and scalar multiple limit laws:

$$
\begin{aligned}
\lim_{n\to\infty} \left(4 - \frac{3}{n} + \frac{1}{n^2}\right) &= 4 - 3(0) + 0 = 4 \\
\lim_{n\to\infty} \left(2 + \frac{5}{n} - \frac{7}{n^2}\right) &= 2 + 5(0) - 7(0) = 2
\end{aligned}
$$

Because the limit of the denominator is $2 \neq 0$, the quotient limit law applies:

$$
\lim_{n\to\infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}} = \frac{4}{2} = 2
$$

3. **Final Evaluation & Explanation of Dominant Terms:**
- **Why highest-degree terms determine the result:**
As $n$ becomes arbitrarily large, the quadratic terms $4n^2$ and $2n^2$ grow quadratically with the square of $n$, while the linear terms ($3n, 5n$) and constant terms ($1, 7$) grow much more slowly or stay fixed.
Algebraically, factoring out $n^2$ demonstrates that:

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{4n^2 \left(1 - \frac{3}{4n} + \frac{1}{4n^2}\right)}{2n^2 \left(1 + \frac{5}{2n} - \frac{7}{2n^2}\right)} = \frac{4n^2}{2n^2} \cdot \frac{1 - \frac{3}{4n} + \frac{1}{4n^2}}{1 + \frac{5}{2n} - \frac{7}{2n^2}}
$$

The second fraction approaches $\frac{1 - 0 + 0}{1 + 0 - 0} = 1$ as $n \to \infty$. Therefore, the asymptotic behavior of the entire rational expression is governed solely by the ratio of the highest-degree terms:

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} \sim \frac{4n^2}{2n^2} = 2
$$

All lower-order terms contribute vanishing fractional corrections that vanish in the limit.

## Final Answer

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = 2
$$
