# Problem 15 Solution

## Problem Statement
Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Algebraic Derivation of the Line–Plane Intersection:
  Given a line $L: x(t) = p + t v$ and a plane $\Pi: n \cdot x = d$, substitute the parametric line into the plane equation:

$$
n \cdot (p + t v) = d
$$

  By linearity of the dot product:

$$
(n \cdot p) + t(n \cdot v) = d \iff t(n \cdot v) = d - n \cdot p
$$

- Classification Criterion via the Linear Equation $A t = B$:
  Setting $A = n \cdot v$ and $B = d - n \cdot p$:
  1. **Case 1 (Unique Intersection Point):**
     $$A \neq 0 \iff n \cdot v \neq 0$$
     The line is not perpendicular to the normal; it pierces the plane at a single point with parameter $t = \frac{d - n \cdot p}{n \cdot v}$.
  2. **Case 2 (Strictly Parallel, No Common Points):**
     $$A = 0 \quad \mathrm{and} \quad B \neq 0 \iff n \cdot v = 0 \quad \mathrm{and} \quad n \cdot p \neq d$$
     The line direction is parallel to the plane, but the reference point $p$ does not lie on the plane. The equation becomes $0 \cdot t = B \neq 0$, which has **no solution** ($L \cap \Pi = \emptyset$).
  3. **Case 3 (Line Contained Entirely in the Plane):**
     $$A = 0 \quad \mathrm{and} \quad B = 0 \iff n \cdot v = 0 \quad \mathrm{and} \quad n \cdot p = d$$
     The line direction is parallel to the plane, and the reference point $p$ lies on the plane. The equation becomes $0 \cdot t = 0$, which holds for **all** $t \in \mathbb{R}$ ($L \subset \Pi$).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & General Criterion Formulation:**
Let $L$ be a line in $\mathbb{R}^3$ given in vector form by $x(t) = p + t v$, where $p$ is a base point and $v \neq \mathbf{0}$ is the direction vector.
Let $\Pi$ be a plane in $\mathbb{R}^3$ given by the Cartesian scalar equation $n \cdot x = d$, where $n \neq \mathbf{0}$ is the normal vector and $d$ is a scalar constant.

Substituting $x(t)$ into the plane equation produces:

$$
\begin{aligned}
n \cdot (p + t v) &= d \\
n \cdot p + n \cdot (t v) &= d \\
n \cdot p + t(n \cdot v) &= d \\
t(n \cdot v) &= d - n \cdot p
\end{aligned}
$$

This is a single linear scalar equation in the parameter unknown $t$:

$$
A t = B, \qquad A = n \cdot v, \quad B = d - n \cdot p
$$

The solvability of this linear equation governs the three distinct geometric configurations.

2. **Analysis and Numerical Examples for Each Case:**

### Case 1: One Unique Intersection Point ($n \cdot v \neq 0$)
- **Condition:**
$$n \cdot v \neq 0$$
The direction vector $v$ has a non-zero projection onto the normal vector $n$. The parameter is uniquely determined:

$$
t = \frac{d - n \cdot p}{n \cdot v}
$$

The intersection point is uniquely:

$$
I = p + \left(\frac{d - n \cdot p}{n \cdot v}\right) v
$$

- **Numerical Example:**
Let the plane be $\Pi: x + y + z = 3$, so $n = (1, 1, 1)$ and $d = 3$.
Let the line be $L: (x, y, z) = (0, 0, 0) + t(1, 0, 0)$, so $p = (0, 0, 0)$ and $v = (1, 0, 0)$.

Evaluate $n \cdot v$ and $n \cdot p$:

$$
n \cdot v = (1, 1, 1) \cdot (1, 0, 0) = (1)(1) + (1)(0) + (1)(0) = 1 \neq 0
$$

$$
n \cdot p = (1, 1, 1) \cdot (0, 0, 0) = 0
$$

Substitute into $t(n \cdot v) = d - n \cdot p$:

$$
t(1) = 3 - 0 \implies t = 3
$$

The intersection point is:

$$
I = (0, 0, 0) + 3(1, 0, 0) = (3, 0, 0)
$$

Check in the plane equation:

$$
3 + 0 + 0 = 3
$$

---

### Case 2: Strictly Parallel with No Common Points ($n \cdot v = 0$ and $n \cdot p \neq d$)
- **Condition:**
$$n \cdot v = 0 \quad \mathrm{and} \quad n \cdot p \neq d$$
The direction vector $v$ is orthogonal to the normal vector $n$ ($v \perp n$), so the line is parallel to the plane. However, the base point $p$ does not satisfy the plane equation ($p \notin \Pi$). The equation becomes:

$$
0 \cdot t = d - n \cdot p \neq 0
$$

This equation has no solution for $t$, meaning:

$$
L \cap \Pi = \emptyset
$$

- **Numerical Example:**
Let the plane be $\Pi: x + y + z = 3$, so $n = (1, 1, 1)$ and $d = 3$.
Let the line be $L: (x, y, z) = (0, 0, 1) + t(1, -1, 0)$, so $p = (0, 0, 1)$ and $v = (1, -1, 0)$.

Evaluate $n \cdot v$ and $n \cdot p$:

$$
n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0
$$

$$
n \cdot p = (1, 1, 1) \cdot (0, 0, 1) = (1)(0) + (1)(0) + (1)(1) = 1
$$

Substitute into $t(n \cdot v) = d - n \cdot p$:

$$
t(0) = 3 - 1 \implies 0 \cdot t = 2
$$

Since $0 \neq 2$, no value of $t \in \mathbb{R}$ satisfies this equation. The line is strictly parallel to the plane and never intersects it.

---

### Case 3: Line Contained Entirely in the Plane ($n \cdot v = 0$ and $n \cdot p = d$)
- **Condition:**
$$n \cdot v = 0 \quad \mathrm{and} \quad n \cdot p = d$$
The direction vector $v$ is orthogonal to the normal vector $n$ ($v \perp n$), and the base point $p$ lies on the plane ($p \in \Pi$). The equation becomes:

$$
0 \cdot t = 0
$$

This identity is satisfied for every scalar $t \in \mathbb{R}$. Consequently, every point of the line lies inside the plane:

$$
L \subset \Pi
$$

- **Numerical Example:**
Let the plane be $\Pi: x + y + z = 3$, so $n = (1, 1, 1)$ and $d = 3$.
Let the line be $L: (x, y, z) = (1, 1, 1) + t(1, -1, 0)$, so $p = (1, 1, 1)$ and $v = (1, -1, 0)$.

Evaluate $n \cdot v$ and $n \cdot p$:

$$
n \cdot v = (1, 1, 1) \cdot (1, -1, 0) = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0
$$

$$
n \cdot p = (1, 1, 1) \cdot (1, 1, 1) = (1)(1) + (1)(1) + (1)(1) = 1 + 1 + 1 = 3 = d
$$

Substitute into $t(n \cdot v) = d - n \cdot p$:

$$
t(0) = 3 - 3 \implies 0 \cdot t = 0
$$

The identity $0 = 0$ holds for all $t \in \mathbb{R}$. For any $t$, the coordinates are $(1 + t, 1 - t, 1)$:

$$
(1 + t) + (1 - t) + 1 = 1 + t + 1 - t + 1 = 3
$$

Every point of the line lies in the plane $\Pi$.

3. **Evaluation:**
- The dot product $n \cdot v$ determines the geometric orientation: whether the line pierces the plane ($n \cdot v \neq 0$) or runs parallel to it ($n \cdot v = 0$).
- When $n \cdot v = 0$, evaluating $n \cdot p$ determines whether the line is embedded in the plane ($n \cdot p = d$) or displaced away from it ($n \cdot p \neq d$).

## Final Answer

$$
\begin{array}{llll}
\mathbf{Case\ 1:} & n \cdot v \neq 0 & \implies \mathrm{One\ unique\ intersection\ point:} & I = p + \left(\frac{d - n \cdot p}{n \cdot v}\right) v \\
\mathbf{Case\ 2:} & n \cdot v = 0, \; n \cdot p \neq d & \implies \mathrm{Strictly\ parallel\ (no\ common\ points):} & L \cap \Pi = \emptyset \\
\mathbf{Case\ 3:} & n \cdot v = 0, \; n \cdot p = d & \implies \mathrm{Contained\ entirely\ in\ plane:} & L \subset \Pi
\end{array}
$$
