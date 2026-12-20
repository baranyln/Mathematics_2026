# Problem 08 Solution

## Question

Compute the indefinite integral

$$
\int x \cos x \, dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, GitHub-safe comparison tables, `aligned` equations, and standard LaTeX without prohibited macros. Mathematically, the solution applies integration by parts ($\int u \, dv = uv - \int v \, du$) with a strategic choice of $u$ and $dv$.

## Solution

### Step 1: Justifying the Choice of Factors

The integrand $x \cos x$ is a product of a degree-$1$ polynomial and a trigonometric function, continuous on all of $\mathbb{R}$. There are two possible assignments for integration by parts:

| Assignment | $u$ and $du$ | $dv$ and $v$ | Resulting Integral $\int v \, du$ | Effect on Complexity |
| --- | --- | --- | --- | --- |
| Choice 1 (convenient) | $u = x$, $du = dx$ | $dv = \cos x \, dx$, $v = \sin x$ | $\int \sin x \, dx$ | Simpler: polynomial factor disappears |
| Choice 2 (unhelpful) | $u = \cos x$, $du = -\sin x \, dx$ | $dv = x \, dx$, $v = \frac{x^2}{2}$ | $-\frac{1}{2}\int x^2 \sin x \, dx$ | Harder: polynomial degree rises from $1$ to $2$ |

Differentiating $x$ reduces it to the constant $1$, while integrating $\cos x$ yields $\sin x$ without increasing algebraic complexity. Reversing the choice raises the power of $x$ to $x^2$, moving away from a basic integral. Therefore, choosing $u = x$ and $dv = \cos x \, dx$ is strictly preferred.

### Step 2: Evaluating the Integral by Parts

Using

$$
\begin{aligned}
u &= x, & dv &= \cos x \, dx, \\
du &= dx, & v &= \sin x,
\end{aligned}
$$

and substituting into $\int u \, dv = uv - \int v \, du$ yields

$$
\begin{aligned}
\int x \cos x \, dx &= x \sin x - \int \sin x \, dx \\
&= x \sin x - (-\cos x) + C \\
&= x \sin x + \cos x + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

The formula is valid for all $x \in \mathbb{R}$.

### Step 3: Verification by Differentiation

Applying the product rule to $x \sin x$ and differentiating the remaining terms gives

$$
\begin{aligned}
\frac{d}{dx}\left(x \sin x + \cos x + C\right) &= \left(1 \cdot \sin x + x \cos x\right) - \sin x + 0 \\
&= \sin x + x \cos x - \sin x \\
&= x \cos x,
\end{aligned}
$$

recovering the original integrand identically.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int x \cos x \, dx = x \sin x + \cos x + C, \quad C \in \mathbb{R}
$$
