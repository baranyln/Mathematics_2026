# Problem 04 Solution

## Problem Statement
Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Vectors Spanning a Plane: Given three non-collinear points $A, B, C$ in $\mathbb{R}^3$, two linearly independent displacement vectors lying entirely within the plane can be constructed from a shared vertex $A$:

$$
u = \overrightarrow{AB} = B - A, \qquad v = \overrightarrow{AC} = C - A
$$

- Normal Vector via Cross Product: The cross product of two non-parallel vectors in the plane yields a normal vector perpendicular to both vectors, and hence perpendicular to the entire plane:

$$
n = u \times v = (u_2 v_3 - u_3 v_2, \; u_3 v_1 - u_1 v_3, \; u_1 v_2 - u_2 v_1)
$$

- Cartesian Plane Equation:

$$
n \cdot (X - A) = 0 \iff n_1(x - x_A) + n_2(y - y_A) + n_3(z - z_A) = 0
$$

- Verification: Check that each point $A, B, C$ identically satisfies the resulting linear equation.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given three points in $\mathbb{R}^3$:

$$
A = (1, 0, 0), \qquad B = (0, 1, 0), \qquad C = (0, 0, 1)
$$

We will construct two vectors $u = \overrightarrow{AB}$ and $v = \overrightarrow{AC}$ lying in the plane, compute their cross product $n = u \times v$ to find a normal vector, establish the Cartesian equation of the plane, and verify the equation against all three given points.

2. **Intermediate Calculations:**
- **Step 1: Construct two displacement vectors lying in the plane:**
From base point $A = (1, 0, 0)$:

$$
\begin{aligned}
u &= \overrightarrow{AB} = B - A \\
  &= (0 - 1, 1 - 0, 0 - 0) \\
  &= (-1, 1, 0)
\end{aligned}
$$

$$
\begin{aligned}
v &= \overrightarrow{AC} = C - A \\
  &= (0 - 1, 0 - 0, 1 - 0) \\
  &= (-1, 0, 1)
\end{aligned}
$$

- **Step 2: Compute the normal vector $n = u \times v$:**
Apply the component-wise cross product formula for $u = (-1, 1, 0)$ and $v = (-1, 0, 1)$:

$$
\begin{aligned}
n_1 &= u_2 v_3 - u_3 v_2 = (1)(1) - (0)(0) = 1 - 0 = 1 \\
n_2 &= u_3 v_1 - u_1 v_3 = (0)(-1) - (-1)(1) = 0 - (-1) = 1 \\
n_3 &= u_1 v_2 - u_2 v_1 = (-1)(0) - (1)(-1) = 0 - (-1) = 1
\end{aligned}
$$

Thus, the normal vector is:

$$
n = (1, 1, 1)
$$

Check orthogonality against both vectors:

$$
n \cdot u = (1)(-1) + (1)(1) + (1)(0) = -1 + 1 + 0 = 0
$$

$$
n \cdot v = (1)(-1) + (1)(0) + (1)(1) = -1 + 0 + 1 = 0
$$

- **Step 3: Establish the Cartesian equation of the plane:**
Using normal vector $n = (1, 1, 1)$ and base point $A = (1, 0, 0)$:

$$
\begin{aligned}
n \cdot (X - A) &= 0 \\
1(x - 1) + 1(y - 0) + 1(z - 0) &= 0 \\
(x - 1) + y + z &= 0 \\
x + y + z - 1 &= 0
\end{aligned}
$$

Equivalently:

$$
x + y + z = 1
$$

- **Step 4: Check the equation on all three points:**
Substitute point $A = (1, 0, 0)$:

$$
x + y + z = 1 + 0 + 0 = 1
$$

Substitute point $B = (0, 1, 0)$:

$$
x + y + z = 0 + 1 + 0 = 1
$$

Substitute point $C = (0, 0, 1)$:

$$
x + y + z = 0 + 0 + 1 = 1
$$

All three points satisfy the equation $x + y + z = 1$.

3. **Evaluation:**
- The vectors $u = (-1, 1, 0)$ and $v = (-1, 0, 1)$ are linearly independent and span the two-dimensional planar subspace.
- Their cross product $n = (1, 1, 1)$ defines the unique normal line perpendicular to the plane.
- The equation $x + y + z = 1$ is symmetric in $x, y, z$, reflecting the symmetric unit-intercept positions of the three points along each coordinate axis.

## Final Answer

$$
\mathrm{Vectors\ in\ plane:} \quad \overrightarrow{AB} = (-1, 1, 0), \qquad \overrightarrow{AC} = (-1, 0, 1)
$$

$$
\mathrm{Normal\ vector:} \quad n = \overrightarrow{AB} \times \overrightarrow{AC} = (1, 1, 1)
$$

$$
\mathrm{Equation\ of\ the\ plane:} \quad x + y + z = 1 \quad (\mathrm{or} \quad x + y + z - 1 = 0)
$$
