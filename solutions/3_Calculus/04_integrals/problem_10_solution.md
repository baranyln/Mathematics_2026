# Problem 10 Solution

## Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2 \left(x^2 + 1\right) dx,
$$

using the inequality

$$
1 \le x^2 + 1 \le 5
$$

on $[0, 2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Applied Hint (`hints.md`)

Formatting follows `hints.md`: separate display-math blocks, `\left[ F(x) \right]_{a}^{b}` evaluation brackets, `aligned` equations, and clean GitHub-safe prose. Mathematically, the solution applies the comparison (bounding) property of definite integrals: if $m \le f(x) \le M$ for all $x \in [a, b]$ with $a \le b$, then

$$
m(b - a) \le \int_a^b f(x) \, dx \le M(b - a).
$$

## Solution

### Step 1: Estimating the Range Before Exact Calculation

On the interval $[a, b] = [0, 2]$, the length is $b - a = 2 - 0 = 2$. Because $f(x) = x^2 + 1$ is strictly increasing on $[0, 2]$, its minimum value is $m = f(0) = 1$ and its maximum value is $M = f(2) = 5$, confirming the given bound $1 \le x^2 + 1 \le 5$.

Applying the bounding inequality yields

$$
\begin{aligned}
1 \cdot (2 - 0) &\le \int_0^2 \left(x^2 + 1\right) dx \le 5 \cdot (2 - 0), \\
2 &\le \int_0^2 \left(x^2 + 1\right) dx \le 10.
\end{aligned}
$$

Geometrically, the integral represents the area beneath $y = x^2 + 1$ on $[0, 2]$, which must be at least the area of the inscribed rectangle of height $1$ and width $2$ (area $2$) and at most the area of the circumscribed rectangle of height $5$ and width $2$ (area $10$).

![Lower and upper bounding rectangles for the integral of x squared plus 1 on 0 to 2](images/problem_10_bounds.png)

### Step 2: Exact Calculation

Using the Fundamental Theorem of Calculus with antiderivative $F(x) = \frac{x^3}{3} + x$:

$$
\begin{aligned}
\int_0^2 \left(x^2 + 1\right) dx &= \left[ \frac{x^3}{3} + x \right]_{0}^{2} \\
&= \left(\frac{2^3}{3} + 2\right) - \left(\frac{0^3}{3} + 0\right) \\
&= \frac{8}{3} + 2 \\
&= \frac{8}{3} + \frac{6}{3} \\
&= \frac{14}{3} \approx 4.67.
\end{aligned}
$$

### Step 3: Comparison with the Earlier Estimate

Converting the bounds to thirds makes the comparison explicit:

$$
2 = \frac{6}{3} \le \frac{14}{3} \le \frac{30}{3} = 10.
$$

The exact value $\frac{14}{3} \approx 4.67$ lies comfortably inside $[2, 10]$, consistent with the fact that $y = x^2 + 1$ is concave up and stays closer to $1$ than to $5$ across much of $[0, 2]$.

### Step 4: Types of Computational Errors This Check Detects

An a priori bound check rapidly catches **gross or structural errors**, including:

- **Sign errors or reversed limits**, such as obtaining $-\frac{14}{3} < 2$.
- **Missing or misapplied powers/coefficients** that change the magnitude dramatically (for example, omitting the exponent rule and getting $2^3 + 2 = 10$ or failing to integrate the constant properly, or getting $\frac{2}{3} < 2$ by dropping the $+x$ term).
- **Large arithmetic mistakes** during fraction addition or evaluation that push the answer outside $[2, 10]$.

It does *not* guarantee complete accuracy, because smaller errors that stay within $[2, 10]$ (for example, accidentally computing $4$ or $5$ instead of $\frac{14}{3}$) would still satisfy the inequality.

## Final Answer

A priori bound estimate:

$$
2 \le \int_0^2 \left(x^2 + 1\right) dx \le 10
$$

Exact value (consistent with the estimate):

$$
\int_0^2 \left(x^2 + 1\right) dx = \frac{14}{3}
$$
