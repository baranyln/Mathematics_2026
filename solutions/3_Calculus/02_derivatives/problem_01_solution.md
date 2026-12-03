# Problem 01 Solution

## Question
For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Linearity of Differentiation (Sum, Difference, and Constant Multiple Rules):

$$
\frac{d}{dx}[c_1 g_1(x) + c_2 g_2(x)] = c_1 g_1'(x) + c_2 g_2'(x)
$$

- Power Rule and Constant Rule: For any real exponent $n \in \mathbb{R}$ and constant $c \in \mathbb{R}$:

$$
\frac{d}{dx}(x^n) = n x^{n-1}, \qquad \frac{d}{dx}(c) = 0
$$

- Geometric Meaning of the Derivative: The value $f'(a)$ gives the slope of the tangent line to the graph $y = f(x)$ at the point $(a, f(a))$. If $f'(a) > 0$, the tangent line slopes upward from left to right.
- Formatting Standards: Display math blocks (`$$ ... $$`) are separated by blank lines, multiline derivations use `aligned`, and no `\text` macros are used.

## Solution
1. **Domain and Differentiation Plan:**
Since $f(x) = 3x^5 - 2x^3 + 7x - 4$ is a polynomial, it is defined and differentiable on the entire real line $\mathbb{R} = (-\infty, \infty)$. We apply the sum, difference, constant multiple, power, and constant rules term by term to obtain $f'(x)$, evaluate $f'(0)$ and $f'(1)$, and interpret their signs geometrically.

2. **Step-by-Step Computation of $f'(x)$:**
Differentiating term by term:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(3x^5 - 2x^3 + 7x - 4\right) \\
      &= 3\frac{d}{dx}(x^5) - 2\frac{d}{dx}(x^3) + 7\frac{d}{dx}(x^1) - \frac{d}{dx}(4) \\
      &= 3(5x^{5-1}) - 2(3x^{3-1}) + 7(1x^{1-1}) - 0 \\
      &= 15x^4 - 6x^2 + 7x^0 \\
      &= 15x^4 - 6x^2 + 7
\end{aligned}
$$

The derivative $f'(x) = 15x^4 - 6x^2 + 7$ is also a polynomial and is defined for all $x \in \mathbb{R}$.

3. **Evaluation at $x = 0$ and $x = 1$:**
- **At $x = 0$:**
Substitute $x = 0$ into $f'(x)$:

$$
\begin{aligned}
f'(0) &= 15(0)^4 - 6(0)^2 + 7 \\
      &= 0 - 0 + 7 \\
      &= 7
\end{aligned}
$$

Since $7 > 0$, the sign of $f'(0)$ is **positive**.

- **At $x = 1$:**
Substitute $x = 1$ into $f'(x)$:

$$
\begin{aligned}
f'(1) &= 15(1)^4 - 6(1)^2 + 7 \\
      &= 15(1) - 6(1) + 7 \\
      &= 15 - 6 + 7 \\
      &= 9 + 7 \\
      &= 16
\end{aligned}
$$

Since $16 > 0$, the sign of $f'(1)$ is **positive**.

4. **Geometric Interpretation:**
- At $(0, f(0)) = (0, -4)$, the tangent line has slope $m_0 = f'(0) = 7 > 0$, meaning the tangent line is inclined steeply upward from left to right (with equation $y = 7x - 4$).
- At $(1, f(1)) = (1, 4)$, the tangent line has slope $m_1 = f'(1) = 16 > 0$, meaning the tangent line is also rising from left to right, and is even steeper than the tangent line at $x = 0$ because $16 > 7$ (with equation $y = 16x - 12$).
- In both cases, the positive sign of the derivative indicates that $f(x)$ is locally increasing around $x = 0$ and $x = 1$.

![Graph of f(x) = 3x^5 - 2x^3 + 7x - 4 with tangent lines at x=0 and x=1](images/problem_01_tangents.png)

## Final Answer

$$
f'(x) = 15x^4 - 6x^2 + 7 \quad (x \in \mathbb{R})
$$

$$
f'(0) = 7 > 0 \quad \mathrm{(positive\ slope;\ upward\ tangent\ line)}
$$

$$
f'(1) = 16 > 0 \quad \mathrm{(positive\ slope;\ steeper\ upward\ tangent\ line)}
$$
