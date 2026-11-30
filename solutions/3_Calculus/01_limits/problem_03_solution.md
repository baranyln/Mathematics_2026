# Problem 03 Solution

## Problem Statement
Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Conjugation Method for Radical Differences:
  For an expression involving a difference of square roots producing the indeterminate form $\infty - \infty$, multiply and divide by the conjugate sum using the difference-of-squares algebraic identity:

$$
(A - B)(A + B) = A^2 - B^2
$$

- Removing the Indeterminate Form:
  Setting $A = \sqrt{n^2 + 5n}$ and $B = n$, multiplying and dividing by $A + B$ eliminates the radical from the numerator and cancels the leading quadratic terms $n^2 - n^2 = 0$, transforming the difference into a determinate rational form.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all algebraic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the sequence:

$$
a_n = \sqrt{n^2 + 5n} - n
$$

As $n \to \infty$:
- First term: $n^2 + 5n \to \infty \implies \sqrt{n^2 + 5n} \to \infty$
- Second term: $n \to \infty$

Subtracting two infinitely growing quantities yields the indeterminate form:

$$
\infty - \infty
$$

2. **Algebraic Manipulation & Limit Laws:**
Multiply and divide by the conjugate expression $\sqrt{n^2 + 5n} + n$:

$$
\begin{aligned}
\sqrt{n^2 + 5n} - n &= \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n} \\
&= \frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n} \\
&= \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n} \\
&= \frac{5n}{\sqrt{n^2 + 5n} + n}
\end{aligned}
$$

Factor $n^2$ out from inside the square root in the denominator (for $n > 0$, $\sqrt{n^2} = n$):

$$
\begin{aligned}
\sqrt{n^2 + 5n} &= \sqrt{n^2 \left(1 + \frac{5}{n}\right)} = n \sqrt{1 + \frac{5}{n}}
\end{aligned}
$$

Substitute this back into the denominator:

$$
\begin{aligned}
\frac{5n}{\sqrt{n^2 + 5n} + n} &= \frac{5n}{n \sqrt{1 + \frac{5}{n}} + n} \\
&= \frac{5n}{n \left(\sqrt{1 + \frac{5}{n}} + 1\right)} \\
&= \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}
\end{aligned}
$$

Now apply limit laws as $n \to \infty$:

$$
\lim_{n\to\infty} \frac{5}{n} = 0 \implies \lim_{n\to\infty} \sqrt{1 + \frac{5}{n}} = \sqrt{1 + 0} = 1
$$

Evaluate the limit of the quotient:

$$
\begin{aligned}
\lim_{n\to\infty} \left(\sqrt{n^2 + 5n} - n\right) &= \lim_{n\to\infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1} \\
&= \frac{5}{1 + 1} \\
&= \frac{5}{2}
\end{aligned}
$$

3. **Final Evaluation & Explanation of Conjugation:**
- **Why this transformation removes the difficulty:**
1. The original difficulty stems from catastrophic cancellation: both $\sqrt{n^2+5n}$ and $n$ grow at order $n$, so their difference is a tiny residual compared to the size of the terms themselves. Direct evaluation $\infty - \infty$ fails because the difference between two infinite quantities can take any value depending on the balance of sub-leading terms.
2. The identity $(A - B)(A + B) = A^2 - B^2$ squares both terms, which converts the difference of square roots into a simple polynomial difference $(n^2 + 5n) - n^2$.
3. The leading dominant terms $n^2$ and $-n^2$ cancel each other out exactly in the numerator, leaving behind the true linear deviation $5n$.
4. Meanwhile, the conjugate denominator $\sqrt{n^2+5n} + n$ is a **sum** of two positive infinite quantities ($\infty + \infty \to \infty$), which is completely stable and determinate.
5. This converts the indeterminate subtraction $\infty - \infty$ into an ordinary ratio of comparable linear quantities $\frac{5n}{2n}$, which evaluates cleanly to $\frac{5}{2}$.

## Final Answer

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{2}
$$
