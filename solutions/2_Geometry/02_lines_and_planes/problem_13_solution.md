# Problem 13 Solution

## Problem Statement
Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Closest Point on a Plane (Orthogonal Projection): The point on a plane $\Pi: a x + b y + c z = d$ closest to an external point $P = (x_0, y_0, z_0)$ is the orthogonal projection $Q$ of $P$ onto $\Pi$.
- Normal Line Construction: The line passing through $P$ perpendicular to $\Pi$ has parametric form:

$$
X(t) = P + t n = (x_0 + t a, y_0 + t b, z_0 + t c)
$$

where $n = (a, b, c)$ is the normal vector to the plane.
- Distance Calculation: The shortest distance $d$ from $P$ to the plane equals the Euclidean length of the displacement segment:

$$
d = \|\overrightarrow{PQ}\| = \|Q - P\| = \frac{|a x_0 + b y_0 + c z_0 - d|}{\|n\|}
$$

- Perpendicularity Verification: The displacement vector $\overrightarrow{PQ} = Q - P$ must be collinear with the normal vector $n$ (i.e., $\overrightarrow{PQ} = k n$ for some scalar $k \in \mathbb{R}$).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Geometric Setup & Vector Extraction:**
We are given:
- The external point: $P = (3, 0, 0)$
- The plane $\Pi: x + 2y + 2z = 4$

From the plane equation, the normal vector is:

$$
n = (1, 2, 2)
$$

We will set up the normal line passing through $P$, intersect it with $\Pi$ to find the closest point $Q$, compute the distance $\|\overrightarrow{PQ}\|$, and verify that the segment $\overrightarrow{PQ}$ is perpendicular to $\Pi$.

2. **Intermediate Calculations:**
- **Step 1: Set up the normal line through $P$:**
Using base point $P = (3, 0, 0)$ and direction vector $n = (1, 2, 2)$:

$$
\begin{cases}
x = 3 + t, \\
y = 0 + 2t = 2t, \\
z = 0 + 2t = 2t.
\end{cases}
$$

- **Step 2: Find the parameter $t$ of the closest point $Q$:**
Substitute the parametric coordinates of the normal line into the plane equation $x + 2y + 2z = 4$:

$$
\begin{aligned}
(3 + t) + 2(2t) + 2(2t) &= 4 \\
3 + t + 4t + 4t &= 4 \\
3 + 9t &= 4 \\
9t &= 4 - 3 \\
9t &= 1 \\
t &= \frac{1}{9}
\end{aligned}
$$

- **Step 3: Compute the coordinates of the closest point $Q$:**
Substitute $t = \frac{1}{9}$ into the coordinate equations:

$$
\begin{aligned}
x_Q &= 3 + \frac{1}{9} = \frac{27}{9} + \frac{1}{9} = \frac{28}{9} \\
y_Q &= 2\left(\frac{1}{9}\right) = \frac{2}{9} \\
z_Q &= 2\left(\frac{1}{9}\right) = \frac{2}{9}
\end{aligned}
$$

Thus, the closest point is:

$$
Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)
$$

Check that $Q$ satisfies the plane equation:

$$
x + 2y + 2z = \frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4
$$

- **Step 4: Compute the distance between $P$ and the plane:**
Construct the displacement vector $\overrightarrow{QP} = P - Q$:

$$
\begin{aligned}
\overrightarrow{QP} &= (3, 0, 0) - \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right) \\
                   &= \left(3 - \frac{28}{9}, 0 - \frac{2}{9}, 0 - \frac{2}{9}\right) \\
                   &= \left(\frac{27 - 28}{9}, -\frac{2}{9}, -\frac{2}{9}\right) \\
                   &= \left(-\frac{1}{9}, -\frac{2}{9}, -\frac{2}{9}\right)
\end{aligned}
$$

Compute its Euclidean length:

$$
\begin{aligned}
d &= \|\overrightarrow{QP}\| \\
  &= \sqrt{\left(-\frac{1}{9}\right)^2 + \left(-\frac{2}{9}\right)^2 + \left(-\frac{2}{9}\right)^2} \\
  &= \sqrt{\frac{1}{81} + \frac{4}{81} + \frac{4}{81}} \\
  &= \sqrt{\frac{1 + 4 + 4}{81}} \\
  &= \sqrt{\frac{9}{81}} \\
  &= \sqrt{\frac{1}{9}} \\
  &= \frac{1}{3}
\end{aligned}
$$

Independent verification using the point-to-plane distance formula:

$$
d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|3 - 4|}{\sqrt{1 + 4 + 4}} = \frac{|-1|}{\sqrt{9}} = \frac{1}{3}
$$

Both calculations agree.

- **Step 5: Verify that the segment is perpendicular to the plane:**
Consider the displacement vector $\overrightarrow{PQ} = Q - P$:

$$
\begin{aligned}
\overrightarrow{PQ} &= \left(\frac{28}{9} - 3, \frac{2}{9} - 0, \frac{2}{9} - 0\right) \\
                   &= \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right) \\
                   &= \frac{1}{9}(1, 2, 2) \\
                   &= \frac{1}{9} n
\end{aligned}
$$

Because $\overrightarrow{PQ}$ is a non-zero scalar multiple of the normal vector $n = (1, 2, 2)$ (with scalar factor $k = \frac{1}{9}$), the vector $\overrightarrow{PQ}$ is strictly parallel to $n$. Therefore, the segment joining $P$ and $Q$ is perpendicular to the plane $\Pi$.

3. **Evaluation:**
- Point $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ lies on the plane and is the unique point minimizing the distance function $f(X) = \|X - P\|$ over all $X \in \Pi$.
- The minimum distance is $d = \frac{1}{3}$.
- The connecting segment $PQ$ aligns with the normal line, confirming the shortest-path perpendicularity principle.

## Final Answer

$$
\mathrm{Closest\ point:} \quad Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)
$$

$$
\mathrm{Distance:} \quad d = \frac{1}{3}
$$

$$
\overrightarrow{PQ} = \frac{1}{9}(1, 2, 2) = \frac{1}{9} n \implies \overrightarrow{PQ} \perp \Pi
$$
