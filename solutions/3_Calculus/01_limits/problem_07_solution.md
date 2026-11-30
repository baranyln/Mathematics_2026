# Problem 07 Solution

## Problem Statement
Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Factoring Method for $\frac{0}{0}$ Indeterminate Forms:
  When evaluating $\lim_{x\to c} \frac{P(x)}{Q(x)}$ where $P(c) = 0$ and $Q(c) = 0$, by the Factor Theorem both polynomials contain the linear factor $(x - c)$. Factor both polynomials and cancel the common factor $(x - c)$ for all $x \neq c$.
- Definition of a Limit at a Point:
  The statement $\lim_{x\to c} f(x) = L$ means that for every $\varepsilon > 0$, there exists $\delta > 0$ such that:

$$
0 < |x - c| < \delta \implies |f(x) - L| < \varepsilon
$$

  The condition $0 < |x - c|$ explicitly restricts attention to a punctured neighborhood of $c$, excluding $x = c$ entirely.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the function:

$$
f(x) = \frac{x^2 - 4x + 3}{x - 3}
$$

Substitute $x = 3$ directly into the numerator and denominator:
- Numerator: $3^2 - 4(3) + 3 = 9 - 12 + 3 = 0$
- Denominator: $3 - 3 = 0$

Direct substitution results in the indeterminate form:

$$
\frac{0}{0}
$$

The expression $f(3) = \frac{0}{0}$ is completely undefined.

2. **Algebraic Manipulation & Limit Laws:**
By the Factor Theorem, since the numerator evaluates to $0$ at $x = 3$, $(x - 3)$ is a factor of $x^2 - 4x + 3$.
Factor the quadratic numerator:

$$
x^2 - 4x + 3 = (x - 3)(x - 1)
$$

Substitute this factorization into the function:

$$
f(x) = \frac{(x - 3)(x - 1)}{x - 3}
$$

In evaluating the limit as $x \to 3$, $x$ approaches $3$ but is strictly not equal to $3$ ($x \neq 3$). Therefore, the factor $(x - 3)$ is non-zero, allowing us to cancel it:

$$
\frac{(x - 3)(x - 1)}{x - 3} = x - 1 \quad (\mathrm{for\ all\ } x \neq 3)
$$

Now compute the limit of the simplified linear function by direct substitution:

$$
\begin{aligned}
\lim_{x\to3} \frac{x^2 - 4x + 3}{x - 3} &= \lim_{x\to3} (x - 1) \\
&= 3 - 1 \\
&= 2
\end{aligned}
$$

3. **Final Evaluation & Explanation of Why $f(3)$ Is Not Needed:**
- **Why the value of the function at $x = 3$ is not needed:**
1. **The Concept of a Limit:** A limit investigates the trend or target value that the outputs $f(x)$ approach as the input $x$ gets closer and closer to $3$. It asks: *"What is $f(x)$ approaching?"*, not *"What is $f(3)$ equal to?"*.
2. **Punctured Neighborhoods:** The formal $\varepsilon$-$\delta$ definition of a limit considers only points satisfying $0 < |x - 3| < \delta$. The strict inequality $0 < |x - 3|$ deliberately excludes the point $x = 3$ from the domain of consideration.
3. **Existence Without Function Value:** At $x = 3$, the function $f(3)$ does not exist (division by zero). The graph of $f(x) = x - 1$ has a removable hole at the point $(3, 2)$. The limit is $2$ regardless of whether $f(3)$ is undefined, assigned to be $2$ (making it continuous), or assigned to be an arbitrary number such as $100$.

## Final Answer

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3} = 2
$$
