# Problem 03 Solution

## Problem Statement
For

$$
\frac{x^2}{25}+\frac{y^2}{9}=1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Standard Ellipse Centered at the Origin:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1
$$

where $a > 0$ is the semi-axis along the $x$-direction and $b > 0$ is the semi-axis along the $y$-direction.
- Intercepts with Coordinate Axes:
  - Setting $y = 0$ yields the $x$-intercepts (vertices on the $x$-axis): $x = \pm a$.
  - Setting $x = 0$ yields the $y$-intercepts (vertices on the $y$-axis): $y = \pm b$.
- Direction of Greatest Stretch:
  - The ellipse is more stretched along the coordinate axis corresponding to the larger denominator.
  - If $a > b$, the major axis lies along the $x$-axis; the length of the major axis is $2a$, and the length of the minor axis is $2b$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the canonical equation of an ellipse centered at $(0,0)$:

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1
$$

We will identify the parameters $a^2$ and $b^2$, compute the semiaxis lengths $a$ and $b$, determine all axis intercepts by setting $y = 0$ and $x = 0$, provide a qualitative description for sketching the curve, and explain the relation between the denominators and the geometric elongation.

2. **Intermediate Calculations:**
- **Step 1: Determine the semiaxis lengths:**
Compare the given equation with $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:

$$
a^2 = 25 \implies a = \sqrt{25} = 5
$$

$$
b^2 = 9 \implies b = \sqrt{9} = 3
$$

Thus:
- Horizontal semi-axis length: $a = 5$
- Vertical semi-axis length: $b = 3$

- **Step 2: Find the intercepts with the coordinate axes:**
1. Intercepts with the $x$-axis (set $y = 0$):

$$
\begin{aligned}
\frac{x^2}{25} + \frac{0^2}{9} &= 1 \\
\frac{x^2}{25} &= 1 \\
x^2 &= 25 \\
x &= \pm 5
\end{aligned}
$$

The $x$-intercepts are $(-5, 0)$ and $(5, 0)$.

2. Intercepts with the $y$-axis (set $x = 0$):

$$
\begin{aligned}
\frac{0^2}{25} + \frac{y^2}{9} &= 1 \\
\frac{y^2}{9} &= 1 \\
y^2 &= 9 \\
y &= \pm 3
\end{aligned}
$$

The $y$-intercepts are $(0, -3)$ and $(0, 3)$.

- **Step 3: Description for Sketching:**
The ellipse is centered at the origin $(0,0)$.
- Plot the horizontal vertices along the $x$-axis at $(-5, 0)$ and $(5, 0)$. The full width along the $x$-axis is $2a = 10$.
- Plot the vertical co-vertices along the $y$-axis at $(0, -3)$ and $(0, 3)$. The full height along the $y$-axis is $2b = 6$.
- Enclose the curve within the bounding bounding box $[-5, 5] \times [-3, 3]$ by drawing a smooth, symmetric oval that is tangent to the box at the four intercept points.

3. **Evaluation & Explanation of Stretch Direction:**
- **Along which axis is the ellipse more stretched:**
The ellipse is more stretched along the **$x$-axis**.
- **How this is visible in the equation:**
1. The denominator under $x^2$ is $25 = 5^2$, whereas the denominator under $y^2$ is $9 = 3^2$.
2. Since $25 > 9$, the value of $x^2$ is allowed to reach up to $25$ (when $y = 0$), whereas $y^2$ can only reach up to $9$ (when $x = 0$).
3. In any canonical ellipse equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, each denominator directly specifies the square of the maximum reach (semi-axis length) along that respective coordinate variable. The larger denominator ($25$) belongs to $x$, meaning the domain $[-5, 5]$ of the curve is wider than its range $[-3, 3]$.

## Final Answer

$$
\mathrm{Horizontal\ semi-axis:} \quad a = 5, \qquad \mathrm{Vertical\ semi-axis:} \quad b = 3
$$

$$
x\mathrm{-intercepts:} \quad (-5, 0) \quad \mathrm{and} \quad (5, 0)
$$

$$
y\mathrm{-intercepts:} \quad (0, -3) \quad \mathrm{and} \quad (0, 3)
$$

The ellipse is more stretched along the $x$-axis because the denominator under $x^2$ ($25$) is larger than the denominator under $y^2$ ($9$).
