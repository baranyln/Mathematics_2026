# Problem 05 Solution

## Problem Statement
Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Relative Position of Two Lines in Space: For two lines $L_1: P_1 + t v_1$ and $L_2: P_2 + s v_2$ in $\mathbb{R}^3$:
  1. **Parallelism Test:** Two lines are parallel if their direction vectors are proportional, i.e., $v_1 = k v_2$ for some non-zero scalar $k \in \mathbb{R}$. If parallel, they are either identical (coincident) or strictly parallel (no intersection).
  2. **Non-Parallel Case (Intersection vs. Skew):** If $v_1$ and $v_2$ are not proportional, the lines either intersect at a unique point or are skew (non-intersecting and non-parallel).
  3. **System of Equations for Intersection:** Equating coordinates $(x, y, z)$ from $L_1$ and $L_2$ yields a system of three linear equations in the two parameter unknowns $t$ and $s$:

$$
\begin{cases}
x_1 + t v_{1,1} = x_2 + s v_{2,1}, \\
y_1 + t v_{1,2} = y_2 + s v_{2,2}, \\
z_1 + t v_{1,3} = z_2 + s v_{2,3}.
\end{cases}
$$

If the system has a consistent solution $(t, s)$, the lines intersect at that point. If the system is inconsistent, the lines are **skew**.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all algebraic steps shown in full.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given two lines in $\mathbb{R}^3$:

$$
L_1 : (x, y, z) = (1, 1, 0) + t(1, 2, 1)
$$

$$
L_2 : (x, y, z) = (2, 0, 1) + s(0, 1, -1)
$$

From these equations:
- $L_1$ has base point $P_1 = (1, 1, 0)$ and direction vector $v_1 = (1, 2, 1)$.
- $L_2$ has base point $P_2 = (2, 0, 1)$ and direction vector $v_2 = (0, 1, -1)$.

We will first test whether $v_1$ and $v_2$ are parallel. Then we will set up the linear system for intersection and test for consistency to classify the relative position.

2. **Intermediate Calculations:**
- **Step 1: Test for parallelism of direction vectors:**
Check whether there exists a scalar $k \in \mathbb{R}$ such that $v_1 = k v_2$:

$$
(1, 2, 1) = k(0, 1, -1) = (0, k, -k)
$$

Looking at the first coordinate:

$$
1 = 0 \cdot k = 0
$$

This is a contradiction ($1 \neq 0$). Thus, no such scalar $k$ exists, meaning $v_1$ and $v_2$ are **not parallel**. Therefore, the lines $L_1$ and $L_2$ are neither identical nor parallel; they are either **intersecting** or **skew**.

- **Step 2: Set up the system of equations for intersection:**
Equate the coordinates of $L_1$ and $L_2$:

$$
\begin{cases}
1 + t = 2 + 0 \cdot s, \\
1 + 2t = 0 + 1 \cdot s, \\
0 + t = 1 + (-1) \cdot s.
\end{cases}
$$

Simplifying:

$$
\begin{cases}
1 + t = 2, \\
1 + 2t = s, \\
t = 1 - s.
\end{cases}
$$

- **Step 3: Solve the first two equations:**
From the first equation:

$$
1 + t = 2 \implies t = 2 - 1 = 1
$$

Substitute $t = 1$ into the second equation to solve for $s$:

$$
s = 1 + 2(1) = 1 + 2 = 3
$$

- **Step 4: Test consistency in the third equation:**
Substitute $t = 1$ and $s = 3$ into the third equation $t = 1 - s$:

$$
\mathrm{Left\ side:} \quad t = 1
$$

$$
\mathrm{Right\ side:} \quad 1 - s = 1 - 3 = -2
$$

Comparing the two sides:

$$
1 \neq -2
$$

The third equation is not satisfied. The linear system is inconsistent and has no solution.

3. **Evaluation & Classification:**
- The direction vectors $v_1 = (1, 2, 1)$ and $v_2 = (0, 1, -1)$ are linearly independent, so the lines do not point in parallel directions.
- The system of equations for a common point has no solution, so the lines do not intersect ($L_1 \cap L_2 = \emptyset$).
- In three dimensions, two lines that are neither parallel nor intersecting are **skew lines** (they lie in different parallel planes).

## Final Answer

$$
v_1 = (1, 2, 1) \not\parallel v_2 = (0, 1, -1) \quad (\mathrm{not\ parallel})
$$

$$
L_1 \cap L_2 = \emptyset \quad (\mathrm{no\ common\ point})
$$

The lines $L_1$ and $L_2$ are **skew lines**.
