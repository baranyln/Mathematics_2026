# Problem 04 Solution

## Question

Compute the indefinite integral

$$
\int 2x(x^2 + 1)^4 \, dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: clean display math blocks with surrounding blank lines, `aligned` equations, and standard LaTeX without prohibited macros. Mathematically, the solution applies integration by substitution, which reverses the chain rule:

$$
\int g(u(x))\,u'(x) \, dx = \int g(u) \, du.
$$

## Solution

### Step 1: Recognizing the Substitution Candidate

The integrand contains the composite expression $(x^2 + 1)^4$, whose inner function is $x^2 + 1$ and outer function is $u \mapsto u^4$. Setting

$$
u = x^2 + 1
$$

gives the derivative

$$
\frac{du}{dx} = 2x,
$$

or in differential form,

$$
du = 2x \, dx.
$$

The factor $2x$ appears explicitly in the integrand multiplying $(x^2 + 1)^4$. Therefore, the integrand has the exact chain-rule form $g(u(x))\,u'(x)$ with $g(u) = u^4$.

### Step 2: Evaluating the Integral by Substitution

Rewriting the integral in terms of $u$ and applying the power rule yields

$$
\begin{aligned}
\int 2x(x^2 + 1)^4 \, dx &= \int (x^2 + 1)^4 \cdot (2x \, dx) \\
&= \int u^4 \, du \\
&= \frac{u^5}{5} + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Returning to the original variable $x$ by substituting $u = x^2 + 1$ gives

$$
\int 2x(x^2 + 1)^4 \, dx = \frac{(x^2 + 1)^5}{5} + C, \quad C \in \mathbb{R}.
$$

Since both the integrand and the antiderivative are polynomials, this holds for all $x \in \mathbb{R}$.

### Step 3: Verification by Differentiation

Applying the chain rule to the result yields

$$
\begin{aligned}
\frac{d}{dx}\left(\frac{(x^2 + 1)^5}{5} + C\right) &= \frac{1}{5} \cdot 5(x^2 + 1)^4 \cdot \frac{d}{dx}(x^2 + 1) + 0 \\
&= (x^2 + 1)^4 \cdot 2x \\
&= 2x(x^2 + 1)^4.
\end{aligned}
$$

The derivative matches the original integrand identically, confirming the solution.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int 2x(x^2 + 1)^4 \, dx = \frac{(x^2 + 1)^5}{5} + C, \quad C \in \mathbb{R}
$$
