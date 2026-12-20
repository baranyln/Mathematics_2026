# Problem 06 Solution

## Question
Compute the average value of the function

$$
f(x) = x^2
$$

on the interval $[0, 3]$.

Find a point $c \in [0, 3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

## Applied Hint (`hints.md`)
This solution adheres to `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, and `\left[ F(x) \right]_{a}^{b}` for definite-integral evaluation brackets. It applies the definition of the average value of a continuous function on $[a, b]$ and the Mean Value Theorem for Integrals.

## Solution

### Definitions and Continuity Check
The function $f(x) = x^2$ is a polynomial, hence continuous on the closed interval $[a, b] = [0, 3]$. Therefore:

1. its definite integral on $[0, 3]$ exists, and
2. the hypotheses of the **Mean Value Theorem for Integrals** are satisfied, guaranteeing the existence of at least one point $c \in [0, 3]$ such that $f(c) = f_{\mathrm{avg}}$.

### Step 1. Average Value on $[0, 3]$
By definition, the average value of a continuous function $f$ on $[a, b]$ is

$$
f_{\mathrm{avg}} = \frac{1}{b - a} \int_{a}^{b} f(x)\,dx.
$$

Substituting $a = 0$, $b = 3$, and $f(x) = x^2$:

$$
\begin{aligned}
f_{\mathrm{avg}} &= \frac{1}{3 - 0} \int_{0}^{3} x^2\,dx \\
                 &= \frac{1}{3} \left[ \frac{x^3}{3} \right]_{0}^{3} \\
                 &= \frac{1}{3} \left(\frac{3^3}{3} - \frac{0^3}{3}\right) \\
                 &= \frac{1}{3} \left(\frac{27}{3} - 0\right) \\
                 &= \frac{1}{3} \cdot 9 \\
                 &= 3.
\end{aligned}
$$

### Step 2. Finding the Point $c \in [0, 3]$
Solve the equation $f(c) = f_{\mathrm{avg}}$:

$$
c^2 = 3 \implies c = \sqrt{3} \quad \mathrm{or} \quad c = -\sqrt{3}.
$$

Check membership in the specified interval $[0, 3]$:

- $c = -\sqrt{3} \approx -1.7321 \notin [0, 3]$, so this root is **discarded**.
- $c = \sqrt{3} \approx 1.7321 \in [0, 3]$, since $0 < 3 < 9 \implies 0 < \sqrt{3} < 3$.

Thus the unique point in $[0, 3]$ satisfying $f(c) = f_{\mathrm{avg}}$ is $c = \sqrt{3}$.

![Average value of f(x) = x^2 on the interval 0 to 3 and equal-area rectangle for Problem 6](images/problem_06_average_value.png)

### Step 3. Geometric Interpretation
The definite integral $\int_{0}^{3} x^2\,dx = 9$ represents the area under the parabola $y = x^2$ above the $x$-axis on $[0, 3]$.

- The average value $f_{\mathrm{avg}} = 3$ is the height of the **rectangle** with base $[0, 3]$ (width $3$) that has the exact same area:

  $$
  A_{\mathrm{rect}} = (b - a) \cdot f_{\mathrm{avg}} = 3 \cdot 3 = 9 = \int_{0}^{3} x^2\,dx.
  $$

- Equivalently, the horizontal line $y = 3$ cuts the graph at the point $(\sqrt{3}, 3)$ and balances the curve: the **deficit area** where the curve lies below $y = 3$ on $[0, \sqrt{3}]$ equals the **excess area** where the curve rises above $y = 3$ on $[\sqrt{3}, 3]$. Indeed,

  $$
  \int_{0}^{\sqrt{3}} (3 - x^2)\,dx = \left[3x - \frac{x^3}{3}\right]_{0}^{\sqrt{3}} = 3\sqrt{3} - \sqrt{3} = 2\sqrt{3},
  $$

  and

  $$
  \int_{\sqrt{3}}^{3} (x^2 - 3)\,dx = \left[\frac{x^3}{3} - 3x\right]_{\sqrt{3}}^{3} = (9 - 9) - (\sqrt{3} - 3\sqrt{3}) = 2\sqrt{3}.
  $$

  Notice that $c = \sqrt{3} \approx 1.732$ lies slightly to the right of the midpoint $x = 1.5$ because $f(x) = x^2$ is strictly increasing and concave up on $[0, 3]$.

## Final Answer

$$
f_{\mathrm{avg}} = 3, \qquad c = \sqrt{3} \approx 1.7321 \in [0, 3].
$$
