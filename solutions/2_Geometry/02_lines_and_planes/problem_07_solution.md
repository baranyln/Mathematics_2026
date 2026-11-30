# Problem 07 Solution

## Problem Statement
For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Relative Position of a Line and a Plane: For a line $L: P_0 + t v$ and a plane $\Pi: n \cdot X = d$:
  1. **Role of the Dot Product $v \cdot n$:** The normal vector $n$ is perpendicular to $\Pi$.
     - If $v \cdot n \neq 0$, the direction vector $v$ is not perpendicular to $n$, meaning $L$ is not parallel to $\Pi$. The line intersects the plane at **exactly one unique point**.
     - If $v \cdot n = 0$, the direction vector $v$ is perpendicular to $n$, meaning the line is **parallel to the plane** ($L \parallel \Pi$).
  2. **Distinguishing Parallel from Contained:** When $v \cdot n = 0$, test any reference point on the line (such as $P_0$):
     - If $P_0 \in \Pi$ (i.e., $n \cdot P_0 = d$), then the line lies **entirely within the plane** ($L \subset \Pi$).
     - If $P_0 \notin \Pi$ (i.e., $n \cdot P_0 \neq d$), the line is **strictly parallel** with no common points ($L \cap \Pi = \emptyset$).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- The line $L$ in parametric form:

$$
(x, y, z) = (1, 1, 0) + t(1, -1, 0)
$$

  with base point $P_0 = (1, 1, 0)$ and direction vector $v = (1, -1, 0)$.
- The plane $\Pi$ in Cartesian form:

$$
x + y + z = 2
$$

  with normal vector $n = (1, 1, 1)$ and constant $d = 2$.

We will compute the scalar dot product $v \cdot n$, analyze the parallelism condition, substitute the parametric coordinates into the plane equation, and classify the geometric relationship.

2. **Intermediate Calculations:**
- **Step 1: Compute the dot product $v \cdot n$:**
Evaluate the inner product between direction vector $v = (1, -1, 0)$ and normal vector $n = (1, 1, 1)$:

$$
\begin{aligned}
v \cdot n &= (1, -1, 0) \cdot (1, 1, 1) \\
          &= (1)(1) + (-1)(1) + (0)(1) \\
          &= 1 - 1 + 0 \\
          &= 0
\end{aligned}
$$

Because $v \cdot n = 0$, the direction vector of the line is orthogonal to the normal vector of the plane. Consequently, the line $L$ is **parallel** to the plane $\Pi$.

- **Step 2: Test whether base point $P_0$ lies in the plane:**
Check whether $P_0 = (1, 1, 0)$ satisfies the plane equation $x + y + z = 2$:

$$
\begin{aligned}
x + y + z &= 1 + 1 + 0 \\
          &= 2
\end{aligned}
$$

Since $2 = 2$, the base point $P_0 = (1, 1, 0)$ lies in the plane $\Pi$.

- **Step 3: Algebraic verification for an arbitrary point on $L$:**
Substitute the parametric coordinates $x(t) = 1 + t$, $y(t) = 1 - t$, $z(t) = 0$ into the plane equation:

$$
\begin{aligned}
x(t) + y(t) + z(t) &= (1 + t) + (1 - t) + 0 \\
                   &= 1 + t + 1 - t \\
                   &= 2
\end{aligned}
$$

The equation $2 = 2$ holds identically for every parameter value $t \in \mathbb{R}$. Every point on the line $L$ satisfies the equation of the plane $\Pi$.

3. **Evaluation & Explanation of the Role of $v \cdot n$:**
- **The Role of the Dot Product $v \cdot n$:**
The normal vector $n$ specifies the unique direction perpendicular to the plane.
1. The quantity $v \cdot n$ measures how much the line's direction $v$ penetrates through the plane. When $v \cdot n \neq 0$, the line approaches the plane at an angle and must pierce through it at exactly one point.
2. When $v \cdot n = 0$, the vector $v$ has zero projection along the normal direction $n$. This means moving along vector $v$ produces zero change in distance relative to the plane; the line maintains a constant distance from the plane.
3. Once $v \cdot n = 0$ confirms parallelism, testing a single point (such as $P_0$) determines whether that constant distance is zero (the line is entirely contained in the plane) or non-zero (the line never meets the plane).
- Since $v \cdot n = 0$ and $P_0 \in \Pi$, the line $L$ lies entirely in the plane $\Pi$.

## Final Answer

$$
v \cdot n = (1)(1) + (-1)(1) + (0)(1) = 0 \implies L \parallel \Pi
$$

$$
P_0(1, 1, 0) \in \Pi \implies L \subset \Pi
$$

The line $L$ **lies entirely in the plane** $\Pi$.
