# Problem 14 Solution

## Problem Statement
From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Relative Position of a Line $L: P + t v$ and a Plane $\Pi: n \cdot X = d$:
  - Normal Vector of Coordinate Plane $z = 0$: The $xy$-plane has Cartesian equation $0x + 0y + 1z = 0$, so its normal vector is:

$$
n = (0, 0, 1)
$$

  - Orthogonality / Parallelism Criterion:
    - If $v \cdot n \neq 0$, the line is not parallel to the plane and intersects it at **exactly one point**.
    - If $v \cdot n = 0$, the direction vector is orthogonal to the normal vector, meaning the line is **parallel to the plane**.
  - Direct Geometric Inspection for Coordinate Planes: For the horizontal plane $z = 0$, any vector with a zero $z$-component ($v_z = 0$) has no vertical displacement and therefore lies parallel to the $xy$-plane.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- Common base point: $P = (0, 0, 1)$
- Direction vector for line $L_1$: $v_1 = (2, 1, -1)$
- Direction vector for line $L_2$: $v_2 = (2, 1, 0)$
- Target plane $\Pi: z = 0$ with normal vector $n = (0, 0, 1)$

We will analyze the position of each line relative to $\Pi$, compute the unique intersection point for $L_1$, and explain how the parallelism of $L_2$ can be immediately recognized without solving an algebraic equation.

2. **Intermediate Calculations:**
- **Step 1: Parametric formulation of both lines:**
For line $L_1$:

$$
(x, y, z) = (0, 0, 1) + t(2, 1, -1) \implies \begin{cases} x = 2t, \\ y = t, \\ z = 1 - t. \end{cases}
$$

For line $L_2$:

$$
(x, y, z) = (0, 0, 1) + s(2, 1, 0) \implies \begin{cases} x = 2s, \\ y = s, \\ z = 1. \end{cases}
$$

- **Step 2: Position analysis of line $L_1$:**
Compute the dot product between $v_1 = (2, 1, -1)$ and the plane normal $n = (0, 0, 1)$:

$$
\begin{aligned}
v_1 \cdot n &= (2)(0) + (1)(0) + (-1)(1) \\
            &= 0 + 0 - 1 \\
            &= -1
\end{aligned}
$$

Since $v_1 \cdot n = -1 \neq 0$, the line $L_1$ is not parallel to $\Pi$ and **intersects the plane $\Pi$ in a unique point**.

- **Step 3: Find the intersection point of $L_1$ and $\Pi$:**
Substitute the $z$-coordinate of $L_1$ into the plane equation $z = 0$:

$$
1 - t = 0 \implies t = 1
$$

Substitute $t = 1$ into the coordinate equations of $L_1$:

$$
\begin{aligned}
x &= 2(1) = 2 \\
y &= 1 \\
z &= 1 - 1 = 0
\end{aligned}
$$

Thus, the intersection point is:

$$
I_1 = (2, 1, 0)
$$

Check that $I_1 \in \Pi$: its $z$-coordinate is $0$.
Check that $I_1 \in L_1$: $(0, 0, 1) + 1(2, 1, -1) = (2, 1, 0)$.

- **Step 4: Position analysis of line $L_2$:**
Compute the dot product between $v_2 = (2, 1, 0)$ and $n = (0, 0, 1)$:

$$
\begin{aligned}
v_2 \cdot n &= (2)(0) + (1)(0) + (0)(1) \\
            &= 0 + 0 + 0 \\
            &= 0
\end{aligned}
$$

Because $v_2 \cdot n = 0$, the line $L_2$ is **parallel to the plane $\Pi$**.
Check whether the base point $P = (0, 0, 1)$ lies in $\Pi$:
At point $P$, $z = 1 \neq 0$, so $P \notin \Pi$.
Therefore, $L_2$ is **strictly parallel** to $\Pi$ with no points in common ($L_2 \cap \Pi = \emptyset$).

3. **Evaluation & Geometric Recognition Without Solving Equations:**
- **How to recognize parallelism of $L_2$ without solving equations:**
1. The plane $z = 0$ is the $xy$-coordinate plane. Any point lying on this plane has a $z$-coordinate of zero.
2. A vector is parallel to the $xy$-plane if and only if its vertical rate of change is zero—meaning its third component ($z$-component) must be zero.
3. Looking at $v_2 = (2, 1, 0)$, its $z$-component is immediately seen to be $0$. This means as parameter $s$ varies, there is zero change in the vertical position of the line:

$$
z(s) = z_P + s(v_2)_z = 1 + s(0) = 1 \quad (\mathrm{constant})
$$

4. Because the initial point $P$ has $z = 1$, the entire line $L_2$ is trapped in the parallel plane $z = 1$. Since $z = 1$ and $z = 0$ never meet, line $L_2$ cannot intersect the plane $z = 0$.
The zero $z$-component in $v_2$ alongside $z_P \neq 0$ is sufficient to conclude strict parallelism at a glance.

## Final Answer

$$
L_1 \mathrm{\ intersects\ } \Pi \mathrm{\ at\ point:} \quad I_1 = (2, 1, 0) \quad (\mathrm{for\ parameter\ } t = 1)
$$

$$
v_2 \cdot n = 0 \quad \mathrm{and} \quad z_P = 1 \neq 0 \implies L_2 \parallel \Pi \quad (L_2 \cap \Pi = \emptyset)
$$

Line $L_2$ is strictly parallel to the plane $z = 0$ because its direction vector has a zero $z$-component, $(v_2)_z = 0$, while its base point has $z = 1 \neq 0$.
