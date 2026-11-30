# Problem 07 Solution

## Problem Statement
Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Classification Criteria for Second-Degree Plane Curves:
  Given $A x^2 + B y^2 + C x + D y + E = 0$:
  1. **Ellipse:** $A$ and $B$ have the same sign ($A \cdot B > 0$) with $A \neq B$, equating to a positive constant when shifted.
  2. **Hyperbola:** $A$ and $B$ have opposite signs ($A \cdot B < 0$), equating to a non-zero constant. (When $|A| = |B|$, it is an equilateral or rectangular hyperbola).
  3. **Parabola:** Exactly one of the quadratic coefficients is non-zero ($A = 0$ or $B = 0$) while the other variable appears linearly.
  4. **Degenerate / Empty Set (Imaginary Conic):** When a sum of non-negative terms equals a strictly negative number, no real solution pair $(x, y) \in \mathbb{R}^2$ exists.
- Real Positivity Principle: For any $x, y \in \mathbb{R}$, $x^2 \ge 0$ and $y^2 \ge 0$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We examine four second-degree algebraic equations in $\mathbb{R}^2$. For each equation, we reduce it to standard canonical form, classify the geometric locus, identify its key parameters, and in the fourth case, provide a rigorous proof based on real arithmetic showing that no real points satisfy the equation.

2. **Intermediate Calculations & Classification for Each Equation:**

### Object 1: $4x^2 + 9y^2 = 36$
- **Reduction to Canonical Form:**
Divide both sides of the equation by $36$:

$$
\begin{aligned}
\frac{4x^2}{36} + \frac{9y^2}{36} &= \frac{36}{36} \\
\frac{x^2}{9} + \frac{y^2}{4} &= 1
\end{aligned}
$$

Writing denominators as squares:

$$
\frac{x^2}{3^2} + \frac{y^2}{2^2} = 1
$$

- **Classification:**
This is an **ellipse** centered at $(0, 0)$ with horizontal semi-major axis $a = 3$ and vertical semi-minor axis $b = 2$.

---

### Object 2: $x^2 - y^2 = 1$
- **Reduction to Canonical Form:**
The equation is already in canonical form:

$$
\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1
$$

- **Classification:**
This is an **equilateral (rectangular) hyperbola** centered at $(0, 0)$. It opens along the $x$-axis with real semi-axis $a = 1$, imaginary semi-axis $b = 1$, vertices at $(\pm 1, 0)$, and perpendicular asymptotes $y = \pm x$.

---

### Object 3: $x^2 - 4y = 0$
- **Reduction to Canonical Form:**
Isolate the linear variable $y$:

$$
x^2 = 4y \iff y = \frac{1}{4} x^2
$$

Written in standard focal form $x^2 = 2py$:

$$
x^2 = 2(2)y \implies p = 2
$$

- **Classification:**
This is a vertical **parabola** with vertex at the origin $(0, 0)$, axis of symmetry $x = 0$ ($y$-axis), and opening upwards into the upper half-plane ($y \ge 0$). Its focus is at $(0, 1)$ and its directrix is the line $y = -1$.

---

### Object 4: $x^2 + y^2 + 1 = 0$
- **Algebraic Manipulation:**
Isolate the quadratic sum on the left-hand side:

$$
x^2 + y^2 = -1
$$

- **Classification:**
This equation represents the **empty set** $\emptyset$ (an imaginary or degenerate circle with no real points).

3. **Evaluation & Explanation of Why Case 4 Has No Real Points:**
- **Proof by Real Square Property:**
1. In the field of real numbers $\mathbb{R}$, the square of any real number is non-negative:

$$
x^2 \ge 0 \quad \mathrm{for\ all\ } x \in \mathbb{R}
$$

$$
y^2 \ge 0 \quad \mathrm{for\ all\ } y \in \mathbb{R}
$$

2. Adding these two non-negative quantities yields a non-negative sum:

$$
x^2 + y^2 \ge 0 \quad \mathrm{for\ all\ } (x, y) \in \mathbb{R}^2
$$

3. Adding $1$ to both sides gives:

$$
x^2 + y^2 + 1 \ge 0 + 1 = 1 > 0
$$

4. Because $x^2 + y^2 + 1$ is strictly greater than or equal to $1$ for all real coordinates $(x, y)$, it can never equal $0$:

$$
x^2 + y^2 + 1 \ge 1 \neq 0
$$

Consequently, there is no pair of real numbers $(x, y) \in \mathbb{R}^2$ satisfying the equation. The solution set over $\mathbb{R}^2$ is completely empty.

## Final Answer

$$
4x^2 + 9y^2 = 36 \implies \mathrm{Ellipse\ centered\ at\ } (0,0) \mathrm{\ with\ semiaxes\ } a = 3, \; b = 2
$$

$$
x^2 - y^2 = 1 \implies \mathrm{Equilateral\ hyperbola\ with\ vertices\ } (\pm 1, 0) \mathrm{\ and\ asymptotes\ } y = \pm x
$$

$$
x^2 - 4y = 0 \implies \mathrm{Parabola\ with\ vertex\ } (0,0) \mathrm{\ opening\ upward\ along\ } Oy
$$

$$
x^2 + y^2 + 1 = 0 \implies \mathrm{Empty\ set\ } \emptyset \quad (\mathrm{no\ real\ points,\ since\ } x^2 + y^2 + 1 \ge 1 > 0)
$$
