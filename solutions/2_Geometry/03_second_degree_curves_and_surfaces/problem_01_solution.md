# Problem 01 Solution

## Problem Statement
Recognize the curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Canonical Forms of Second-Degree Plane Curves:
  1. **Circle:** $x^2 + y^2 = R^2$ represents a circle centered at $(0,0)$ with radius $R > 0$. The coefficients of $x^2$ and $y^2$ are equal and positive.
  2. **Ellipse:** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ ($a > 0, b > 0$) represents an ellipse centered at $(0,0)$ with semi-major and semi-minor axes $a$ and $b$. Both quadratic terms are positive with unequal coefficients.
  3. **Parabola:** $y^2 = 2px$ ($p > 0$) represents a parabola with vertex at $(0,0)$ opening along the positive $x$-axis. Exactly one variable is squared and the other is linear.
  4. **Hyperbola:** $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ ($a > 0, b > 0$) represents a hyperbola opening along the $x$-axis with center $(0,0)$, real semi-axis $a$, imaginary semi-axis $b$, and asymptotes $y = \pm \frac{b}{a} x$. The quadratic terms have opposite signs.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all features stated explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We analyze four canonical second-degree equations in the Cartesian plane $\mathbb{R}^2$. For each curve, we identify its algebraic signature (the signs and powers of $x$ and $y$), determine its geometric type, extract its fundamental parameters (center, vertex, axes, radii, or asymptotes), and present its sketch.

2. **Intermediate Calculations & Analysis for Each Curve:**

### Curve 1: $x^2 + y^2 = 9$
- **Algebraic Recognition:**
Both variables $x$ and $y$ are squared, have identical positive coefficients ($1$), and sum to a positive constant ($9 = 3^2$). This matches the canonical circle equation $x^2 + y^2 = R^2$.
- **Key Geometric Features:**
  - Center: $C = (0, 0)$
  - Radius: $R = \sqrt{9} = 3$
  - Intercepts with axes: $(\pm 3, 0)$ on the $x$-axis and $(0, \pm 3)$ on the $y$-axis.
- **Sketch:**
A symmetric circle centered at the origin $(0,0)$ passing through $(3,0)$, $(0,3)$, $(-3,0)$, and $(0,-3)$.

![Circle x^2 + y^2 = 9](images/problem_01_circle.png)

---

### Curve 2: $\frac{x^2}{16} + \frac{y^2}{9} = 1$
- **Algebraic Recognition:**
Both variables $x$ and $y$ appear as squared terms with positive signs, but their denominators differ ($16 \neq 9$). Their sum equals $1$. This matches the canonical ellipse equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.
- **Key Geometric Features:**
  - Center: $C = (0, 0)$
  - Horizontal semi-axis: $a = \sqrt{16} = 4$
  - Vertical semi-axis: $b = \sqrt{9} = 3$
  - Major axis: Since $a = 4 > b = 3$, the major axis lies along the $x$-axis (horizontal stretch).
  - $x$-intercepts (vertices): $(\pm 4, 0)$
  - $y$-intercepts (co-vertices): $(0, \pm 3)$
- **Sketch:**
An elongated oval centered at $(0,0)$ wider horizontally than vertically, spanning from $x = -4$ to $x = 4$ and from $y = -3$ to $y = 3$.

![Ellipse x^2/16 + y^2/9 = 1](images/problem_01_ellipse.png)

---

### Curve 3: $y^2 = 8x$
- **Algebraic Recognition:**
The variable $y$ is squared, whereas $x$ appears to the first power (linear). This asymmetry between the powers of the two variables defines a parabola. The positive coefficient ($8 > 0$) restricts $x$ to $x \ge 0$.
- **Key Geometric Features:**
  - Vertex: $V = (0, 0)$
  - Axis of symmetry: The line $y = 0$ ($x$-axis), because substituting $-y$ leaves the equation unchanged ($(-y)^2 = y^2 = 8x$).
  - Opening direction: Opens to the right (towards $+x$).
  - Parameter $p$: $2p = 8 \implies p = 4$. Focus is at $(p/2, 0) = (2, 0)$ and directrix is $x = -2$.
  - Points for scale: For $x = 2$, $y^2 = 16 \implies y = \pm 4$, yielding points $(2, 4)$ and $(2, -4)$.
- **Sketch:**
A smooth U-shaped curve opening to the right with its vertex at the origin $(0,0)$, symmetric across the horizontal $x$-axis.

![Parabola y^2 = 8x](images/problem_01_parabola.png)

---

### Curve 4: $\frac{x^2}{9} - \frac{y^2}{4} = 1$
- **Algebraic Recognition:**
Both variables $x$ and $y$ are squared, but their terms appear with opposite algebraic signs (positive for $x^2$, negative for $y^2$), equating to $+1$. This is the canonical equation of a hyperbola opening along the positive variable's axis ($x$-axis).
- **Key Geometric Features:**
  - Center: $C = (0, 0)$
  - Real semi-axis: $a = \sqrt{9} = 3$
  - Imaginary semi-axis: $b = \sqrt{4} = 2$
  - Vertices ($x$-intercepts): $(\pm 3, 0)$
  - $y$-intercepts: Setting $x = 0$ gives $-\frac{y^2}{4} = 1 \implies y^2 = -4$, so there are no real $y$-intercepts.
  - Asymptotes: Obtained by setting the right-hand side to $0$:

$$
\frac{x^2}{9} - \frac{y^2}{4} = 0 \implies \frac{y^2}{4} = \frac{x^2}{9} \implies y = \pm \frac{2}{3} x
$$

- **Sketch:**
Two separate symmetric branches opening horizontally to the left ($x \le -3$) and right ($x \ge 3$), with vertices at $(-3,0)$ and $(3,0)$, approaching the diagonal asymptotic guide lines $y = \frac{2}{3}x$ and $y = -\frac{2}{3}x$.

![Hyperbola x^2/9 - y^2/4 = 1](images/problem_01_hyperbola.png)

3. **Evaluation:**
- **Algebraic Dictionary of Recognition:**
  1. $x^2 + y^2 = R^2$: Both quadratic, same positive coefficient $\implies$ **Circle**.
  2. $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$: Both quadratic, positive, different coefficients $\implies$ **Ellipse**.
  3. $y^2 = 2px$: One quadratic, one linear $\implies$ **Parabola**.
  4. $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$: Both quadratic, opposite signs $\implies$ **Hyperbola**.

## Final Answer

$$
x^2 + y^2 = 9 \implies \mathrm{Circle\ with\ center\ } (0,0) \mathrm{\ and\ radius\ } R = 3
$$

$$
\frac{x^2}{16} + \frac{y^2}{9} = 1 \implies \mathrm{Ellipse\ with\ semiaxes\ } a = 4, \; b = 3
$$

$$
y^2 = 8x \implies \mathrm{Parabola\ with\ vertex\ } (0,0) \mathrm{\ opening\ rightward\ along\ } Ox
$$

$$
\frac{x^2}{9} - \frac{y^2}{4} = 1 \implies \mathrm{Hyperbola\ with\ vertices\ } (\pm 3, 0) \mathrm{\ and\ asymptotes\ } y = \pm \frac{2}{3}x
$$
