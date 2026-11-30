# Problem 13 Solution

## Problem Statement
Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Intersection of a Sphere and a Plane:
  For a sphere of radius $R$ centered at the origin, $x^2 + y^2 + z^2 = R^2$, and a horizontal plane $z = c$:
  1. Substitute the plane constraint $z = c$ into the sphere equation:

$$
x^2 + y^2 + c^2 = R^2 \implies x^2 + y^2 = R^2 - c^2
$$

  2. The intersection curve is specified in space $\mathbb{R}^3$ by the simultaneous system:

$$
\begin{cases}
x^2 + y^2 = R^2 - c^2, \\
z = c.
\end{cases}
$$

  3. **Classification by Height $|c|$:**
     - If $|c| < R$: The difference $R^2 - c^2 > 0$ is positive, defining a circle of radius $r(c) = \sqrt{R^2 - c^2}$ centered at $(0, 0, c)$.
     - If $|c| = R$: $R^2 - c^2 = 0$, defining a single tangent point $(0, 0, \pm R)$.
     - If $|c| > R$: $R^2 - c^2 < 0$, meaning no real points exist (empty intersection).
  4. **Right-Triangle Geometry:** The radius satisfies the Pythagorean relation $r^2 + d^2 = R^2$, where $d = |c|$ is the distance from the center to the slicing plane.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given:
- The sphere: $x^2 + y^2 + z^2 = 25$ with center at the origin $(0, 0, 0)$ and radius $R = \sqrt{25} = 5$.
- The slicing plane: $z = 3$.

We will substitute $z = 3$ to find the explicit equation and radius of the intersection circle, verify the result geometrically via the Pythagorean theorem, and classify all possible intersection regimes for arbitrary horizontal planes $z = c$ as parameter $c$ varies over $\mathbb{R}$.

2. **Intermediate Calculations:**
- **Step 1: Compute the intersection with $z = 3$:**
Substitute $z = 3$ into the sphere equation:

$$
\begin{aligned}
x^2 + y^2 + 3^2 &= 25 \\
x^2 + y^2 + 9 &= 25 \\
x^2 + y^2 &= 25 - 9 \\
x^2 + y^2 &= 16
\end{aligned}
$$

In three-dimensional space $\mathbb{R}^3$, the intersection curve is described by:

$$
\begin{cases}
x^2 + y^2 = 16, \\
z = 3.
\end{cases}
$$

- **Step 2: Determine the radius of the intersection curve:**
Since $16 = 4^2$, the intersection curve is a **circle** lying in the horizontal plane $z = 3$, centered at the point $(0, 0, 3)$ with radius:

$$
r = \sqrt{16} = 4
$$

- **Step 3: Geometric verification via the Pythagorean theorem:**
The distance from the center of the sphere $(0, 0, 0)$ to the plane $z = 3$ is:

$$
d = |3 - 0| = 3
$$

Since the radius of the sphere is $R = 5$, the radius of the section circle $r$ forms the leg of a right-angled triangle with hypotenuse $R$ and other leg $d$:

$$
r = \sqrt{R^2 - d^2} = \sqrt{5^2 - 3^2} = \sqrt{25 - 9} = \sqrt{16} = 4
$$

The algebraic and geometric methods yield the exact same value.

- **Step 4: Analyze the general case $z = c$ depending on $c$:**
Substitute $z = c$ into the sphere equation:

$$
x^2 + y^2 = 25 - c^2
$$

We distinguish three cases depending on the value of $|c|$:

1. **Case 1: $|c| < 5$ (i.e., $-5 < c < 5$):**
Here $25 - c^2 > 0$.
The intersection is a **circle** lying in the plane $z = c$, centered at $(0, 0, c)$ with radius:

$$
r(c) = \sqrt{25 - c^2}
$$

- At $c = 0$ (the equatorial plane), the radius reaches its maximum: $r(0) = \sqrt{25} = 5 = R$ (a great circle).
- As $|c|$ increases from $0$ towards $5$, the radius shrinks continuously.

2. **Case 2: $|c| = 5$ (i.e., $c = 5$ or $c = -5$):**
Here $25 - (\pm 5)^2 = 25 - 25 = 0$.
The equation becomes:

$$
x^2 + y^2 = 0 \implies x = 0, \quad y = 0
$$

The intersection consists of a **single point**:
- For $c = 5$: the North Pole $(0, 0, 5)$.
- For $c = -5$: the South Pole $(0, 0, -5)$.
In these two cases, the horizontal plane is **tangent** to the sphere.

3. **Case 3: $|c| > 5$ (i.e., $c > 5$ or $c < -5$):**
Here $25 - c^2 < 0$.
The equation $x^2 + y^2 = 25 - c^2 < 0$ has no real solutions because $x^2 + y^2 \ge 0$ for all real $x, y$.
Thus, the intersection is the **empty set** ($\emptyset$). The plane passes completely outside the sphere with no points in common.

3. **Evaluation:**
- The slice at $z = 3$ produces a circle of radius $r = 4$ at height $z = 3$.
- The general parameter study completely characterizes the spherical cross-sections: non-empty circular discs for $|c| < 5$, tangent points at $|c| = 5$, and empty intersections for $|c| > 5$.

## Final Answer

$$
\mathrm{Intersection\ curve\ for\ } z = 3: \quad \begin{cases} x^2 + y^2 = 16, \\ z = 3 \end{cases} \quad (\mathrm{circle\ of\ radius\ } r = 4)
$$

$$
\mathrm{Classification\ for\ } z = c: \quad \begin{cases} |c| < 5: & \mathrm{Circle\ of\ radius\ } r(c) = \sqrt{25 - c^2} \mathrm{\ centered\ at\ } (0, 0, c) \\ |c| = 5: & \mathrm{Single\ point\ (tangency):} \quad (0, 0, 5) \mathrm{\ or\ } (0, 0, -5) \\ |c| > 5: & \mathrm{Empty\ set\ } \emptyset \quad (\mathrm{plane\ does\ not\ meet\ the\ sphere}) \end{cases}
$$
