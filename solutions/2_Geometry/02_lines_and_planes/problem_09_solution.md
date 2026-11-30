# Problem 09 Solution

## Problem Statement
Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Distance from a Point to a Line in $\mathbb{R}^2$: For a point $P = (x_0, y_0)$ and a line given in general form $a x + b y + c = 0$, the perpendicular distance is:

$$
d(P, L) = \frac{|a x_0 + b y_0 + c|}{\sqrt{a^2 + b^2}} = \frac{|a x_0 + b y_0 + c|}{\|n\|}
$$

where $n = (a, b)$ is the normal vector to the line.
- Distance from a Point to a Plane in $\mathbb{R}^3$: For a point $Q = (x_0, y_0, z_0)$ and a plane given in Cartesian form $a x + b y + c z + d = 0$, the perpendicular distance is:

$$
d(Q, \Pi) = \frac{|a x_0 + b y_0 + c z_0 + d|}{\sqrt{a^2 + b^2 + c^2}} = \frac{|a x_0 + b y_0 + c z_0 + d|}{\|n\|}
$$

where $n = (a, b, c)$ is the normal vector to the plane.
- Geometric Unification via Normal Projection: Both formulas represent the absolute value of the scalar projection of a displacement vector from an arbitrary point on the geometric object onto the unit normal vector $\hat{n} = \frac{n}{\|n\|}$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
- **Part 1 (Line in $\mathbb{R}^2$):**
  - Point: $P = (2, 3)$
  - Line $L: 3x + 4y - 10 = 0$
  - Coefficients: $a = 3$, $b = 4$, $c = -10$
  - Normal vector: $n = (3, 4)$

- **Part 2 (Plane in $\mathbb{R}^3$):**
  - Point: $Q = (2, -1, 3)$
  - Plane $\Pi: 2x - 2y + z - 4 = 0$
  - Coefficients: $a = 2$, $b = -2$, $c = 1$, $d = -4$
  - Normal vector: $n = (2, -2, 1)$

We will compute both distances step-by-step, compare the algebraic structures of the two formulas, and explain their underlying vector geometric interpretation.

2. **Intermediate Calculations:**
- **Step 1: Compute the distance from $P$ to the line:**
Evaluate the norm of the normal vector $n = (3, 4)$:

$$
\begin{aligned}
\|n\| &= \sqrt{a^2 + b^2} \\
      &= \sqrt{3^2 + 4^2} \\
      &= \sqrt{9 + 16} \\
      &= \sqrt{25} \\
      &= 5
\end{aligned}
$$

Evaluate the numerator by substituting $P = (2, 3)$ into the line's general form:

$$
\begin{aligned}
|a x_0 + b y_0 + c| &= |3(2) + 4(3) - 10| \\
                    &= |6 + 12 - 10| \\
                    &= |18 - 10| \\
                    &= |8| \\
                    &= 8
\end{aligned}
$$

Compute the distance:

$$
d(P, L) = \frac{8}{5} = 1.6
$$

- **Step 2: Compute the distance from $Q$ to the plane:**
Evaluate the norm of the normal vector $n = (2, -2, 1)$:

$$
\begin{aligned}
\|n\| &= \sqrt{a^2 + b^2 + c^2} \\
      &= \sqrt{2^2 + (-2)^2 + 1^2} \\
      &= \sqrt{4 + 4 + 1} \\
      &= \sqrt{9} \\
      &= 3
\end{aligned}
$$

Evaluate the numerator by substituting $Q = (2, -1, 3)$ into the plane's Cartesian form:

$$
\begin{aligned}
|a x_0 + b y_0 + c z_0 + d| &= |2(2) - 2(-1) + 1(3) - 4| \\
                            &= |4 + 2 + 3 - 4| \\
                            &= |9 - 4| \\
                            &= |5| \\
                            &= 5
\end{aligned}
$$

Compute the distance:

$$
d(Q, \Pi) = \frac{5}{3}
$$

3. **Evaluation & Geometric Comparison:**
- **Comparison of the Two Formulas:**
Both formulas have the identical mathematical form:

$$
d = \frac{|\mathrm{Cartesian\ expression\ evaluated\ at\ point}|}{\|\mathrm{normal\ vector}\|}
$$

- In dimension $2$: The normal vector has two components $n = (a, b)$, and the line has equation $ax + by + c = 0$. The norm in the denominator is $\sqrt{a^2 + b^2}$.
- In dimension $3$: The normal vector has three components $n = (a, b, c)$, and the plane has equation $ax + by + cz + d = 0$. The norm in the denominator is $\sqrt{a^2 + b^2 + c^2}$.

- **Common Connection with the Normal Direction:**
The shortest distance from a point to a flat manifold (a line in $\mathbb{R}^2$ or a plane in $\mathbb{R}^3$) is measured strictly along the perpendicular direction, which is the line parallel to the normal vector $n$.
Let $X_0$ be any point lying on the manifold (so $n \cdot X_0 + \mathrm{const} = 0$). The vector connecting $X_0$ to the external point $P$ is $P - X_0$.
The perpendicular distance is the length of the orthogonal projection of this displacement vector onto the normal vector:

$$
d = \left| \mathrm{comp}_n (P - X_0) \right| = \frac{|n \cdot (P - X_0)|}{\|n\|} = \frac{|n \cdot P - n \cdot X_0|}{\|n\|}
$$

Since $-n \cdot X_0$ equals the constant term $c$ (or $d$) of the equation, the numerator evaluates to $|a x_0 + b y_0 + c|$ or $|a x_0 + b y_0 + c z_0 + d|$.
Dividing by $\|n\|$ normalizes the normal vector to unit length, ensuring the distance is measured in true Euclidean units.

## Final Answer

$$
d(P, L) = \frac{8}{5}
$$

$$
d(Q, \Pi) = \frac{5}{3}
$$
