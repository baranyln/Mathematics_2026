# Problem 09 Solution

## Problem Statement
Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Canonical Form of an Ellipsoid:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1
$$

where $a, b, c_0 > 0$ are the lengths of the semiaxes along the $x, y,$ and $z$ axes, respectively.
- Planar Cross-Sections (Slices) Parallel to Coordinate Planes:
  Substituting a constant slice parameter $z = c$ yields the planar curve lying in that horizontal plane:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1 - \frac{c^2}{c_0^2}
$$

  - If $|c| < c_0$, the right-hand side is positive, producing an ellipse scaled by the factor $\sqrt{1 - \frac{c^2}{c_0^2}}$.
  - If $|c| = c_0$, the section degenerates to a single tangent point $(0, 0, \pm c_0)$.
  - If $|c| > c_0$, no real points exist (empty set).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all algebraic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the second-degree surface equation in $\mathbb{R}^3$:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1
$$

We will extract the three semiaxis lengths $a, b, c_0$, analyze the equatorial cross-section $z = 0$, substitute an arbitrary horizontal slicing plane $z = c$ for $|c| < 4$, and describe the scaling behavior of the resulting family of ellipses.

2. **Intermediate Calculations:**
- **Step 1: Determine the semiaxis lengths:**
Compare with $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1$:

$$
a^2 = 9 \implies a = \sqrt{9} = 3
$$

$$
b^2 = 4 \implies b = \sqrt{4} = 2
$$

$$
c_0^2 = 16 \implies c_0 = \sqrt{16} = 4
$$

Thus:
- Semi-axis along the $x$-axis: $a = 3$
- Semi-axis along the $y$-axis: $b = 2$
- Semi-axis along the $z$-axis: $c_0 = 4$

- **Step 2: Describe the cross-section $z = 0$:**
Substitute $z = 0$ into the surface equation:

$$
\begin{aligned}
\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} &= 1 \\
\frac{x^2}{9} + \frac{y^2}{4} &= 1
\end{aligned}
$$

In the plane $z = 0$ (the $xy$-coordinate plane), this equation represents an **ellipse** centered at the origin $(0, 0, 0)$ with:
- Semi-major axis along $x$: $a = 3$ (vertices at $(\pm 3, 0, 0)$)
- Semi-minor axis along $y$: $b = 2$ (vertices at $(0, \pm 2, 0)$)
This is the largest horizontal cross-section of the ellipsoid (the equatorial ellipse).

- **Step 3: Analyze the cross-sections $z = c$ for $|c| < 4$:**
Set $z = c$ where $|c| < 4$:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$

Define the positive scaling constant:

$$
k(c) = 1 - \frac{c^2}{16} > 0 \quad (\mathrm{since\ } |c| < 4)
$$

Divide through by $k(c)$:

$$
\frac{x^2}{9 k(c)} + \frac{y^2}{4 k(c)} = 1 \iff \frac{x^2}{\left(3\sqrt{1 - \frac{c^2}{16}}\right)^2} + \frac{y^2}{\left(2\sqrt{1 - \frac{c^2}{16}}\right)^2} = 1
$$

In each horizontal plane $z = c$, the intersection curve is an **ellipse** centered at $(0, 0, c)$ with horizontal and vertical semiaxes:

$$
a(c) = 3\sqrt{1 - \frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}
$$

3. **Evaluation & Description of Slicing Behavior:**
- **Constant Aspect Ratio:**
For every slice $|c| < 4$, the ratio of the semiaxes remains constant:

$$
\frac{a(c)}{b(c)} = \frac{3\sqrt{1 - \frac{c^2}{16}}}{2\sqrt{1 - \frac{c^2}{16}}} = \frac{3}{2} = 1.5
$$

All horizontal cross-sections are geometrically similar ellipses.
- **Monotonic Shrinking:**
  - At $c = 0$, $k(0) = 1$, yielding the maximum semiaxes $a(0) = 3$ and $b(0) = 2$.
  - As $|c|$ increases away from $0$ towards $4$, the factor $1 - \frac{c^2}{16}$ decreases monotonically towards $0$.
  - Consequently, the ellipses shrink smoothly in size as the slicing plane moves upward or downward.
  - In the limiting cases $c = \pm 4$, $k(\pm 4) = 0$, and the ellipse contracts to a single point (the top pole $(0, 0, 4)$ and the bottom pole $(0, 0, -4)$).
  - For $|c| > 4$, $1 - \frac{c^2}{16} < 0$, so no real intersection points exist.

## Final Answer

$$
\mathrm{Semiaxis\ lengths:} \quad a = 3 \; (Ox), \quad b = 2 \; (Oy), \quad c_0 = 4 \; (Oz)
$$

$$
\mathrm{Cross-section\ } z = 0: \quad \frac{x^2}{9} + \frac{y^2}{4} = 1 \quad (\mathrm{ellipse\ with\ semiaxes\ } 3 \mathrm{\ and\ } 2)
$$

$$
\mathrm{Cross-sections\ } z = c \; (|c| < 4): \quad \frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1
$$

As $|c|$ increases from $0$ to $4$, the cross-sections are similar ellipses with semiaxes $3\sqrt{1 - \frac{c^2}{16}}$ and $2\sqrt{1 - \frac{c^2}{16}}$, shrinking monotonically from their maximum dimensions at $z = 0$ down to single points at $z = \pm 4$.
