# Problem 10 Solution

## Problem Statement
Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Cross-Section Method for Classifying Quadric Surfaces:
  Analyzing planar slices parallel to the coordinate planes reveals the spatial shape of a surface:
  - Vertical slices ($x = 0$ and $y = 0$) reveal the profile curves along the principal coordinate axes.
  - Horizontal slices ($z = c$) reveal the contour lines (level curves) at different heights.
- Elliptic Paraboloid: $z = \frac{x^2}{a^2} + \frac{y^2}{b^2}$ has vertical parabolic sections that both open upward, and horizontal sections that are ellipses (or circles when $a = b$) for $z > 0$.
- Hyperbolic Paraboloid: $z = \frac{x^2}{a^2} - \frac{y^2}{b^2}$ has vertical parabolic sections with opposite opening directions (one upward, one downward), and horizontal sections that are hyperbolas (or intersecting lines at $z = 0$), forming a characteristic saddle geometry.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We analyze two fundamental second-degree surfaces in $\mathbb{R}^3$:
- Surface 1: $z = x^2 + y^2$
- Surface 2: $z = x^2 - y^2$

For each surface, we evaluate the vertical cross-sections by setting $x = 0$ and $y = 0$, evaluate horizontal cross-sections by setting $z = c$ (considering cases $c > 0$, $c = 0$, and $c < 0$), present qualitative 3D sketches, and compare their geometric natures.

2. **Intermediate Calculations & Cross-Section Analysis:**

### Surface 1: $z = x^2 + y^2$ (Elliptic / Circular Paraboloid)
- **Cross-section by $x = 0$ (the $yz$-plane):**
Setting $x = 0$ yields:

$$
z = y^2
$$

In the vertical $yz$-plane, this is a **parabola** with vertex at $(0, 0, 0)$ opening upward in the positive $z$-direction.
- **Cross-section by $y = 0$ (the $xz$-plane):**
Setting $y = 0$ yields:

$$
z = x^2
$$

In the vertical $xz$-plane, this is a **parabola** with vertex at $(0, 0, 0)$ opening upward in the positive $z$-direction.
- **Cross-sections by $z = c$ (horizontal planes):**
Substitute $z = c$:

$$
x^2 + y^2 = c
$$

  1. **Case $c > 0$:** $x^2 + y^2 = (\sqrt{c})^2$ is a **circle** of radius $r = \sqrt{c}$ centered on the $z$-axis at $(0, 0, c)$. The radius expands monotonically as height $c$ increases.
  2. **Case $c = 0$:** $x^2 + y^2 = 0 \implies (x, y) = (0, 0)$, which is the single point $(0, 0, 0)$ (the lowest vertex of the bowl).
  3. **Case $c < 0$:** $x^2 + y^2 = c < 0$ has no real solutions (empty set). The surface lies entirely in the upper half-space $z \ge 0$.
- **Qualitative 3D Sketch:**
A smooth, rotational bowl-shaped surface with its lowest vertex at the origin $(0, 0, 0)$, curving symmetrically upward and outward like a satellite dish.

![Elliptic paraboloid z = x^2 + y^2](images/problem_10_elliptic_paraboloid.png)

---

### Surface 2: $z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle Surface)
- **Cross-section by $x = 0$ (the $yz$-plane):**
Setting $x = 0$ yields:

$$
z = -y^2
$$

In the vertical $yz$-plane, this is a **parabola** with vertex at $(0, 0, 0)$ opening **downward** in the negative $z$-direction.
- **Cross-section by $y = 0$ (the $xz$-plane):**
Setting $y = 0$ yields:

$$
z = x^2
$$

In the vertical $xz$-plane, this is a **parabola** with vertex at $(0, 0, 0)$ opening **upward** in the positive $z$-direction.
- **Cross-sections by $z = c$ (horizontal planes):**
Substitute $z = c$:

$$
x^2 - y^2 = c
$$

  1. **Case $c > 0$:** $x^2 - y^2 = c \implies \frac{x^2}{c} - \frac{y^2}{c} = 1$ is an equilateral **hyperbola** opening along the $x$-direction with vertices at $(\pm\sqrt{c}, 0, c)$ and asymptotes $y = \pm x$.
  2. **Case $c = 0$:** $x^2 - y^2 = 0 \implies (x - y)(x + y) = 0$, which represents **two intersecting straight lines** $y = x$ and $y = -x$ crossing at the origin $(0, 0, 0)$.
  3. **Case $c < 0$:** Set $c = -|c|$: $x^2 - y^2 = -|c| \implies y^2 - x^2 = |c|$, which is an equilateral **hyperbola** opening along the $y$-direction with vertices at $(0, \pm\sqrt{|c|}, c)$ and asymptotes $y = \pm x$.
- **Qualitative 3D Sketch:**
A horse-saddle or mountain-pass shape centered at the origin $(0, 0, 0)$. Moving along the $x$-axis curves upward like a parabola ($z = x^2$), while moving along the $y$-axis curves downward like an inverted parabola ($z = -y^2$). The origin is a saddle point (minimax point).

![Hyperbolic paraboloid z = x^2 - y^2](images/problem_10_hyperbolic_paraboloid.png)

3. **Evaluation:**
- The two paraboloids differ fundamentally in the sign between the quadratic terms.
- In $z = x^2 + y^2$, both vertical parabolas curve in the same direction (upward), enclosing a convex bowl with circular horizontal cross-sections.
- In $z = x^2 - y^2$, the vertical parabolas curve in opposite directions, producing a surface of negative Gaussian curvature whose horizontal cross-sections are hyperbolas that switch orientation above and below the saddle level $z = 0$.

## Final Answer

$$
z = x^2 + y^2 \implies
\begin{cases}
x = 0: & z = y^2 \quad (\mathrm{upward\ parabola}), \\
y = 0: & z = x^2 \quad (\mathrm{upward\ parabola}), \\
z = c > 0: & x^2 + y^2 = c \quad (\mathrm{circle\ of\ radius\ } \sqrt{c}).
\end{cases}
$$

$$
z = x^2 - y^2 \implies
\begin{cases}
x = 0: & z = -y^2 \quad (\mathrm{downward\ parabola}), \\
y = 0: & z = x^2 \quad (\mathrm{upward\ parabola}), \\
z = c \neq 0: & x^2 - y^2 = c \quad (\mathrm{hyperbola}), \\
z = 0: & y = \pm x \quad (\mathrm{two\ intersecting\ lines}).
\end{cases}
$$

$z = x^2 + y^2$ is an **elliptic paraboloid** (bowl shape), whereas $z = x^2 - y^2$ is a **hyperbolic paraboloid** (saddle shape).
