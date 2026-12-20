# Problem 06 Solution

## Question

Compute the indefinite integral

$$
\int \frac{2x}{x^2 + 5} \, dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `\lvert \dots \rvert` instead of raw vertical bars, `aligned` derivations, and no restricted macros. Mathematically, the solution applies logarithmic substitution for quotients of the form

$$
\int \frac{u'(x)}{u(x)} \, dx = \ln \lvert u(x) \rvert + C \quad (u(x) \neq 0).
$$

## Solution

### Step 1: Checking the Domain and Identifying the Substitution Candidate

For every $x \in \mathbb{R}$, $x^2 \ge 0$, which implies

$$
x^2 + 5 \ge 5 > 0.
$$

Thus, the denominator never vanishes, and the integrand is continuous and defined on all of $\mathbb{R}$.

Select the denominator as the substitution variable:

$$
u = x^2 + 5.
$$

Differentiating $u$ with respect to $x$ gives

$$
\frac{du}{dx} = 2x \implies du = 2x \, dx.
$$

Comparing this with the numerator shows an exact match: the numerator $2x$ is precisely the derivative $u'(x)$ of the denominator $u(x)$.

### Step 2: Source of the Logarithm

Substituting $u = x^2 + 5$ and $du = 2x \, dx$ transforms the integral into

$$
\int \frac{2x}{x^2 + 5} \, dx = \int \frac{1}{u} \, du = \int u^{-1} \, du.
$$

The ordinary power rule $\int u^n \, du = \frac{u^{n+1}}{n+1} + C$ fails when $n = -1$ because $n + 1 = 0$ produces division by zero. Instead, the antiderivative comes from the known logarithmic differentiation rule:

$$
\frac{d}{du}\left(\ln \lvert u \rvert\right) = \frac{1}{u} \quad (u \neq 0).
$$

Therefore, any integral reducing to $\int \frac{1}{u} \, du$ yields $\ln \lvert u \rvert + C$.

### Step 3: Computing the Integral and Simplifying the Absolute Value

Evaluating the transformed integral and substituting back $u = x^2 + 5$ gives

$$
\begin{aligned}
\int \frac{2x}{x^2 + 5} \, dx &= \int \frac{1}{u} \, du \\
&= \ln \lvert u \rvert + C \\
&= \ln \lvert x^2 + 5 \rvert + C, \quad C \in \mathbb{R}.
\end{aligned}
$$

Because $x^2 + 5 > 0$ for all $x \in \mathbb{R}$, we have $\lvert x^2 + 5 \rvert = x^2 + 5$, so the absolute-value bars may be dropped:

$$
\int \frac{2x}{x^2 + 5} \, dx = \ln(x^2 + 5) + C, \quad C \in \mathbb{R}.
$$

### Step 4: Verification by Differentiation

Applying the chain rule to the result yields

$$
\begin{aligned}
\frac{d}{dx}\left(\ln(x^2 + 5) + C\right) &= \frac{1}{x^2 + 5} \cdot \frac{d}{dx}(x^2 + 5) + 0 \\
&= \frac{2x}{x^2 + 5},
\end{aligned}
$$

which matches the original integrand for all $x \in \mathbb{R}$.

## Final Answer

For all $x \in \mathbb{R}$,

$$
\int \frac{2x}{x^2 + 5} \, dx = \ln(x^2 + 5) + C, \quad C \in \mathbb{R}
$$
