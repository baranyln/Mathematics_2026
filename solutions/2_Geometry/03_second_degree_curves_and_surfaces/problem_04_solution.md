# Problem 04 Solution

## Problem Statement
For

$$
y^2=12x,
$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x=3$ and use them to make a sketch.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Canonical Form of a Horizontal Parabola:

$$
y^2 = 2px \quad (p > 0)
$$

where:
- **Vertex:** $V = (0, 0)$ is the extreme point where the curve intersects its symmetry axis.
- **Axis of Symmetry:** The line along which reflection preserves the curve. For $y^2 = 2px$, replacing $y$ with $-y$ gives $(-y)^2 = y^2 = 2px$, confirming that the line $y = 0$ ($x$-axis) is the axis of symmetry.
- **Opening Direction:** Since $y^2 \ge 0$ for all real numbers $y$, the linear side must satisfy $2px \ge 0 \implies x \ge 0$. The parabola exists only for non-negative $x$ and opens in the positive $x$-direction (to the right).
- **Scale Points and Latus Rectum:** Substituting specific $x$-values provides reference points to fix the curvature and scale of the sketch.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the parabola equation:

$$
y^2 = 12x
$$

We will compare this equation with the canonical model $y^2 = 2px$ to identify the vertex $V$, find the axis of symmetry, determine the opening direction, compute the corresponding $y$-values when $x = 3$, and provide instructions for sketching the curve.

2. **Intermediate Calculations:**
- **Step 1: Identify vertex, axis of symmetry, and opening direction:**
1. **Vertex:**
When $x = 0$, $y^2 = 12(0) = 0 \implies y = 0$. The vertex is located at the origin:

$$
V = (0, 0)
$$

2. **Axis of Symmetry:**
Replace $y$ by $-y$ in the equation:

$$
(-y)^2 = y^2 = 12x
$$

The equation is completely invariant under reflection across the horizontal axis $y = 0$. Thus, the axis of symmetry is:

$$
y = 0 \quad (\mathrm{the\ } x\mathrm{-axis})
$$

3. **Opening Direction:**
For any real coordinate $y$, $y^2 \ge 0$. Therefore:

$$
12x \ge 0 \implies x \ge 0
$$

The curve has no points in the left half-plane ($x < 0$). As $x$ increases towards $+\infty$, $y = \pm\sqrt{12x}$ grows without bound. Hence, the parabola **opens to the right** (along the positive $x$-axis).

- **Step 2: Find points on the parabola for $x = 3$:**
Substitute $x = 3$ into the equation $y^2 = 12x$:

$$
\begin{aligned}
y^2 &= 12(3) \\
y^2 &= 36 \\
y &= \pm\sqrt{36} \\
y &= \pm 6
\end{aligned}
$$

Thus, for $x = 3$, there are two points lying on the parabola:

$$
P_1 = (3, 6), \qquad P_2 = (3, -6)
$$

Note that the focal parameter is $2p = 12 \implies p = 6$. The focal length is $p/2 = 3$. Therefore, $x = 3$ is precisely the line through the focus, and the distance between $P_1(3,6)$ and $P_2(3,-6)$ is $6 - (-6) = 12 = 2p$, which is the length of the focal chord (latus rectum).

- **Step 3: Description for Sketching:**
1. Draw the Cartesian axes and mark the vertex at the origin $V(0, 0)$.
2. Draw the symmetry axis $y = 0$ along the $x$-axis.
3. Plot the point $P_1(3, 6)$ in the first quadrant and $P_2(3, -6)$ in the fourth quadrant.
4. Additional guide point: For $x = 0.75 = \frac{3}{4}$, $y^2 = 12\left(\frac{3}{4}\right) = 9 \implies y = \pm 3$, giving $(0.75, 3)$ and $(0.75, -3)$.
5. Sketch a smooth, convex curve starting from the vertex $(0,0)$, curving rightward and passing through $(3, 6)$ in the upper half and $(3, -6)$ in the lower half, widening progressively as $x \to \infty$.

3. **Evaluation:**
- The algebraic form $y^2 = 12x$ exhibits standard horizontal orientation.
- The three key reference points $V(0, 0)$, $P_1(3, 6)$, and $P_2(3, -6)$ uniquely anchor the parabola's position and geometric scale.

## Final Answer

$$
\mathrm{Vertex:} \quad V = (0, 0)
$$

$$
\mathrm{Axis\ of\ symmetry:} \quad y = 0 \quad (\mathrm{the\ } x\mathrm{-axis})
$$

$$
\mathrm{Opening\ direction:} \quad \mathrm{To\ the\ right\ (positive\ } x\mathrm{-direction,\ } x \ge 0)
$$

$$
\mathrm{Points\ for\ } x = 3: \quad P_1 = (3, 6) \quad \mathrm{and} \quad P_2 = (3, -6)
$$
