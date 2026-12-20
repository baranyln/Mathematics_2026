# Problem 01 Solution

## Question

For the function

$$
f(x) = 3x^2 - 4x + 5,
$$

find one antiderivative $F(x)$, write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: neutral academic prose, dollar-sign delimiters only, blank lines surrounding every display block, and multiline `aligned` derivations without `\text`, `\boxed`, or `\operatorname`. Mathematically, the solution applies linearity of integration and the power rule for antiderivatives:

$$
\int x^n \, dx = \frac{x^{n+1}}{n+1} + C \quad (n \neq -1).
$$

## Solution

### Method Recognition

The integrand $f(x) = 3x^2 - 4x + 5$ is a polynomial defined and continuous on all of $\mathbb{R}$. Because differentiation acts linearly and lowers the exponent of each power term by $1$, integration reverses this operation by acting term by term and raising each exponent by $1$.

### Step 1: Finding the General Family of Antiderivatives

Applying linearity and the power rule to each term of $f(x)$ gives

$$
\begin{aligned}
\int f(x) \, dx &= \int \left(3x^2 - 4x + 5\right) dx \\
                &= 3 \int x^2 \, dx - 4 \int x \, dx + 5 \int 1 \, dx \\
                &= 3 \cdot \frac{x^3}{3} - 4 \cdot \frac{x^2}{2} + 5x + C \\
                &= x^3 - 2x^2 + 5x + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Here the domain of both $f$ and every antiderivative $F$ is $(-\infty, \infty) = \mathbb{R}$.

### Step 2: Selecting One Specific Antiderivative

Choosing a particular real value for $C$ produces one member of the family. Taking $C = 0$ yields

$$
F_0(x) = x^3 - 2x^2 + 5x.
$$

Any other choice, such as $C = 7$ giving $x^3 - 2x^2 + 5x + 7$, is also a valid single antiderivative.

### Step 3: Verification by Differentiation

Differentiating the general family $F(x) = x^3 - 2x^2 + 5x + C$ with respect to $x$ recovers the original function:

$$
\begin{aligned}
F'(x) &= \frac{d}{dx}\left(x^3 - 2x^2 + 5x + C\right) \\
      &= 3x^2 - 2(2x) + 5(1) + 0 \\
      &= 3x^2 - 4x + 5 \\
      &= f(x).
\end{aligned}
$$

In particular, $F_0'(x) = 3x^2 - 4x + 5 = f(x)$, confirming both the particular antiderivative and the full family.

### Step 4: Meaning of the Constant $C$

Because the derivative of any constant function is zero ($\frac{d}{dx}(C) = 0$), adding a real constant $C$ to an antiderivative does not alter its derivative. Conversely, by a corollary of the Mean Value Theorem, if two differentiable functions have the same derivative on an interval (here $\mathbb{R}$), then their difference is constant on that interval.

Geometrically, the family $F(x) = x^3 - 2x^2 + 5x + C$ consists of all vertical translations of the base curve $y = x^3 - 2x^2 + 5x$. At any fixed value of $x$, every curve in the family has the same slope $f(x) = 3x^2 - 4x + 5$.

## Final Answer

One antiderivative (for $C = 0$) is

$$
F_0(x) = x^3 - 2x^2 + 5x
$$

and the complete family of antiderivatives on $\mathbb{R}$ is

$$
F(x) = x^3 - 2x^2 + 5x + C, \quad C \in \mathbb{R}
$$
