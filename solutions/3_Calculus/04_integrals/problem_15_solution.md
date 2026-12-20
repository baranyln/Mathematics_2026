# Problem 15 Solution

## Question

The function $F$ satisfies

$$
F'(x) = 2x e^{x^2}
$$

and

$$
F(0) = 3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0) = 3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x = 0$.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `aligned` derivations, neutral academic wording, and standard LaTeX without prohibited macros. Mathematically, the solution combines integration by substitution with solving an initial-value condition to uniquely determine the constant of integration.

## Solution

### Part 1: Recognizing the Method

Recovering $F(x)$ from its derivative $F'(x)$ requires finding the indefinite integral

$$
F(x) = \int 2x e^{x^2} \, dx.
$$

The integrand is a composition $e^{x^2}$ (inner function $x^2$, outer function $e^u$) multiplied by $2x$, which is the **exact derivative** of the inner function $x^2$:

$$
\frac{d}{dx}(x^2) = 2x.
$$

Therefore, the appropriate method is **integration by substitution** with $u = x^2$ (as in Problems 4 and 5). The function $2x e^{x^2}$ is continuous on all of $\mathbb{R}$, so the antiderivative family is valid on $\mathbb{R}$.

### Part 2: Determining the Entire Family of Functions

Let

$$
u = x^2 \implies du = 2x \, dx.
$$

Substituting into the integral gives

$$
\begin{aligned}
F(x) &= \int e^{x^2} \cdot (2x \, dx) \\
&= \int e^u \, du \\
&= e^u + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Returning to the original variable $x$ yields the complete family of antiderivatives on $\mathbb{R}$:

$$
F(x) = e^{x^2} + C, \quad C \in \mathbb{R}.
$$

### Part 3: Applying the Initial Condition $F(0) = 3$

Substituting $x = 0$ into the general family and enforcing $F(0) = 3$ gives

$$
\begin{aligned}
F(0) &= 3 \\
e^{0^2} + C &= 3 \\
e^0 + C &= 3 \\
1 + C &= 3 \\
C &= 2.
\end{aligned}
$$

Selecting $C = 2$ singles out the unique member of the family passing through $(0, 3)$:

$$
F(x) = e^{x^2} + 2.
$$

### Part 4: Verification

**Verification by differentiation:**

Applying the chain rule gives

$$
\begin{aligned}
F'(x) &= \frac{d}{dx}\left(e^{x^2} + 2\right) \\
&= e^{x^2} \cdot \frac{d}{dx}(x^2) + 0 \\
&= 2x e^{x^2},
\end{aligned}
$$

which matches the given derivative for all $x \in \mathbb{R}$.

**Verification of the initial condition:**

Substituting $x = 0$ gives

$$
F(0) = e^{0^2} + 2 = e^0 + 2 = 1 + 2 = 3,
$$

which satisfies $F(0) = 3$ identically.

## Final Answer

$$
F(x) = e^{x^2} + 2 \quad (x \in \mathbb{R})
$$
