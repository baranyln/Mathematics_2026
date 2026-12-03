# Problem 10 Solution

## Question
For

$$
f(x)=x^2-3x+1
$$

find the equation of the tangent line at the point with $x=2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Equation of the Tangent Line: For a function $f$ differentiable at $x = a$, the tangent line passing through the point of tangency $(a, f(a))$ with slope $m = f'(a)$ is given in point-slope form by:

$$
y - f(a) = f'(a)(x - a) \iff y = f(a) + f'(a)(x - a)
$$

- Verification: Substituting $x = a$ into the linear tangent equation must reproduce $y = f(a)$.
- Formatting Standards: Display math blocks (`$$ ... $$`) separated by blank lines, multiline derivations in `aligned`, and no `\text` macros.

## Solution
1. **Domain and Point of Tangency:**
Since $f(x) = x^2 - 3x + 1$ is a polynomial, it is defined and differentiable for all $x \in \mathbb{R}$.
Compute the $y$-coordinate at $x = 2$:

$$
\begin{aligned}
f(2) &= 2^2 - 3(2) + 1 \\
     &= 4 - 6 + 1 \\
     &= -2 + 1 \\
     &= -1
\end{aligned}
$$

Thus, the point of tangency is:

$$
P = (2, -1)
$$

2. **Compute the Derivative $f'(x)$ and Slope $f'(2)$:**
Differentiate $f(x)$ using the sum, difference, and power rules:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(x^2 - 3x + 1\right) \\
      &= 2x - 3(1) + 0 \\
      &= 2x - 3
\end{aligned}
$$

Evaluate at $x = 2$:

$$
\begin{aligned}
f'(2) &= 2(2) - 3 \\
      &= 4 - 3 \\
      &= 1
\end{aligned}
$$

The slope of the tangent line at $(2, -1)$ is $m = f'(2) = 1$.

3. **Find the Equation of the Tangent Line:**
Substitute $a = 2$, $f(2) = -1$, and $f'(2) = 1$ into the point-slope formula $y - f(a) = f'(a)(x - a)$:

$$
\begin{aligned}
y - (-1) &= 1(x - 2) \\
y + 1 &= x - 2 \\
y &= x - 2 - 1 \\
y &= x - 3
\end{aligned}
$$

4. **Verify That the Point of Tangency Lies on the Tangent Line:**
Substitute $x = 2$ and $y = -1$ into the tangent line equation $y = x - 3$:
- Left-hand side: $y = -1$
- Right-hand side: $x - 3 = 2 - 3 = -1$

Since $-1 = -1$, the point $(2, -1)$ lies on the tangent line $y = x - 3$.

![Parabola f(x) = x^2 - 3x + 1 and tangent line at x = 2](images/problem_10_tangent_line.png)

## Final Answer

$$
\mathrm{Point\ of\ tangency:} \quad (2, -1)
$$

$$
\mathrm{Slope:} \quad f'(2) = 1
$$

$$
\mathrm{Equation\ of\ tangent\ line:} \quad y = x - 3 \quad (\mathrm{or\ } x - y - 3 = 0)
$$
