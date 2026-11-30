# Problem 03 Solution

## Problem Statement
Find the equation of the plane through $P=(1,-2,3)$ and perpendicular to $n=(2,1,-1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Vector Equation of a Plane: A plane in $\mathbb{R}^3$ passing through a given point $P = (x_0, y_0, z_0)$ with normal vector $n = (a, b, c) \neq \mathbf{0}$ is defined as the set of all points $X = (x, y, z)$ such that the displacement vector $\overrightarrow{PX} = X - P$ is orthogonal to $n$:

$$
n \cdot (X - P) = 0
$$

- Cartesian (General) Equation of a Plane: Expanding the dot product yields:

$$
a(x - x_0) + b(y - y_0) + c(z - z_0) = 0
$$

or in expanded standard form:

$$
a x + b y + c z + d = 0, \qquad d = -(a x_0 + b y_0 + c z_0)
$$

- Role of the Normal Vector: The normal vector $n$ completely determines the spatial inclination and orientation of the plane. Every direction vector lying within or parallel to the plane is perpendicular to $n$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic products stated explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- A point through which the plane passes: $P = (1, -2, 3)$
- A normal vector perpendicular to the plane: $n = (2, 1, -1)$

We will set up the vector orthogonality condition $n \cdot (X - P) = 0$, expand it to obtain the general Cartesian equation of the plane, verify the equation by substituting the coordinates of $P$, and provide a geometric explanation of the role of the normal vector.

2. **Intermediate Calculations:**
- **Step 1: Formulate the equation using the point-normal dot product:**
Let $X = (x, y, z)$ be an arbitrary point in $\mathbb{R}^3$. The displacement vector from $P$ to $X$ is:

$$
X - P = (x - 1, y - (-2), z - 3) = (x - 1, y + 2, z - 3)
$$

Imposing the perpendicularity condition $n \cdot (X - P) = 0$:

$$
(2, 1, -1) \cdot (x - 1, y + 2, z - 3) = 0
$$

- **Step 2: Expand the equation into general Cartesian form:**
Carry out the component-wise dot product:

$$
\begin{aligned}
2(x - 1) + 1(y + 2) + (-1)(z - 3) &= 0 \\
2x - 2 + y + 2 - z + 3 &= 0 \\
2x + y - z + (-2 + 2 + 3) &= 0 \\
2x + y - z + 3 &= 0
\end{aligned}
$$

Equivalently, moving the constant term to the right-hand side:

$$
2x + y - z = -3
$$

- **Step 3: Check the result by substituting point $P = (1, -2, 3)$:**
Substitute $x = 1$, $y = -2$, and $z = 3$ into the left-hand side of $2x + y - z + 3 = 0$:

$$
\begin{aligned}
2(1) + 1(-2) - 3 + 3 &= 2 - 2 - 3 + 3 \\
                     &= 0
\end{aligned}
$$

The left-hand side equals $0$, confirming that point $P$ satisfies the equation.

3. **Evaluation & Geometric Role of the Normal Vector:**
- **Role of the Normal Vector:**
In three-dimensional space $\mathbb{R}^3$, a line requires only a direction vector to define its orientation, but a plane has two independent directions of extent. Rather than specifying two basis vectors within the plane, the normal vector $n = (a, b, c)$ provides an efficient, single-vector description:
1. **Defines Orientation:** The normal vector $n$ points perpendicular to the plane. The coefficients $(a, b, c)$ in the Cartesian equation $ax + by + cz + d = 0$ are precisely the components of the normal vector $n = (2, 1, -1)$.
2. **Orthogonality Constraint:** Any point $X$ lies on the plane if and only if the line segment connecting $P$ to $X$ makes a $90^\circ$ angle with $n$, enforced algebraically by $n \cdot (X - P) = 0$.
3. **Spatial Uniqueness:** Fixing a normal vector $n$ defines an entire family of parallel planes; fixing a particular point $P$ pins down the unique plane within that family.

## Final Answer

$$
\mathrm{Equation\ of\ the\ plane:} \quad 2x + y - z + 3 = 0 \quad (\mathrm{or} \quad 2x + y - z = -3)
$$

$$
\mathrm{Verification\ at\ point\ } P(1, -2, 3): \quad 2(1) + (-2) - 3 + 3 = 0
$$
