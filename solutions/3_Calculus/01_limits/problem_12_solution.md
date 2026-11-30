# Problem 12 Solution

## Problem Statement
Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Standard Limit Involving Euler's Number $e$:
  The fundamental limit from Exercise 5, $\lim_{n\to\infty} \left(1 + \frac{1}{n}\right)^n = e$, translates for a continuous variable $u \to 0$ into the equivalent form:

$$
\lim_{u\to0} (1 + u)^{1/u} = e
$$

- Change of Variables / Substitution for Exponential Limits:
  To reduce $(1 + kx)^{1/x}$ to the standard form:
  1. Set $u = kx$, which implies $x = \frac{u}{k}$ and $u \to 0$ as $x \to 0$.
  2. Rewrite the exponent as $\frac{1}{x} = \frac{k}{u} = \frac{1}{u} \cdot k$.
  3. Apply the exponent law:

$$
(1 + kx)^{1/x} = \left[(1 + u)^{1/u}\right]^k
$$

- Continuity of Power Functions:
  Since $f(t) = t^k$ is continuous for $t > 0$, the limit passes through the exponent:

$$
\lim_{x\to0} \left[(1 + u)^{1/u}\right]^k = \left[\lim_{u\to0} (1 + u)^{1/u}\right]^k = e^k
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all algebraic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Initial Substitution & Form Check:**
We examine the function:

$$
f(x) = (1 + 3x)^{1/x}
$$

as $x \to 0$.
- Base: As $x \to 0$, $1 + 3x \to 1$.
- Exponent: As $x \to 0$, $\frac{1}{x} \to \pm\infty$.

This yields the indeterminate form:

$$
1^\infty
$$

2. **Algebraic Manipulation & Substitution:**
- **Step 1: Connect with Exercise 5:**
In Exercise 5, we established the fundamental limit for sequences:

$$
\lim_{n\to\infty} \left(1 + \frac{1}{n}\right)^n = e
$$

Letting $u = \frac{1}{n}$, as $n \to \infty$ we have $u \to 0^+$.
More generally, for any real variable $u$ approaching $0$ from either side ($u \to 0$):

$$
\lim_{u\to0} (1 + u)^{1/u} = e
$$

- **Step 2: Define the substitution:**
We want the linear term inside the parentheses to be a single variable $u$.
Define the substitution:

$$
u = 3x \iff x = \frac{u}{3}
$$

As $x \to 0$, it follows that:

$$
u = 3x \to 0
$$

- **Step 3: Transform the exponent:**
Express the exponent $\frac{1}{x}$ in terms of the new variable $u$:

$$
\frac{1}{x} = \frac{1}{\frac{u}{3}} = \frac{3}{u} = \frac{1}{u} \cdot 3
$$

- **Step 4: Rewrite the expression:**
Substitute $3x = u$ and $\frac{1}{x} = \frac{3}{u}$ into the original expression:

$$
\begin{aligned}
(1 + 3x)^{1/x} &= (1 + u)^{3/u} \\
&= (1 + u)^{\frac{1}{u} \cdot 3} \\
&= \left[(1 + u)^{1/u}\right]^3
\end{aligned}
$$

3. **Final Evaluation:**
Apply the power limit law, using the fact that the cubic power function $g(t) = t^3$ is continuous everywhere on $\mathbb{R}$:

$$
\begin{aligned}
\lim_{x\to0} (1 + 3x)^{1/x} &= \lim_{u\to0} \left[(1 + u)^{1/u}\right]^3 \\
&= \left[\lim_{u\to0} (1 + u)^{1/u}\right]^3 \\
&= e^3
\end{aligned}
$$

Numerical approximation:

$$
e^3 \approx (2.71828)^3 \approx 20.085537
$$

## Final Answer

$$
\lim_{x\to0}(1+3x)^{1/x} = e^3
$$
