# Problem 01 Solution

## Problem Statement
Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Direction Vector of a Line: For two distinct points $A = (x_A, y_A)$ and $B = (x_B, y_B)$ in $\mathbb{R}^2$, the direction vector $v$ is obtained by the displacement vector:

$$
v = \overrightarrow{AB} = B - A = (x_B - x_A, y_B - y_A)
$$

- Parametric Equation of a Line: Using base point $A$ and direction vector $v$:

$$
(x, y) = A + t v = (x_A + t v_1, y_A + t v_2), \qquad t \in \mathbb{R}
$$

- Normal Vector in $\mathbb{R}^2$: A normal vector $n = (a, b)$ is perpendicular to the direction vector $v = (v_1, v_2)$, satisfying the orthogonality condition:

$$
n \cdot v = a v_1 + b v_2 = 0
$$

A standard choice is $n = (-v_2, v_1)$ or any non-zero scalar multiple thereof.
- General (Cartesian) Equation:

$$
a x + b y + c = 0
$$

where the constant term $c$ is determined by substituting any point on the line:

$$
c = -(a x_A + b y_A)
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic products stated in full.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given two points in the Euclidean plane $\mathbb{R}^2$:

$$
A = (1, 2), \qquad B = (4, -1)
$$

We will construct the direction vector $v = \overrightarrow{AB}$, formulate the parametric equations of the line, identify an orthogonal normal vector $n$, derive the general Cartesian equation $a x + b y + c = 0$, and verify that both points $A$ and $B$ satisfy the resulting equation.

2. **Intermediate Calculations:**
- **Step 1: Construct the direction vector $v$:**
Subtract coordinates of $A$ from $B$:

$$
\begin{aligned}
v &= B - A \\
  &= (4 - 1, -1 - 2) \\
  &= (3, -3)
\end{aligned}
$$

We can also choose the simplified collinear direction vector by dividing by $3$:

$$
v' = \frac{1}{3} v = (1, -1)
$$

- **Step 2: Formulate the parametric equations:**
Using base point $A = (1, 2)$ and direction vector $v' = (1, -1)$:

$$
\begin{aligned}
(x, y) &= (1, 2) + t(1, -1) \\
       &= (1 + t, 2 - t), \qquad t \in \mathbb{R}
\end{aligned}
$$

Equivalently, written as scalar equations:

$$
\begin{cases}
x = 1 + t, \\
y = 2 - t.
\end{cases}
$$

- **Step 3: Identify a normal vector $n$:**
Let $n = (a, b)$ be a normal vector perpendicular to $v' = (1, -1)$:

$$
\begin{aligned}
n \cdot v' &= a(1) + b(-1) \\
           &= a - b \\
           &= 0
\end{aligned}
$$

Setting $a - b = 0 \implies a = b$. Choosing $a = 1$ yields $b = 1$:

$$
n = (1, 1)
$$

Check orthogonality:

$$
n \cdot v = (1)(3) + (1)(-3) = 3 - 3 = 0
$$

- **Step 4: Derive the general Cartesian form:**
With $n = (1, 1)$, the general form is:

$$
1 \cdot x + 1 \cdot y + c = 0 \implies x + y + c = 0
$$

Substitute point $A = (1, 2)$ to determine $c$:

$$
\begin{aligned}
1 + 2 + c &= 0 \\
3 + c &= 0 \\
c &= -3
\end{aligned}
$$

Thus, the general equation of the line is:

$$
x + y - 3 = 0 \quad (\mathrm{or} \quad x + y = 3)
$$

- **Step 5: Verify that both points satisfy the general equation:**
Substitute point $A = (1, 2)$:

$$
x + y - 3 = 1 + 2 - 3 = 3 - 3 = 0
$$

Substitute point $B = (4, -1)$:

$$
x + y - 3 = 4 + (-1) - 3 = 4 - 4 = 0
$$

Both points satisfy the equation.

3. **Evaluation:**
- The direction vector $v = (3, -3)$ (or simplified $v' = (1, -1)$) describes the orientation of the line along slope $m = -1$.
- The normal vector $n = (1, 1)$ is perpendicular to the line, defining its inclination.
- The parametric form describes the line as a trajectory traced by parameter $t$, while the general Cartesian equation provides the implicit algebraic relation satisfied by all points $(x, y)$ on the line.

## Final Answer

$$
\mathrm{Direction\ vector:} \quad v = (3, -3) \quad (\mathrm{or} \quad v' = (1, -1))
$$

$$
\mathrm{Normal\ vector:} \quad n = (1, 1)
$$

$$
\mathrm{Parametric\ form:} \quad (x, y) = (1, 2) + t(1, -1), \quad t \in \mathbb{R}
$$

$$
\mathrm{General\ form:} \quad x + y - 3 = 0
$$
