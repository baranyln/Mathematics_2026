# Problem 11 Solution

## Problem Statement
Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Horizontal Cross-Sections of Quadric Surfaces of Revolution:
  Rearranging each equation into the form $x^2 + y^2 = f(z)$ yields horizontal circular cross-sections in planes $z = c$:
  - If $f(c) > 0$, the cross-section is a circle with real radius $r = \sqrt{f(c)}$.
  - If $f(c) = 0$, the cross-section is a single point (vertex).
  - If $f(c) < 0$, the intersection is empty (no real points).
- Hyperboloid of One Sheet: $x^2 + y^2 - z^2 = 1 \iff x^2 + y^2 = 1 + z^2$. Since $1 + z^2 \ge 1 > 0$ for all $z \in \mathbb{R}$, horizontal cross-sections exist at every height, forming a single connected surface.
- Hyperboloid of Two Sheets: $x^2 + y^2 - z^2 = -1 \iff x^2 + y^2 = z^2 - 1$. For $|z| < 1$, $z^2 - 1 < 0$, creating an empty gap between two disconnected sheets ($z \ge 1$ and $z \le -1$).
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We compare two quadric surfaces with rotational symmetry around the $z$-axis:
- Surface 1: $x^2 + y^2 - z^2 = 1 \iff x^2 + y^2 = 1 + z^2$
- Surface 2: $x^2 + y^2 - z^2 = -1 \iff x^2 + y^2 = z^2 - 1$

For each surface, we analyze the existence and radii of horizontal circular cross-sections for multiple test heights $z = c \in \{0, \pm 1, \pm 2, \pm 3\}$, explain the qualitative topological differences, and present 3D sketches of both surfaces.

2. **Intermediate Calculations:**

### Surface 1: $x^2 + y^2 - z^2 = 1$
Express the circular cross-section equation in the plane $z = c$:

$$
x^2 + y^2 = 1 + c^2
$$

Since $c^2 \ge 0$ for all $c \in \mathbb{R}$, we have $1 + c^2 \ge 1 > 0$ for every real height. Thus, a circular cross-section **always exists**:
- For $c = 0$: $x^2 + y^2 = 1 + 0 = 1 \implies \mathrm{Radius\ } r = \sqrt{1} = 1$ (the throat / waist circle).
- For $c = \pm 1$: $x^2 + y^2 = 1 + 1^2 = 2 \implies \mathrm{Radius\ } r = \sqrt{2} \approx 1.414$.
- For $c = \pm 2$: $x^2 + y^2 = 1 + 2^2 = 5 \implies \mathrm{Radius\ } r = \sqrt{5} \approx 2.236$.
- For $c = \pm 3$: $x^2 + y^2 = 1 + 3^2 = 10 \implies \mathrm{Radius\ } r = \sqrt{10} \approx 3.162$.

The radius $r(c) = \sqrt{1 + c^2}$ attains its minimum $r = 1$ at $z = 0$ and expands smoothly towards infinity as $|c| \to \infty$.

---

### Surface 2: $x^2 + y^2 - z^2 = -1$
Express the circular cross-section equation in the plane $z = c$:

$$
x^2 + y^2 = c^2 - 1
$$

A real solution exists if and only if $c^2 - 1 \ge 0 \iff |c| \ge 1$:
- For $c = 0$: $x^2 + y^2 = 0^2 - 1 = -1 < 0 \implies \mathbf{No\ real\ points}$ (empty cross-section).
- For $|c| < 1$ (e.g., $c = \pm 0.5$): $x^2 + y^2 = 0.25 - 1 = -0.75 < 0 \implies \mathbf{No\ real\ points}$.
- For $c = \pm 1$: $x^2 + y^2 = (\pm 1)^2 - 1 = 0 \implies (x, y) = (0, 0)$, giving the **two vertices** $(0, 0, 1)$ and $(0, 0, -1)$. Radius is $r = 0$.
- For $c = \pm 2$: $x^2 + y^2 = 2^2 - 1 = 3 \implies \mathrm{Radius\ } r = \sqrt{3} \approx 1.732$.
- For $c = \pm 3$: $x^2 + y^2 = 3^2 - 1 = 8 \implies \mathrm{Radius\ } r = \sqrt{8} = 2\sqrt{2} \approx 2.828$.

3. **Evaluation & Qualitative Comparison:**
- **Comparison Table of Radii:**

| Height $z = c$ | Surface 1 ($x^2+y^2=1+c^2$) | Surface 2 ($x^2+y^2=c^2-1$) |
|:---|:---|:---|
| $c = 0$ | Circle, $r = 1$ | **Empty** ($\emptyset$) |
| $c = \pm 0.5$ | Circle, $r = \sqrt{1.25} \approx 1.118$ | **Empty** ($\emptyset$) |
| $c = \pm 1$ | Circle, $r = \sqrt{2} \approx 1.414$ | Point vertices at $(0,0,\pm 1)$, $r = 0$ |
| $c = \pm 2$ | Circle, $r = \sqrt{5} \approx 2.236$ | Circle, $r = \sqrt{3} \approx 1.732$ |
| $c = \pm 3$ | Circle, $r = \sqrt{10} \approx 3.162$ | Circle, $r = 2\sqrt{2} \approx 2.828$ |

- **Qualitative Geometric Differences:**
1. **Connectivity:**
   - Surface 1 ($x^2 + y^2 - z^2 = 1$) is a **hyperboloid of one sheet**. It is a single, unbroken, connected surface shaped like an hourglass or cooling tower, with a non-zero waist circle of radius $1$ at $z = 0$.
   - Surface 2 ($x^2 + y^2 - z^2 = -1$) is a **hyperboloid of two sheets**. It consists of two entirely separate, disconnected pieces: an upper bowl opening upward starting from vertex $(0, 0, 1)$, and a lower bowl opening downward starting from vertex $(0, 0, -1)$.
2. **Central Region:**
   - Surface 1 passes directly through the $xy$-plane ($z = 0$), enclosing an open central throat.
   - Surface 2 has a complete "gap" of height $2$ spanning the horizontal slice band $-1 < z < 1$, where no points on the surface exist.
- **3D Sketches:**
  - *One-sheeted hyperboloid:* A connected hourglass surface with its minimal waist circle $x^2 + y^2 = 1$ ($r = 1$) highlighted at $z = 0$, flaring outward symmetrically as $|z|$ increases.

![Hyperboloid of one sheet x^2 + y^2 - z^2 = 1](images/problem_11_one_sheet.png)

  - *Two-sheeted hyperboloid:* Two disconnected cup-like sheets opening upward from $(0, 0, 1)$ and downward from $(0, 0, -1)$, separated by an empty gap across $-1 < z < 1$ around $z = 0$.

![Hyperboloid of two sheets x^2 + y^2 - z^2 = -1](images/problem_11_two_sheets.png)

## Final Answer

$$
x^2 + y^2 - z^2 = 1 \implies \mathrm{Cross-sections\ exist\ for\ all\ } z \in \mathbb{R}, \quad r(c) = \sqrt{1 + c^2} \ge 1
$$

$$
x^2 + y^2 - z^2 = -1 \implies \mathrm{Cross-sections\ exist\ only\ for\ } |z| \ge 1, \quad r(c) = \sqrt{c^2 - 1}
$$

$x^2 + y^2 - z^2 = 1$ is a **connected hyperboloid of one sheet** (hourglass shape), whereas $x^2 + y^2 - z^2 = -1$ is a **disconnected hyperboloid of two sheets** separated by an empty gap $-1 < z < 1$.
