# Problem 15 Solution

## Problem Statement
Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Completing the Square for Shifted Second-Degree Curves:
  Factor leading coefficients out of quadratic and linear terms before forming squared binomials:

$$
A(x^2 - 2x_0 x) + B(y^2 - 2y_0 y) + C = 0 \implies \frac{(x - x_0)^2}{a^2} + \frac{(y - y_0)^2}{b^2} = 1
$$

- Cross-Sectional Analysis for Quadric Surface Identification:
  1. Determine horizontal cross-sections $z = c$. Analyze the type of curve and the scaling relationship between axes.
  2. Determine axial vertical cross-sections $x = 0$ and $y = 0$. Identify the generating lines or curves and their slopes.
  3. Synthesize the cross-sectional geometry to deduce the surface classification without relying on pre-memorized nomenclature.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We address the problem in two distinct parts:
- Part 1: We reduce $4x^2 + 9y^2 - 8x + 36y + 4 = 0$ to canonical form by completing the square, identify the curve, compute its center and semiaxes, find its principal vertices, and provide sketch instructions.
- Part 2: For $4x^2 + y^2 = z^2$, we strictly avoid naming the surface upfront. We examine horizontal cross-sections $z = c$, the vertical cross-section $x = 0$, and the vertical cross-section $y = 0$, analyze the directional scale factors, and subsequently deduce the true surface identity and sketch description.

2. **Intermediate Calculations:**

### Part 1: The Equation $4x^2 + 9y^2 - 8x + 36y + 4 = 0$
- **Step 1: Group terms and factor out leading coefficients:**
Group the $x$-terms and $y$-terms:

$$
(4x^2 - 8x) + (9y^2 + 36y) + 4 = 0
$$

Factor $4$ from the $x$-terms and $9$ from the $y$-terms:

$$
4(x^2 - 2x) + 9(y^2 + 4y) + 4 = 0
$$

- **Step 2: Complete the square inside each bracket:**
For $x$:

$$
x^2 - 2x = (x - 1)^2 - 1^2 = (x - 1)^2 - 1
$$

For $y$:

$$
y^2 + 4y = (y + 2)^2 - 2^2 = (y + 2)^2 - 4
$$

Substitute these into the equation:

$$
\begin{aligned}
4[(x - 1)^2 - 1] + 9[(y + 2)^2 - 4] + 4 &= 0 \\
4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 + 4 &= 0 \\
4(x - 1)^2 + 9(y + 2)^2 - 36 &= 0 \\
4(x - 1)^2 + 9(y + 2)^2 &= 36
\end{aligned}
$$

- **Step 3: Normalize to canonical form:**
Divide both sides by $36$:

$$
\begin{aligned}
\frac{4(x - 1)^2}{36} + \frac{9(y + 2)^2}{36} &= \frac{36}{36} \\
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} &= 1
\end{aligned}
$$

Since $9 = 3^2$ and $4 = 2^2$:

$$
\frac{(x - 1)^2}{3^2} + \frac{(y + 2)^2}{2^2} = 1
$$

- **Step 4: Identify curve and key geometric features:**
The curve is a **shifted ellipse**.
- Center: $C = (x_0, y_0) = (1, -2)$
- Horizontal semi-axis: $a = \sqrt{9} = 3$
- Vertical semi-axis: $b = \sqrt{4} = 2$
- Major axis: The ellipse is elongated horizontally because $a = 3 > b = 2$.
- Major vertices (endpoints of horizontal axis):

$$
(x_0 \pm a, y_0) = (1 \pm 3, -2) \implies V_1 = (4, -2), \quad V_2 = (-2, -2)
$$

- Minor co-vertices (endpoints of vertical axis):

$$
(x_0, y_0 \pm b) = (1, -2 \pm 2) \implies B_1 = (1, 0), \quad B_2 = (1, -4)
$$

- **Step 5: Sketch Description for Part 1:**
Plot the center at $(1, -2)$. Construct a horizontal segment of length $2a = 6$ from $x = -2$ to $x = 4$ through $(1, -2)$, and a vertical segment of length $2b = 4$ from $y = -4$ to $y = 0$ through $(1, -2)$. Draw a smooth oval tangent to the bounding rectangle $[-2, 4] \times [-4, 0]$ at the four vertices.

---

### Part 2: The Equation $4x^2 + y^2 = z^2$
- **Step 1: Horizontal cross-sections $z = c$:**
Substitute $z = c$ into the equation:

$$
4x^2 + y^2 = c^2
$$

  1. **Case $c = 0$ (the $xy$-plane):**

$$
4x^2 + y^2 = 0 \implies x = 0, \quad y = 0
$$

The intersection in the plane $z = 0$ is the **single point** $(0, 0, 0)$ (the origin).

  2. **Case $c \neq 0$:**
Divide through by $c^2 > 0$:

$$
\frac{4x^2}{c^2} + \frac{y^2}{c^2} = 1 \iff \frac{x^2}{\left(\frac{|c|}{2}\right)^2} + \frac{y^2}{|c|^2} = 1
$$

In each horizontal plane $z = c \neq 0$, the cross-section is an **ellipse** centered at $(0, 0, c)$ with:
- Horizontal semi-axis along $x$: $a(c) = \frac{|c|}{2}$
- Vertical semi-axis along $y$: $b(c) = |c|$

**Scale Observation:** For any height $c$, $b(c) = 2 a(c)$. The cross-section is stretched along the $y$-axis by exactly a factor of $2$ compared to its width along the $x$-axis. Both semiaxes expand linearly with height $|c|$.

- **Step 2: Vertical cross-section by $x = 0$ (the $yz$-plane):**
Substitute $x = 0$:

$$
0 + y^2 = z^2 \iff z^2 - y^2 = 0 \iff (z - y)(z + y) = 0
$$

In the $yz$-plane, this represents **two intersecting straight lines**:

$$
z = y \quad \mathrm{and} \quad z = -y
$$

These lines pass through the origin $(0, 0, 0)$ with slopes $m = \pm 1$ ($45^\circ$ inclination).

- **Step 3: Vertical cross-section by $y = 0$ (the $xz$-plane):**
Substitute $y = 0$:

$$
4x^2 + 0 = z^2 \iff z^2 - (2x)^2 = 0 \iff (z - 2x)(z + 2x) = 0
$$

In the $xz$-plane, this represents **two intersecting straight lines**:

$$
z = 2x \quad \mathrm{and} \quad z = -2x
$$

These lines pass through the origin $(0, 0, 0)$ with steeper slopes $m = \pm 2$.

- **Step 4: Identification of the Surface:**
We synthesize the three geometric findings:
1. Slicing with horizontal planes $z = c$ produces ellipses whose dimensions grow linearly with $|z|$.
2. Vertical slices through the coordinate planes produce pairs of straight lines intersecting at the origin.
3. Every line connecting the origin $(0, 0, 0)$ to any point on an elliptical cross-section lies entirely on the surface.

Therefore, the surface is an **elliptic cone** (a cone with an elliptical base) having its vertex (apex) at the origin $(0, 0, 0)$ and its axis of symmetry along the $z$-axis.

- **Step 5: Sketch Description for Part 2:**
Draw the three coordinate axes. Mark the apex at $(0, 0, 0)$.
At height $z = 2$, draw the horizontal ellipse $\frac{x^2}{1^2} + \frac{y^2}{2^2} = 1$ with semiaxes $1$ along $x$ and $2$ along $y$.
At height $z = -2$, draw the symmetric horizontal ellipse $\frac{x^2}{1^2} + \frac{y^2}{2^2} = 1$.
Connect the boundary of each ellipse to the apex $(0, 0, 0)$ with straight generating rays. Notice that the cone is narrower along the $x$-direction (steeper slope $\pm 2$) and wider along the $y$-direction (gentler slope $\pm 1$).

3. **Evaluation:**
- Part 1 reduces to a shifted ellipse with center $(1, -2)$ and semiaxes $a = 3, b = 2$.
- Part 2 builds the structure from the ground up: horizontal ellipses with axis ratio $b/a = 2$, vertical line sections $z = \pm y$ and $z = \pm 2x$, leading uniquely to the identification of an **elliptic cone**.

## Final Answer

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0 \implies \frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1 \quad (\mathrm{Shifted\ Ellipse})
$$

$$
\mathrm{Center:} \quad C = (1, -2), \qquad \mathrm{Semiaxis\ lengths:} \quad a = 3, \; b = 2
$$

$$
4x^2 + y^2 = z^2 \implies \begin{cases} z = c: & \frac{x^2}{(|c|/2)^2} + \frac{y^2}{|c|^2} = 1 \quad (\mathrm{ellipses\ with\ } b/a = 2) \\ x = 0: & z = \pm y \quad (\mathrm{straight\ lines,\ slope\ } \pm 1) \\ y = 0: & z = \pm 2x \quad (\mathrm{straight\ lines,\ slope\ } \pm 2) \end{cases}
$$

The second surface is an **elliptic cone** with vertex at $(0, 0, 0)$ and axis of symmetry along $Oz$.
