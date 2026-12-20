# Problem 07 Solution

## Question

Compute the indefinite integral

$$
\int x e^x \, dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: dollar-sign delimiters, empty lines around every display block, `aligned` derivations, and no restricted macros. Mathematically, the solution derives and applies integration by parts:

$$
\int u \, dv = uv - \int v \, du.
$$

## Solution

### Step 1: Deriving Integration by Parts from the Product Rule

For two differentiable functions $u(x)$ and $v(x)$, the product differentiation rule states

$$
\frac{d}{dx}\left(u(x)v(x)\right) = u'(x)v(x) + u(x)v'(x).
$$

Integrating both sides with respect to $x$ yields

$$
u(x)v(x) = \int u'(x)v(x) \, dx + \int u(x)v'(x) \, dx.
$$

Rearranging terms isolates one product integral in terms of the other:

$$
\int u(x)v'(x) \, dx = u(x)v(x) - \int v(x)u'(x) \, dx.
$$

In differential notation ($du = u'(x)\,dx$ and $dv = v'(x)\,dx$), this becomes

$$
\int u \, dv = uv - \int v \, du.
$$

Thus, integration by parts is the exact inverse of the product rule: it trades an integral of $u \, dv$ for the boundary-like product $uv$ minus a new integral $\int v \, du$, which is useful whenever $\int v \, du$ is simpler than the original integral.

### Step 2: Choosing $u, dv, du, v$

The integrand $x e^x$ is a product of a polynomial factor $x$ and an exponential factor $e^x$, defined and continuous on all of $\mathbb{R}$. Direct substitution does not apply because the derivative of $x$ is $1$, not related to the exponent in a useful way.

Assign the factors so that differentiation eliminates $x$ while integration leaves $e^x$ unchanged:

$$
\begin{aligned}
u &= x, & dv &= e^x \, dx, \\
du &= dx, & v &= e^x.
\end{aligned}
$$

(Any additive constant in $v = e^x + C_0$ cancels identically in $uv - \int v \, du$, so choosing $C_0 = 0$ is standard and simplest.)

### Step 3: Evaluating the Integral

Applying the integration-by-parts formula yields

$$
\begin{aligned}
\int x e^x \, dx &= uv - \int v \, du \\
&= x e^x - \int e^x \, dx \\
&= x e^x - e^x + C \\
&= (x - 1)e^x + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

This holds for all $x \in \mathbb{R}$.

### Step 4: Verification by Differentiation

Applying the product rule to $x e^x$ and differentiating the remaining terms gives

$$
\begin{aligned}
\frac{d}{dx}\left(x e^x - e^x + C\right) &= \left(1 \cdot e^x + x e^x\right) - e^x + 0 \\
&= e^x + x e^x - e^x \\
&= x e^x,
\end{aligned}
$$

which reproduces the original integrand identically.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int x e^x \, dx = (x - 1)e^x + C, \quad C \in \mathbb{R}
$$
