# Problem 12 Solution

## Problem Statement
Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Intersection Line of Two Non-Parallel Planes:
  Two planes $\Pi_1: n_1 \cdot X = d_1$ and $\Pi_2: n_2 \cdot X = d_2$ with non-parallel normal vectors intersect along a unique straight line.
- Method 1 (Geometric Cross Product of Normal Vectors):
  Because the line lies in both planes simultaneously, its direction vector $v$ must be orthogonal to both normal vectors $n_1$ and $n_2$:

$$
v = n_1 \times n_2
$$

- Method 2 (Algebraic Solution of the Linear System):
  The line corresponds to the one-parameter solution space of the underdetermined $2 \times 3$ linear system. By performing Gaussian elimination or linear combination, two variables are expressed in terms of a third free parameter variable $t$, yielding:

$$
X(t) = P_0 + t v_{\mathrm{sys}}
$$

- Comparison: The direction vectors obtained by both methods must be collinear (proportional non-zero scalar multiples of each other).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given two planes in $\mathbb{R}^3$:

$$
\Pi_1 : x + y + z = 3
$$

$$
\Pi_2 : x - y + z = 1
$$

Their respective normal vectors are:

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 1)
$$

We will find the direction vector of the intersection line using both the cross product of the normal vectors and the algebraic reduction of the system, compare the two vectors, find a particular base point, and write out the parametric equation of the line.

2. **Intermediate Calculations:**
- **Step 1: Method 1 — Direction vector via cross product of normals:**
Evaluate $v = n_1 \times n_2$ for $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 1)$:

$$
\begin{aligned}
v_1 &= (n_1)_2 (n_2)_3 - (n_1)_3 (n_2)_2 = (1)(1) - (1)(-1) = 1 - (-1) = 1 + 1 = 2 \\
v_2 &= (n_1)_3 (n_2)_1 - (n_1)_1 (n_2)_3 = (1)(1) - (1)(1) = 1 - 1 = 0 \\
v_3 &= (n_1)_1 (n_2)_2 - (n_1)_2 (n_2)_1 = (1)(-1) - (1)(1) = -1 - 1 = -2
\end{aligned}
$$

Assembling the components:

$$
v = (2, 0, -2)
$$

We can scale $v$ by $\frac{1}{2}$ to obtain the simplified direction vector:

$$
v' = (1, 0, -1)
$$

Check orthogonality against both normals:

$$
v \cdot n_1 = (2)(1) + (0)(1) + (-2)(1) = 2 + 0 - 2 = 0
$$

$$
v \cdot n_2 = (2)(1) + (0)(-1) + (-2)(1) = 2 + 0 - 2 = 0
$$

- **Step 2: Method 2 — Direction vector and parametric form via system of equations:**
Consider the linear system:

$$
\begin{cases}
x + y + z = 3, \\
x - y + z = 1.
\end{cases}
$$

Add the two equations to eliminate $y$:

$$
\begin{aligned}
(x + y + z) + (x - y + z) &= 3 + 1 \\
2x + 2z &= 4 \\
x + z &= 2 \\
x &= 2 - z
\end{aligned}
$$

Subtract the second equation from the first equation to eliminate $x$ and $z$:

$$
\begin{aligned}
(x + y + z) - (x - y + z) &= 3 - 1 \\
2y &= 2 \\
y &= 1
\end{aligned}
$$

Choose $z$ as the free parameter: let $z = t$, where $t \in \mathbb{R}$.
Then:

$$
\begin{cases}
x = 2 - t, \\
y = 1, \\
z = t.
\end{cases}
$$

Decompose this coordinate solution into base point and parameter vector:

$$
\begin{aligned}
\begin{pmatrix} x \\ y \\ z \end{pmatrix} &= \begin{pmatrix} 2 - t \\ 1 \\ t \end{pmatrix} \\
&= \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix} + t \begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix}
\end{aligned}
$$

Thus, the direction vector extracted directly from the system solution is:

$$
v_{\mathrm{sys}} = (-1, 0, 1)
$$

with base point $P_0 = (2, 1, 0)$.

- **Step 3: Compare the direction vectors from both methods:**
Comparing the vector from Method 1 ($v = (2, 0, -2)$) with the vector from Method 2 ($v_{\mathrm{sys}} = (-1, 0, 1)$):

$$
v = \begin{pmatrix} 2 \\ 0 \\ -2 \end{pmatrix} = -2 \begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix} = -2 v_{\mathrm{sys}}
$$

The two direction vectors are exact scalar multiples of each other with proportionality factor $-2$. They point along the exact same line in opposite orientations, which confirms that both methods identify the same geometric direction.

3. **Evaluation:**
- Substituting the base point $P_0 = (2, 1, 0)$ into both plane equations:
  - $\Pi_1: 2 + 1 + 0 = 3$ (verified)
  - $\Pi_2: 2 - 1 + 0 = 1$ (verified)
- Any point on the line $(x, y, z) = (2 - t, 1, t)$ satisfies both planes identically for every $t \in \mathbb{R}$.

## Final Answer

$$
\mathrm{Method\ 1\ (Cross\ Product):} \quad v = n_1 \times n_2 = (2, 0, -2) \quad (\mathrm{or} \quad v' = (1, 0, -1))
$$

$$
\mathrm{Method\ 2\ (Linear\ System):} \quad v_{\mathrm{sys}} = (-1, 0, 1)
$$

$$
\mathrm{Comparison:} \quad v = -2 v_{\mathrm{sys}} \quad (\mathrm{collinear\ direction\ vectors})
$$

$$
\mathrm{Parametric\ equation\ of\ the\ line:} \quad (x, y, z) = (2, 1, 0) + t(-1, 0, 1), \quad t \in \mathbb{R}
$$
