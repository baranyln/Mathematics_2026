# Problem 11 Solution

## Problem Statement
Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Plane Determined by a Line and an External Point:
  1. Extract a base point $P_0$ and direction vector $v$ from the line equation $X(t) = P_0 + t v$.
  2. Form a second coplanar vector connecting $P_0$ to the given point $P$:

$$
u = P - P_0
$$

  3. The normal vector $n$ to the plane must be perpendicular to both coplanar directions $v$ and $u$, obtained via the vector cross product:

$$
n = v \times u
$$

  4. The Cartesian equation of the plane is then given by:

$$
n \cdot (X - P) = 0 \iff n_1(x - x_P) + n_2(y - y_P) + n_3(z - z_P) = 0
$$

- Complete Verification:
  - Verify that the point $P$ satisfies the equation.
  - Verify that the parametric coordinates of the entire line satisfy the plane equation identically for all $t \in \mathbb{R}$.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all algebraic steps shown in full.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- The line $L: (x, y, z) = (1, 0, 2) + t(1, 1, -1)$ with base point $P_0 = (1, 0, 2)$ and direction vector $v = (1, 1, -1)$.
- The external point $P = (0, 2, 1)$.

We will construct the displacement vector $u = P - P_0$, compute the normal vector $n = v \times u$, establish the Cartesian plane equation, and verify that both the point $P$ and the entire line $L$ lie on the plane.

2. **Intermediate Calculations:**
- **Step 1: Construct the second in-plane vector $u = P - P_0$:**
Subtract coordinates of $P_0 = (1, 0, 2)$ from $P = (0, 2, 1)$:

$$
\begin{aligned}
u &= P - P_0 \\
  &= (0 - 1, 2 - 0, 1 - 2) \\
  &= (-1, 2, -1)
\end{aligned}
$$

Notice that $u = (-1, 2, -1)$ is not a scalar multiple of $v = (1, 1, -1)$ (since $-1/1 \neq 2/1$), confirming that $P$ does not lie on the line and that $u$ and $v$ span a unique plane.

- **Step 2: Compute the normal vector $n = v \times u$:**
Evaluate the cross product between $v = (1, 1, -1)$ and $u = (-1, 2, -1)$:

$$
\begin{aligned}
n_1 &= v_2 u_3 - v_3 u_2 = (1)(-1) - (-1)(2) = -1 - (-2) = -1 + 2 = 1 \\
n_2 &= v_3 u_1 - v_1 u_3 = (-1)(-1) - (1)(-1) = 1 - (-1) = 1 + 1 = 2 \\
n_3 &= v_1 u_2 - v_2 u_1 = (1)(2) - (1)(-1) = 2 - (-1) = 2 + 1 = 3
\end{aligned}
$$

Assembling the components:

$$
n = (1, 2, 3)
$$

Check orthogonality:

$$
n \cdot v = (1)(1) + (2)(1) + (3)(-1) = 1 + 2 - 3 = 0
$$

$$
n \cdot u = (1)(-1) + (2)(2) + (3)(-1) = -1 + 4 - 3 = 0
$$

- **Step 3: Establish the Cartesian equation of the plane:**
Using normal vector $n = (1, 2, 3)$ and point $P = (0, 2, 1)$:

$$
\begin{aligned}
n \cdot (X - P) &= 0 \\
1(x - 0) + 2(y - 2) + 3(z - 1) &= 0 \\
x + 2y - 4 + 3z - 3 &= 0 \\
x + 2y + 3z - 7 &= 0
\end{aligned}
$$

Equivalently:

$$
x + 2y + 3z = 7
$$

- **Step 4: Check that point $P$ lies in the plane:**
Substitute $P = (0, 2, 1)$ into $x + 2y + 3z - 7 = 0$:

$$
\begin{aligned}
x + 2y + 3z - 7 &= 0 + 2(2) + 3(1) - 7 \\
                &= 0 + 4 + 3 - 7 \\
                &= 7 - 7 \\
                &= 0
\end{aligned}
$$

Point $P$ satisfies the equation.

- **Step 5: Check that the entire line lies in the plane:**
The parametric coordinates of any point on the line are $x(t) = 1 + t$, $y(t) = t$, $z(t) = 2 - t$.
Substitute these into $x + 2y + 3z - 7$:

$$
\begin{aligned}
x(t) + 2y(t) + 3z(t) - 7 &= (1 + t) + 2(t) + 3(2 - t) - 7 \\
                         &= 1 + t + 2t + 6 - 3t - 7 \\
                         &= (1 + 6 - 7) + (1 + 2 - 3)t \\
                         &= 0 + 0t \\
                         &= 0
\end{aligned}
$$

The equation $0 = 0$ holds identically for all $t \in \mathbb{R}$. Thus, every point of the line lies in the plane.

3. **Evaluation:**
- The two non-collinear vectors $v$ (along the line) and $u$ (from the line to $P$) uniquely determine the plane's tilt.
- Their cross product gives the normal vector $n = (1, 2, 3)$.
- The Cartesian plane equation $x + 2y + 3z = 7$ contains both the specified point and every point of the line.

## Final Answer

$$
u = P - P_0 = (-1, 2, -1)
$$

$$
n = v \times u = (1, 2, 3)
$$

$$
\mathrm{Equation\ of\ the\ plane:} \quad x + 2y + 3z - 7 = 0 \quad (\mathrm{or} \quad x + 2y + 3z = 7)
$$

$$
\mathrm{Check\ on\ point\ } P(0, 2, 1): \quad 0 + 2(2) + 3(1) - 7 = 0
$$

$$
\mathrm{Check\ on\ line\ } L(t): \quad (1 + t) + 2(t) + 3(2 - t) - 7 = 0 \quad (\mathrm{for\ all\ } t \in \mathbb{R})
$$
