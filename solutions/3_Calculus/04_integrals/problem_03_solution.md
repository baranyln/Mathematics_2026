# Problem 03 Solution

## Question

Compute the indefinite integral

$$
\int \left(2e^x + 3\cos x - 4\sin x\right) dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: clear display blocks separated by blank lines, GitHub-safe tables, `aligned` derivations, and neutral academic wording. Mathematically, the solution applies linearity of the indefinite integral together with the catalogue of elementary exponential and trigonometric antiderivatives.

## Solution

### Method Recognition

The integrand is a linear combination of three standard elementary functions—$e^x$, $\cos x$, and $\sin x$—all continuous on $\mathbb{R}$. No substitution or integration by parts is required because each term corresponds directly to a known derivative formula.

### Step 1: Matching Each Term with a Known Derivative

| Term in Integrand | Known Derivative | Resulting Basic Antiderivative |
| --- | --- | --- |
| $e^x$ | $\frac{d}{dx}(e^x) = e^x$ | $e^x$ |
| $\cos x$ | $\frac{d}{dx}(\sin x) = \cos x$ | $\sin x$ |
| $\sin x$ | $\frac{d}{dx}(-\cos x) = \sin x$ | $-\cos x$ |

Special care is required with the sign of the antiderivative of $\sin x$: since $\frac{d}{dx}(\cos x) = -\sin x$, multiplying both sides by $-1$ gives $\frac{d}{dx}(-\cos x) = \sin x$.

### Step 2: Computing the Indefinite Integral

Using linearity to integrate term by term and collecting all individual constants of integration into a single arbitrary constant $C \in \mathbb{R}$ gives

$$
\begin{aligned}
\int \left(2e^x + 3\cos x - 4\sin x\right) dx &= 2\int e^x \, dx + 3\int \cos x \, dx - 4\int \sin x \, dx \\
&= 2e^x + 3\sin x - 4(-\cos x) + C \\
&= 2e^x + 3\sin x + 4\cos x + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

The formula holds for all $x \in \mathbb{R}$.

### Step 3: Verification with One Differentiation

Differentiating the entire result in a single step confirms the calculation:

$$
\begin{aligned}
\frac{d}{dx}\left(2e^x + 3\sin x + 4\cos x + C\right) &= 2e^x + 3\cos x + 4(-\sin x) + 0 \\
&= 2e^x + 3\cos x - 4\sin x.
\end{aligned}
$$

The derivative reproduces the original integrand exactly, including every coefficient and sign.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int \left(2e^x + 3\cos x - 4\sin x\right) dx = 2e^x + 3\sin x + 4\cos x + C, \quad C \in \mathbb{R}
$$
