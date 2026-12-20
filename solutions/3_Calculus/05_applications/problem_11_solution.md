# Problem 11 Solution

## Question
The region under the graph

$$
y = \sqrt{x}, \qquad x \in [0, 4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines surrounding display blocks, `aligned` for multiline derivations, `\left[ F(x) \right]_{a}^{b}` for definite-integral evaluation brackets, and no prohibited LaTeX macros. Mathematically, it derives the volume of a solid of revolution around the $x$-axis from circular cross-sections via the disk method, $V = \int_{a}^{b} \pi \left[f(x)\right]^2 dx$.

## Solution

### Variables, Domain, and Geometric Region
The generating planar region $R$ is bounded by:

- upper boundary: $y = f(x) = \sqrt{x}$,
- lower boundary (axis of rotation): $y = 0$ (the $x$-axis),
- left and right limits: $x = 0$ and $x = 4$.

The function $f(x) = \sqrt{x}$ is continuous and non-negative on $[0, 4]$, with $f(0) = 0$ and $f(4) = 2$. Revolving $R$ through a full angle of $2\pi$ radians about the $x$-axis produces a solid circular paraboloid lying along the $x$-axis from $x = 0$ (vertex) to $x = 4$ (circular base of radius $2$). The volume $V$ is measured in generic cubic units.

### Part 1. Constructing the Disk-Method Integral
For each $x \in [0, 4]$, the cross-section perpendicular to the $x$-axis is a solid circular disk centered on the $x$-axis with radius

$$
r(x) = y = \sqrt{x}.
$$

The cross-sectional area at coordinate $x$ is:

$$
A(x) = \pi \left[r(x)\right]^2 = \pi y^2 = \pi \left(\sqrt{x}\right)^2 = \pi x.
$$

Applying the disk method over the interval $[0, 4]$ yields the volume integral:

$$
V = \int_{0}^{4} \pi y^2\,dx = \pi \int_{0}^{4} \left(\sqrt{x}\right)^2 dx = \pi \int_{0}^{4} x\,dx.
$$

(Note that $\left(\sqrt{x}\right)^2 = x$ holds without any sign ambiguity because $x \ge 0$ throughout $[0, 4]$.)

![2D generating region with vertical slice and 3D solid of revolution with highlighted circular disk for Problem 11](images/problem_11_solid_of_revolution.png)

### Part 2. Computing the Volume
Evaluating the definite integral step by step:

$$
\begin{aligned}
V &= \pi \int_{0}^{4} x\,dx \\
  &= \pi \left[ \frac{x^2}{2} \right]_{0}^{4} \\
  &= \pi \left(\frac{4^2}{2} - \frac{0^2}{2}\right) \\
  &= \pi \left(\frac{16}{2} - 0\right) \\
  &= 8\pi \approx 25.1327.
\end{aligned}
$$

**Sanity check:** The paraboloid is inscribed inside the right circular cylinder of radius $R = 2$ and length $L = 4$, whose volume is $\pi R^2 L = \pi (2^2)(4) = 16\pi$. The paraboloid occupies exactly half of the enclosing cylinder's volume ($\dfrac{1}{2} \cdot 16\pi = 8\pi$), which is a classic geometric property of paraboloids of revolution.

### Part 3. Origin of the Factor $\pi y^2$
To derive the formula from first principles, partition the interval $[a, b] = [0, 4]$ into $n$ narrow subintervals $[x_{k-1}, x_k]$ of width $\Delta x_k = x_k - x_{k-1}$, and choose a sample point $x_k^* \in [x_{k-1}, x_k]$ in each subinterval.

1. The narrow vertical rectangle of height $y_k^* = f(x_k^*)$ and width $\Delta x_k$ approximates the region $R$ over $[x_{k-1}, x_k]$.
2. Rotating this vertical rectangle about the $x$-axis sweeps out a thin right circular cylinder (a **disk**) whose:
   - circular base has radius $r_k = y_k^* = \sqrt{x_k^*}$, giving base area $\pi r_k^2 = \pi (y_k^*)^2$,
   - height (thickness) is $\Delta x_k$.
3. The volume of a cylinder is (base area) $\times$ (height), so the $k$-th disk has volume:

   $$
   \Delta V_k = \pi (y_k^*)^2\,\Delta x_k.
   $$

4. Summing all $n$ disk volumes gives a Riemann sum approximating the total solid volume:

   $$
   V \approx \sum_{k=1}^{n} \pi (y_k^*)^2\,\Delta x_k.
   $$

5. Passing to the limit as the maximum subinterval width $\max \Delta x_k \to 0$ converts the Riemann sum into the definite integral:

   $$
   V = \lim_{\max \Delta x_k \to 0} \sum_{k=1}^{n} \pi (y_k^*)^2\,\Delta x_k = \int_{0}^{4} \pi y^2\,dx.
   $$

Thus $\pi y^2$ is precisely the **area of the circular cross-section** perpendicular to the axis of rotation at position $x$, and multiplying by $dx$ turns that area into the volume element $dV = \pi y^2\,dx$ of an infinitesimally thin disk.

### Interpretation
Revolving the region beneath $y = \sqrt{x}$ over $[0, 4]$ about the $x$-axis generates a paraboloid of length $4$ and maximum base radius $2$, enclosing an exact volume of $8\pi \approx 25.13$ cubic units.

## Final Answer

$$
V = \pi \int_{0}^{4} \left(\sqrt{x}\right)^2 dx = \pi \int_{0}^{4} x\,dx = 8\pi \approx 25.1327.
$$

The volume of the solid of revolution is $8\pi \approx 25.1327$ cubic units.
