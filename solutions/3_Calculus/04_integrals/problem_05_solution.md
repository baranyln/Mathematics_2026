# Problem 05 Solution

## Question

Compute the indefinite integral

$$
\int x e^{x^2} \, dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: dollar-sign math delimiters, separated display blocks, GitHub-safe comparison table, and `aligned` derivations without disallowed macros. Mathematically, the solution applies substitution by recognizing the chain-rule pattern $\int g(u(x))\,u'(x)\,dx$, adjusting for a constant factor.

## Solution

### Step 1: Structural Comparison with Problem 4

Although Problem 4 involves a polynomial power and Problem 5 involves an exponential function, both share the exact same substitution architecture: an outer function applied to an inner quadratic expression, multiplied by a constant multiple of the inner expression's derivative.

| Feature | Problem 4: $\int 2x(x^2 + 1)^4 \, dx$ | Problem 5: $\int x e^{x^2} \, dx$ |
| --- | --- | --- |
| Inner function $u(x)$ | $x^2 + 1$ | $x^2$ |
| Inner derivative $u'(x)$ | $2x$ | $2x$ |
| Factor present in integrand | $2x = 1 \cdot u'(x)$ | $x = \frac{1}{2} \cdot u'(x)$ |
| Outer function $g(u)$ | $u^4$ (power) | $e^u$ (exponential) |
| Reduced integral | $\int u^4 \, du$ | $\frac{1}{2}\int e^u \, du$ |

The common feature is that the derivative of the inner function matches the remaining variable factor up to a constant multiple. Thus, substitution is governed by the *structure* of composition and differentiation rather than by whether the outer function is algebraic or exponential.

### Step 2: Computing the Integral by Substitution

Choose the inner function of the exponential as the new variable:

$$
u = x^2.
$$

Differentiating gives

$$
\frac{du}{dx} = 2x \implies du = 2x \, dx \implies x \, dx = \frac{1}{2} \, du.
$$

Substituting $u$ and $x \, dx$ into the integral yields

$$
\begin{aligned}
\int x e^{x^2} \, dx &= \int e^{x^2} \cdot (x \, dx) \\
&= \int e^u \cdot \frac{1}{2} \, du \\
&= \frac{1}{2} \int e^u \, du \\
&= \frac{1}{2} e^u + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Substituting back $u = x^2$ gives

$$
\int x e^{x^2} \, dx = \frac{1}{2} e^{x^2} + C, \quad C \in \mathbb{R},
$$

which is valid for all $x \in \mathbb{R}$.

### Step 3: Verification by Differentiation

Applying the chain rule to the result yields

$$
\begin{aligned}
\frac{d}{dx}\left(\frac{1}{2} e^{x^2} + C\right) &= \frac{1}{2} e^{x^2} \cdot \frac{d}{dx}(x^2) + 0 \\
&= \frac{1}{2} e^{x^2} \cdot (2x) \\
&= x e^{x^2},
\end{aligned}
$$

recovering the original integrand identically.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int x e^{x^2} \, dx = \frac{1}{2} e^{x^2} + C, \quad C \in \mathbb{R}
$$
