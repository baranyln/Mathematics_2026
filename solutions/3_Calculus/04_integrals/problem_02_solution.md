# Problem 02 Solution

## Question

Compute the indefinite integral

$$
\int \left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right) dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `aligned` multiline derivations, explicit domain conditions, and no restricted macros. Mathematically, the solution converts radical and reciprocal expressions to rational/negative exponents and applies the power rule term by term:

$$
\int x^n \, dx = \frac{x^{n+1}}{n+1} + C \quad (n \neq -1).
$$

## Solution

### Step 1: Domain of the Original Expression

The real-valued integrand consists of three terms:

| Term | Real-Domain Requirement |
| --- | --- |
| $2\sqrt{x}$ | $x \ge 0$ |
| $\frac{3}{x^2}$ | $x \neq 0$ |
| $-x^{1/3}$ | $x \in \mathbb{R}$ |

Taking the intersection of these three conditions excludes all negative numbers and $x = 0$. Therefore, the domain of the integrand is

$$
D = (0, \infty).
$$

All antiderivative calculations below are valid on $(0, \infty)$.

### Step 2: Rewriting as Powers

Expressing every term in the form $a x^n$ yields

$$
2\sqrt{x} + \frac{3}{x^2} - x^{1/3} = 2x^{1/2} + 3x^{-2} - x^{1/3}.
$$

None of the exponents equals $-1$ ($\frac{1}{2} \neq -1$, $-2 \neq -1$, $\frac{1}{3} \neq -1$), so the power rule applies directly to every term.

### Step 3: Term-by-Term Integration

Applying linearity and the power rule gives

$$
\begin{aligned}
\int \left(2x^{1/2} + 3x^{-2} - x^{1/3}\right) dx &= 2 \cdot \frac{x^{1/2 + 1}}{1/2 + 1} + 3 \cdot \frac{x^{-2 + 1}}{-2 + 1} - \frac{x^{1/3 + 1}}{1/3 + 1} + C \\
&= 2 \cdot \frac{x^{3/2}}{3/2} + 3 \cdot \frac{x^{-1}}{-1} - \frac{x^{4/3}}{4/3} + C \\
&= 2 \cdot \frac{2}{3}x^{3/2} - 3x^{-1} - \frac{3}{4}x^{4/3} + C \\
&= \frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Equivalently, in radical form on $(0, \infty)$, the result is

$$
\frac{4}{3}x\sqrt{x} - \frac{3}{x} - \frac{3}{4}x\sqrt[3]{x} + C, \quad C \in \mathbb{R}.
$$

### Step 4: Verification by Differentiation

Differentiating the result on $(0, \infty)$ gives

$$
\begin{aligned}
\frac{d}{dx}\left(\frac{4}{3}x^{3/2} - 3x^{-1} - \frac{3}{4}x^{4/3} + C\right) &= \frac{4}{3} \cdot \frac{3}{2}x^{3/2 - 1} - 3(-1)x^{-1 - 1} - \frac{3}{4} \cdot \frac{4}{3}x^{4/3 - 1} + 0 \\
&= 2x^{1/2} + 3x^{-2} - x^{1/3} \\
&= 2\sqrt{x} + \frac{3}{x^2} - x^{1/3},
\end{aligned}
$$

which matches the original integrand identically on $(0, \infty)$.

## Final Answer

On the domain $x \in (0, \infty)$,

$$
\int \left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right) dx = \frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C, \quad C \in \mathbb{R}
$$
