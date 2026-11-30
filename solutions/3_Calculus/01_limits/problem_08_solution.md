# Problem 08 Solution

## Problem Statement
Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Rationalization Method for Radical $\frac{0}{0}$ Forms:
  When a square root causes a $\frac{0}{0}$ indeterminate form at a finite limit point $x = c$, multiply the numerator and the denominator by the conjugate radical expression:

$$
(\sqrt{x} - \sqrt{c})(\sqrt{x} + \sqrt{c}) = x - c
$$

  This generates the linear factor $(x - c)$ in the numerator, canceling the identical zero-producing factor in the denominator.
- Cancellation Principle: For $x \neq c$, canceling $(x - c)$ resolves the singularity and allows direct evaluation.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the function:

$$
f(x) = \frac{\sqrt{x} - 2}{x - 4}
$$

Substitute $x = 4$ directly:
- Numerator: $\sqrt{4} - 2 = 2 - 2 = 0$
- Denominator: $4 - 4 = 0$

Direct substitution yields the indeterminate form:

$$
\frac{0}{0}
$$

2. **Algebraic Manipulation & Limit Laws:**
Multiply both the numerator and the denominator by the conjugate of the numerator, which is $\sqrt{x} + 2$:

$$
\begin{aligned}
\frac{\sqrt{x} - 2}{x - 4} &= \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)} \\
&= \frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)} \\
&= \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}
\end{aligned}
$$

For all $x$ in a punctured neighborhood of $4$ ($x \neq 4$), the term $x - 4$ is non-zero. Cancel the common factor $(x - 4)$:

$$
\frac{x - 4}{(x - 4)(\sqrt{x} + 2)} = \frac{1}{\sqrt{x} + 2} \quad (\mathrm{for\ all\ } x \neq 4)
$$

Now evaluate the limit by direct substitution into the simplified expression:

$$
\begin{aligned}
\lim_{x\to4} \frac{\sqrt{x} - 2}{x - 4} &= \lim_{x\to4} \frac{1}{\sqrt{x} + 2} \\
&= \frac{1}{\sqrt{4} + 2} \\
&= \frac{1}{2 + 2} \\
&= \frac{1}{4}
\end{aligned}
$$

3. **Final Evaluation & Comparison with Exercise 3:**
- **Comparison with Exercise 3:**
  1. **Common Algebraic Mechanism:**
     Both exercises rely on the algebraic identity:

$$
(A - B)(A + B) = A^2 - B^2
$$

     Multiplying by the conjugate sum $(A + B)$ eliminates the square roots by squaring them.
  2. **Application in Exercise 3 (Sequence Limit at Infinity):**
     In Exercise 3 ($\lim_{n\to\infty} (\sqrt{n^2+5n} - n)$), conjugation resolved an indeterminate form of type $\infty - \infty$. Squaring eliminated the dominant quadratic terms $n^2 - n^2 = 0$, transforming the difference into a fraction where the denominator became a sum ($\infty + \infty$).
  3. **Application in Exercise 8 (Function Limit at a Finite Point):**
     In Exercise 8 ($\lim_{x\to4} \frac{\sqrt{x}-2}{x-4}$), conjugation resolves an indeterminate form of type $\frac{0}{0}$. Squaring the numerator produces the factor $(x - 4)$, which directly cancels the zero in the denominator.
  4. **Unifying Principle:**
     In both cases, subtraction between two quantities that approach the same value is converted into multiplication by a conjugate sum that does not vanish, removing the delicate indeterminacy.

## Final Answer

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4} = \frac{1}{4}
$$
