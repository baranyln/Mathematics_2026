# Problem 06 Solution

## Problem Statement
Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Normal Vectors to Planes: For planes given in Cartesian form $\Pi_1: a_1 x + b_1 y + c_1 z = d_1$ and $\Pi_2: a_2 x + b_2 y + c_2 z = d_2$, the normal vectors are read directly from the coefficients:

$$
n_1 = (a_1, b_1, c_1), \qquad n_2 = (a_2, b_2, c_2)
$$

- Parallelism Criterion: Two planes are parallel if and only if their normal vectors are proportional (collinear):

$$
\Pi_1 \parallel \Pi_2 \iff n_1 \parallel n_2 \iff n_1 = k n_2 \quad (k \neq 0)
$$

- Angle Between Two Planes (Dihedral Angle): The acute angle $\theta \in [0, \pi/2]$ between two planes is given by the angle between their normal vectors:

$$
\cos \theta = \frac{|n_1 \cdot n_2|}{\|n_1\| \, \|n_2\|} \implies \theta = \arccos\left(\frac{|n_1 \cdot n_2|}{\|n_1\| \, \|n_2\|}\right)
$$

- Geometric Justification: The normal vectors uniquely determine the spatial inclinations of the planes. Any rotation of a plane corresponds to an identical rotation of its normal vector.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given two planes in $\mathbb{R}^3$:

$$
\Pi_1 : x + y + z = 1
$$

$$
\Pi_2 : x - y = 2 \quad (\mathrm{or} \quad x - y + 0z = 2)
$$

Extracting the normal vectors from the linear coefficients:
- Normal to $\Pi_1$: $n_1 = (1, 1, 1)$
- Normal to $\Pi_2$: $n_2 = (1, -1, 0)$

We will test whether $n_1$ and $n_2$ are collinear to determine parallelism, then compute the dot product and norms to find the dihedral angle $\theta$, and explain why the normal vectors suffice.

2. **Intermediate Calculations:**
- **Step 1: Test for parallelism using normal vectors:**
Check whether there exists a scalar $k \in \mathbb{R}$ such that $n_1 = k n_2$:

$$
(1, 1, 1) = k(1, -1, 0) = (k, -k, 0)
$$

Equating the $z$-components:

$$
1 = 0 \cdot k = 0
$$

This is a contradiction ($1 \neq 0$). Furthermore, equating $x$-components gives $k = 1$, while equating $y$-components gives $-k = 1 \implies k = -1 \neq 1$.
Thus, no such scalar $k$ exists, meaning $n_1 \not\parallel n_2$. The planes $\Pi_1$ and $\Pi_2$ are **not parallel**.

- **Step 2: Compute the dot product $n_1 \cdot n_2$:**
Substitute the components of $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 0)$:

$$
\begin{aligned}
n_1 \cdot n_2 &= (1)(1) + (1)(-1) + (1)(0) \\
              &= 1 - 1 + 0 \\
              &= 0
\end{aligned}
$$

- **Step 3: Compute the magnitudes $\|n_1\|$ and $\|n_2\|$:**
For $n_1$:

$$
\begin{aligned}
\|n_1\| &= \sqrt{1^2 + 1^2 + 1^2} \\
        &= \sqrt{1 + 1 + 1} \\
        &= \sqrt{3}
\end{aligned}
$$

For $n_2$:

$$
\begin{aligned}
\|n_2\| &= \sqrt{1^2 + (-1)^2 + 0^2} \\
        &= \sqrt{1 + 1 + 0} \\
        &= \sqrt{2}
\end{aligned}
$$

- **Step 4: Compute the angle $\theta$:**
Substitute the values into the cosine formula:

$$
\begin{aligned}
\cos \theta &= \frac{|n_1 \cdot n_2|}{\|n_1\| \, \|n_2\|} \\
            &= \frac{|0|}{\sqrt{3} \cdot \sqrt{2}} \\
            &= \frac{0}{\sqrt{6}} \\
            &= 0
\end{aligned}
$$

Since $\cos \theta = 0$ for $\theta \in [0, \pi/2]$:

$$
\theta = \frac{\pi}{2} = 90^\circ
$$

The planes are mutually **perpendicular** (orthogonal).

3. **Evaluation & Geometric Justification:**
- **Why normal vectors alone are sufficient:**
The angle between two intersecting planes is defined as the measure of the dihedral angle between their flat surfaces (the angle measured in a plane perpendicular to their line of intersection).
Because each normal vector $n_i$ is rigidly orthogonal ($90^\circ$) to its respective plane $\Pi_i$, rotating a plane in space rotates its normal vector by the exact same angle. Consequently, the angle between the two planes is geometrically identical to the angle between their normal lines.
The absolute value in $|n_1 \cdot n_2|$ ensures that the computed angle corresponds to the standard acute (or right) dihedral angle $\theta \in [0, 90^\circ]$, rather than its obtuse supplementary angle. Translating the planes (changing the constants $d_1, d_2$) moves them in space but does not alter their tilt; only the normals govern their inclination.

## Final Answer

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 0)
$$

$$
n_1 \not\parallel n_2 \implies \Pi_1 \mathrm{\ and\ } \Pi_2 \mathrm{\ are\ not\ parallel}
$$

$$
\cos \theta = \frac{|n_1 \cdot n_2|}{\|n_1\| \, \|n_2\|} = 0 \implies \theta = \frac{\pi}{2} = 90^\circ
$$
