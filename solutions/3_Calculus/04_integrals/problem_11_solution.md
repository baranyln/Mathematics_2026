# Problem 11 Solution

## Question

For each integral, first state which method is chosen and how it is recognized, and then compute:

1. $\int \sin(3x) \, dx$,
2. $\int x \ln x \, dx$,
3. $\int \frac{x}{\sqrt{x^2 + 1}} \, dx$.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `aligned` derivations, explicit domain conditions, and no restricted macros. Mathematically, the solution selects between linear substitution, integration by parts, and nonlinear substitution based on the algebraic structure of each integrand.

## Solution

### Part 1: $\int \sin(3x) \, dx$

**Method choice and recognition:** *Substitution.* The integrand is a composite function $\sin(3x)$ whose inner function $3x$ is linear, so its derivative is the constant $3$. Because the domain of $\sin(3x)$ is all of $\mathbb{R}$, the antiderivative is valid on $\mathbb{R}$.

**Calculation:**

Let

$$
u = 3x \implies du = 3 \, dx \implies dx = \frac{1}{3} \, du.
$$

Substituting into the integral gives

$$
\begin{aligned}
\int \sin(3x) \, dx &= \int \sin u \cdot \frac{1}{3} \, du \\
&= \frac{1}{3} \int \sin u \, du \\
&= \frac{1}{3}(-\cos u) + C \\
&= -\frac{1}{3}\cos(3x) + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

**Verification:**

$$
\frac{d}{dx}\left(-\frac{1}{3}\cos(3x) + C\right) = -\frac{1}{3}\left(-\sin(3x) \cdot 3\right) + 0 = \sin(3x).
$$

---

### Part 2: $\int x \ln x \, dx$

**Method choice and recognition:** *Integration by parts.* The integrand is a product of a polynomial factor $x$ and a logarithmic factor $\ln x$, and the factor $x$ is not related to the derivative $\frac{1}{x}$ of $\ln x$ in a way that enables substitution. Differentiating $\ln x$ converts it into the algebraic function $\frac{1}{x}$, which combines cleanly with the antiderivative $\frac{x^2}{2}$ of $x$.

**Domain:** Because $\ln x$ is defined for real values only when $x > 0$, the domain of the integrand and the antiderivative is $(0, \infty)$.

**Calculation:**

Choose

$$
\begin{aligned}
u &= \ln x, & dv &= x \, dx, \\
du &= \frac{1}{x} \, dx, & v &= \frac{x^2}{2}.
\end{aligned}
$$

Applying $\int u \, dv = uv - \int v \, du$ gives

$$
\begin{aligned}
\int x \ln x \, dx &= \frac{x^2}{2}\ln x - \int \frac{x^2}{2} \cdot \frac{1}{x} \, dx \\
&= \frac{x^2}{2}\ln x - \frac{1}{2} \int x \, dx \\
&= \frac{x^2}{2}\ln x - \frac{1}{2} \cdot \frac{x^2}{2} + C \\
&= \frac{x^2}{2}\ln x - \frac{x^2}{4} + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

**Verification (on $x > 0$):**

$$
\begin{aligned}
\frac{d}{dx}\left(\frac{x^2}{2}\ln x - \frac{x^2}{4} + C\right) &= \left(x \ln x + \frac{x^2}{2} \cdot \frac{1}{x}\right) - \frac{x}{2} + 0 \\
&= x \ln x + \frac{x}{2} - \frac{x}{2} \\
&= x \ln x.
\end{aligned}
$$

---

### Part 3: $\int \frac{x}{\sqrt{x^2 + 1}} \, dx$

**Method choice and recognition:** *Substitution.* The denominator contains the composite expression $\sqrt{x^2 + 1} = (x^2 + 1)^{1/2}$. The derivative of the inner function $x^2 + 1$ is $2x$, which matches the numerator $x$ up to the constant factor $\frac{1}{2}$.

**Domain:** Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, the square root is strictly positive everywhere and the integrand is continuous on $\mathbb{R}$.

**Calculation:**

Let

$$
u = x^2 + 1 \implies du = 2x \, dx \implies x \, dx = \frac{1}{2} \, du.
$$

Rewriting in terms of $u$ and applying the power rule gives

$$
\begin{aligned}
\int \frac{x}{\sqrt{x^2 + 1}} \, dx &= \int (x^2 + 1)^{-1/2} \cdot (x \, dx) \\
&= \int u^{-1/2} \cdot \frac{1}{2} \, du \\
&= \frac{1}{2} \cdot \frac{u^{-1/2 + 1}}{-1/2 + 1} + C \\
&= \frac{1}{2} \cdot \frac{u^{1/2}}{1/2} + C \\
&= u^{1/2} + C \\
&= \sqrt{x^2 + 1} + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

**Verification:**

$$
\frac{d}{dx}\left((x^2 + 1)^{1/2} + C\right) = \frac{1}{2}(x^2 + 1)^{-1/2} \cdot (2x) + 0 = \frac{x}{\sqrt{x^2 + 1}}.
$$

## Final Answer

$$
\begin{aligned}
1.\quad \int \sin(3x) \, dx &= -\frac{1}{3}\cos(3x) + C \quad (x \in \mathbb{R},\; C \in \mathbb{R}), \\
2.\quad \int x \ln x \, dx &= \frac{x^2}{2}\ln x - \frac{x^2}{4} + C \quad (x > 0,\; C \in \mathbb{R}), \\
3.\quad \int \frac{x}{\sqrt{x^2 + 1}} \, dx &= \sqrt{x^2 + 1} + C \quad (x \in \mathbb{R},\; C \in \mathbb{R})
\end{aligned}
$$
