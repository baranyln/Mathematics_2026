# Problem 04 Solution

## Question
For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Quotient Rule: For differentiable functions $u(x)$ and $v(x)$ where $v(x) \neq 0$:

$$
\left[\frac{u(x)}{v(x)}\right]' = \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2}
$$

- Domain Consistency: A derivative $f'(x)$ can exist only at points belonging to the domain of $f(x)$. Any zero of the denominator $v(x)$ must be explicitly excluded from both $D_f$ and $D_{f'}$.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Determine the Domain:**
The function $f(x) = \frac{x^2 + 1}{x - 1}$ is a rational function whose numerator $x^2 + 1$ and denominator $x - 1$ are polynomials. The only restriction comes from avoiding division by zero:

$$
x - 1 \neq 0 \iff x \neq 1
$$

Therefore, the domain of $f$ is:

$$
D_f = \{x \in \mathbb{R} : x \neq 1\} = (-\infty, 1) \cup (1, \infty)
$$

2. **Compute and Simplify the Derivative:**
Let $u(x) = x^2 + 1$ and $v(x) = x - 1$. Their derivatives are:

$$
u'(x) = 2x, \qquad v'(x) = 1
$$

Apply the Quotient Rule for all $x \neq 1$:

$$
\begin{aligned}
f'(x) &= \frac{u'(x)v(x) - u(x)v'(x)}{[v(x)]^2} \\
      &= \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2} \\
      &= \frac{(2x^2 - 2x) - (x^2 + 1)}{(x - 1)^2} \\
      &= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x - 1)^2}, \qquad x \neq 1
\end{aligned}
$$

3. **Why the Restriction $x \neq 1$ Remains Important:**
- **In the original function $f(x)$:** At $x = 1$, the numerator is $1^2 + 1 = 2 \neq 0$ while the denominator is $1 - 1 = 0$, creating a vertical asymptote at $x = 1$. Since $f(1)$ is undefined, $f$ cannot have a tangent line or a derivative at $x = 1$.
- **In the derivative $f'(x)$:** The simplified derivative $\frac{x^2 - 2x - 1}{(x - 1)^2}$ still has $(x - 1)^2$ in its denominator, which equals $0$ at $x = 1$ (while the numerator is $1 - 2 - 1 = -2 \neq 0$). Thus $D_{f'} = \{x \in \mathbb{R} : x \neq 1\}$ as well.
- **Sign and Domain Split:** Because $x = 1$ divides the domain into two separate open intervals $(-\infty, 1)$ and $(1, \infty)$, monotonicity or sign conclusions drawn from $f'(x)$ apply separately on each interval and must never cross the vertical asymptote $x = 1$.

## Final Answer

$$
\mathrm{Domain:} \quad D_f = \{x \in \mathbb{R} : x \neq 1\} = (-\infty, 1) \cup (1, \infty)
$$

$$
f'(x) = \frac{x^2 - 2x - 1}{(x - 1)^2}, \qquad x \neq 1
$$

The restriction $x \neq 1$ remains essential because both $f(x)$ and $f'(x)$ are undefined at the vertical asymptote $x = 1$.
