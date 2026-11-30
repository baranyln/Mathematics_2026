# Problem 10 Solution

## Problem Statement
Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Orthogonal Projection of a Point onto a Plane:
  1. For a point $P = (x_0, y_0, z_0)$ and a plane $\Pi: a x + b y + c z = d$, the normal line passing through $P$ perpendicular to the plane has parametric equation:

$$
X(t) = P + t n = (x_0 + t a, y_0 + t b, z_0 + t c), \qquad t \in \mathbb{R}
$$

  2. The orthogonal projection $P'$ is the unique intersection of this normal line with the plane $\Pi$, found by substituting $X(t)$ into the plane equation and solving for $t$.
- Reflection of a Point Across a Plane: The reflection point $P''$ lies along the exact same normal line at twice the parameter distance ($t_{\mathrm{ref}} = 2 t_{\mathrm{proj}}$), or equivalently by vector reflection:

$$
P'' = P + 2(P' - P) = 2P' - P
$$

- Midpoint Verification: The midpoint $M$ of the line segment $P P''$ is:

$$
M = \frac{P + P''}{2} = P'
$$

which must identically satisfy the Cartesian equation of the plane.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- The point: $P = (2, 1, 3)$
- The plane $\Pi: x + y + z = 3$

From the plane equation, the normal vector is:

$$
n = (1, 1, 1)
$$

We will set up the normal line passing through $P$, intersect it with $\Pi$ to find the projection $P'$, calculate the symmetric reflection $P''$, and verify that the segment midpoint lies on the plane.

2. **Intermediate Calculations:**
- **Step 1: Construct the normal line through $P$:**
Using base point $P = (2, 1, 3)$ and direction vector $n = (1, 1, 1)$:

$$
\begin{cases}
x = 2 + t, \\
y = 1 + t, \\
z = 3 + t.
\end{cases}
$$

- **Step 2: Find the parameter $t$ of the projection $P'$:**
Substitute the parametric coordinates into the plane equation $x + y + z = 3$:

$$
\begin{aligned}
(2 + t) + (1 + t) + (3 + t) &= 3 \\
(2 + 1 + 3) + (t + t + t) &= 3 \\
6 + 3t &= 3 \\
3t &= 3 - 6 \\
3t &= -3 \\
t &= \frac{-3}{3} = -1
\end{aligned}
$$

- **Step 3: Compute the orthogonal projection $P'$:**
Substitute $t = -1$ into the parametric equations of the normal line:

$$
\begin{aligned}
x_{P'} &= 2 + (-1) = 1 \\
y_{P'} &= 1 + (-1) = 0 \\
z_{P'} &= 3 + (-1) = 2
\end{aligned}
$$

Thus, the orthogonal projection is:

$$
P' = (1, 0, 2)
$$

Check that $P'$ lies on $\Pi$:

$$
1 + 0 + 2 = 3
$$

- **Step 4: Compute the reflection point $P''$:**
The reflection point $P''$ corresponds to double the parameter displacement, $t_{\mathrm{ref}} = 2(-1) = -2$:

$$
\begin{aligned}
x_{P''} &= 2 + (-2) = 0 \\
y_{P''} &= 1 + (-2) = -1 \\
z_{P''} &= 3 + (-2) = 1
\end{aligned}
$$

Equivalently, using the vector formula $P'' = 2P' - P$:

$$
\begin{aligned}
P'' &= 2(1, 0, 2) - (2, 1, 3) \\
    &= (2, 0, 4) - (2, 1, 3) \\
    &= (2 - 2, 0 - 1, 4 - 3) \\
    &= (0, -1, 1)
\end{aligned}
$$

Thus, the reflected point is:

$$
P'' = (0, -1, 1)
$$

- **Step 5: Verify that the midpoint lies on the plane:**
Compute the midpoint $M$ of segment $P P''$:

$$
\begin{aligned}
M &= \frac{P + P''}{2} \\
  &= \left(\frac{2 + 0}{2}, \frac{1 + (-1)}{2}, \frac{3 + 1}{2}\right) \\
  &= \left(\frac{2}{2}, \frac{0}{2}, \frac{4}{2}\right) \\
  &= (1, 0, 2)
\end{aligned}
$$

Notice that $M = P'$. Substitute the coordinates of $M$ into the plane equation $x + y + z = 3$:

$$
x + y + z = 1 + 0 + 2 = 3
$$

The midpoint $M = (1, 0, 2)$ lies on the plane.

3. **Evaluation:**
- The orthogonal projection $P' = (1, 0, 2)$ represents the unique point on the plane closest to $P$.
- The reflection $P'' = (0, -1, 1)$ lies on the opposite side of the plane along the same perpendicular line, at the exact same distance from the plane as $P$.
- The segment $P P''$ is perpendicular to $\Pi$, and its midpoint is precisely $P'$, lying directly on the plane.

## Final Answer

$$
\mathrm{Orthogonal\ projection:} \quad P' = (1, 0, 2)
$$

$$
\mathrm{Reflection\ point:} \quad P'' = (0, -1, 1)
$$

$$
\mathrm{Midpoint:} \quad M = \frac{P + P''}{2} = (1, 0, 2) \in \Pi \quad (1 + 0 + 2 = 3)
$$
