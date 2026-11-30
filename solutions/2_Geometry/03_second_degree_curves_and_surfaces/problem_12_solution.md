# Problem 12 Solution

## Problem Statement
A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Reconstructing a Surface from Cross-Sectional Geometry:
  1. **Rotational Symmetry around $Oz$:** If horizontal cross-sections at constant heights $z = c$ are circles centered on the $z$-axis, the equation depends on $x$ and $y$ exclusively through the radial combination $x^2 + y^2 = r^2$. Thus, the surface has the functional form:

$$
x^2 + y^2 = R(z)^2 \quad (\mathrm{or} \quad z = f(x^2 + y^2))
$$

  2. **Single Point at $z = 0$:** $R(0) = 0 \implies (0, 0, 0)$ is the unique intersection point at the origin.
  3. **Strictly Increasing Radius for $z > 0$:** $R(z)$ must be a strictly increasing function of $z$ for all $z > 0$.
  4. **Parabolic Vertical Sections:** Any vertical plane passing through the $z$-axis (such as the $xz$-plane $y = 0$ or the $yz$-plane $x = 0$) must produce a parabola with its symmetry axis along $Oz$:

$$
z = k x^2 \quad (k > 0)
$$

- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps justified explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We reverse the usual analysis: given three geometric properties of an unknown surface in $\mathbb{R}^3$, we mathematically deduce its algebraic equation. We combine the rotational symmetry condition with the parabolic vertical profile constraint to construct the simplest canonical formula and systematically verify all three requirements.

2. **Intermediate Calculations & Derivation:**
- **Step 1: Exploit the circular cross-sections (Rotational Symmetry):**
The second property states that for any constant $z = c > 0$, the cross-section is a circle centered on the $Oz$ axis:

$$
x^2 + y^2 = R(c)^2
$$

where $R(c) > 0$ is the radius of the circle at height $c$.
Because the cross-section in every horizontal plane is a circle centered at $(0, 0, c)$, the equation must have rotational symmetry about the $z$-axis. Therefore, $x$ and $y$ must enter the equation only via the radial square term:

$$
r^2 = x^2 + y^2
$$

This implies the surface equation can be expressed as:

$$
z = g(r^2) = g(x^2 + y^2) \quad \mathrm{or} \quad x^2 + y^2 = h(z)
$$

- **Step 2: Exploit the parabolic vertical cross-sections:**
The third property requires that any vertical cross-section through the $Oz$ axis is a parabola.
Consider the vertical coordinate plane $y = 0$ (the $xz$-plane, which contains the $Oz$ axis):
Setting $y = 0$ reduces the surface equation to:

$$
x^2 + 0^2 = h(z) \implies x^2 = h(z)
$$

For this curve in the $xz$-plane to be a parabola with axis of symmetry along $Oz$ and vertex at the origin, the relationship between $z$ and $x$ must be quadratic in $x$ and linear in $z$:

$$
z = k x^2 \quad (k > 0) \iff x^2 = \frac{1}{k} z
$$

Choosing the simplest normalization constant $k = 1$:

$$
z = x^2 \quad (\mathrm{for\ } y = 0)
$$

- **Step 3: Combine radial symmetry with the parabolic profile:**
Since $x^2 = r^2$ when $y = 0$, replacing $x^2$ with the full rotational expression $r^2 = x^2 + y^2$ yields the proposed surface equation:

$$
z = x^2 + y^2
$$

- **Step 4: Verify all three required properties:**
1. **Property 1 — Cross-section at $z = 0$ is a single point:**
Substitute $z = 0$:

$$
x^2 + y^2 = 0
$$

Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real numbers, the sum can only be $0$ when $x = 0$ and $y = 0$. Thus:

$$
(x, y, z) = (0, 0, 0)
$$

The cross-section is indeed the single point $(0, 0, 0)$ (the vertex of the surface).

2. **Property 2 — For $z > 0$, cross-sections are circles with increasing radius:**
Substitute $z = c$ where $c > 0$:

$$
x^2 + y^2 = c = (\sqrt{c})^2
$$

This is a circle in the horizontal plane $z = c$ with radius:

$$
R(c) = \sqrt{c}
$$

As $c$ increases, the derivative $\frac{dR}{dc} = \frac{1}{2\sqrt{c}} > 0$ is strictly positive, meaning the radius $R(c) = \sqrt{c}$ increases monotonically with height $z$.

3. **Property 3 — Vertical cross-sections through $Oz$ are parabolas:**
Any vertical plane passing through the $Oz$ axis can be described in cylindrical polar coordinates by fixing an angle $\theta$:

$$
x = t \cos\theta, \qquad y = t \sin\theta
$$

where $t \in \mathbb{R}$ is the horizontal distance from the $z$-axis.
Substitute these parametric expressions into $z = x^2 + y^2$:

$$
\begin{aligned}
z &= (t \cos\theta)^2 + (t \sin\theta)^2 \\
  &= t^2 \cos^2\theta + t^2 \sin^2\theta \\
  &= t^2 (\cos^2\theta + \sin^2\theta) \\
  &= t^2
\end{aligned}
$$

The resulting relation $z = t^2$ is a standard upward-opening parabola with vertex at $t = 0$ ($z = 0$). Because this holds identically for every angle $\theta \in [0, 2\pi)$, every vertical cross-section through the $z$-axis is an identical parabola.

3. **Evaluation:**
- The proposed equation $z = x^2 + y^2$ uniquely satisfies all three geometric conditions.
- This surface is known as an **elliptic paraboloid of revolution** (or **circular paraboloid**).

## Final Answer

$$
\mathrm{Proposed\ equation:} \quad z = x^2 + y^2
$$

This equation represents a **circular paraboloid of revolution** (elliptic paraboloid), which satisfies:
1. $z = 0 \implies x^2 + y^2 = 0 \implies (0,0,0)$ (a single point).
2. $z = c > 0 \implies x^2 + y^2 = c \implies \mathrm{circle\ of\ increasing\ radius\ } R = \sqrt{c}$.
3. Vertical slices through $Oz$ at angle $\theta$ yield $z = t^2$, which are parabolas opening along the $z$-axis.
