# Problem 09 Solution

## Question
A closed right circular cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic prose, dollar-only delimiters with blank lines around every display block, `aligned` for multiline derivations, and no prohibited LaTeX macros. Mathematically, it reduces a two-variable constrained optimization problem to a single-variable objective on $(0, \infty)$ and proves global optimality using both the first-derivative sign analysis and the second-derivative convexity test.

## Solution

### Variables, Units, and Feasible Domain
Assume the fixed volume satisfies $V > 0$ (in generic cubic length units, $\mathrm{u}^3$). Define:

- $r$: base radius of the closed cylinder ($\mathrm{u}$),
- $h$: height of the cylinder ($\mathrm{u}$),
- $S$: total surface area (representing material usage, assuming uniform wall thickness; measured in $\mathrm{u}^2$).

For a physical cylinder enclosing positive volume, both dimensions must be strictly positive:

$$
r > 0 \qquad \mathrm{and} \qquad h > 0.
$$

### Part 1. Volume Constraint
The volume of a right circular cylinder equals the area of its circular base multiplied by its height:

$$
\pi r^2 h = V.
$$

### Part 2. Eliminating One Variable
Since $r > 0$, we have $\pi r^2 \neq 0$ and may solve the constraint equation for $h$ in terms of $r$:

$$
h = \frac{V}{\pi r^2}.
$$

Notice that for every $r \in (0, \infty)$, this yields $h > 0$ automatically (because $V > 0$). Hence the feasible domain for the radius is $r \in (0, \infty)$.

### Part 3. Surface Area as a Function of $r$
A **closed** cylinder consists of two circular bases (top and bottom, each of area $\pi r^2$) and one lateral surface (which unrolls into a rectangle of width $2\pi r$ and height $h$, giving area $2\pi r h$):

$$
S = 2\pi r^2 + 2\pi r h.
$$

Substituting $h = \dfrac{V}{\pi r^2}$ eliminates $h$:

$$
\begin{aligned}
S(r) &= 2\pi r^2 + 2\pi r \left(\frac{V}{\pi r^2}\right) \\
     &= 2\pi r^2 + \frac{2V}{r}, \qquad r \in (0, \infty).
\end{aligned}
$$

### Part 4. Minimizing the Material Usage
The function $S(r)$ is smooth (infinitely differentiable) on $(0, \infty)$. Differentiating with respect to $r$:

$$
\begin{aligned}
S'(r) &= \frac{d}{dr}\left(2\pi r^2 + 2V r^{-1}\right) \\
      &= 4\pi r - \frac{2V}{r^2} \\
      &= \frac{4\pi r^3 - 2V}{r^2}.
\end{aligned}
$$

Setting $S'(r) = 0$ (since $r > 0$, the denominator is non-zero):

$$
\begin{aligned}
4\pi r^3 - 2V &= 0 \\
4\pi r^3 &= 2V \\
r^3 &= \frac{V}{2\pi} \\
r^* &= \left(\frac{V}{2\pi}\right)^{1/3}.
\end{aligned}
$$

Since $V > 0$, this yields a unique positive critical point $r^* \in (0, \infty)$.

#### Verification of Global Optimality
1. **Second-derivative test:** Differentiating $S'(r)$ gives

   $$
   S''(r) = 4\pi + \frac{4V}{r^3} > 0 \qquad (\forall r \in (0, \infty)),
   $$

   because $4\pi > 0$, $V > 0$, and $r^3 > 0$. Therefore $S(r)$ is strictly convex on $(0, \infty)$, guaranteeing that $r^*$ is the **unique global minimum**.

2. **First-derivative sign analysis and boundary limits:**

   | Interval | Sign of $4\pi r^3 - 2V$ | Sign of $S'(r)$ | Behavior of $S(r)$ |
   | :---: | :---: | :---: | :--- |
   | $(0, r^*)$ | $-$ | $-$ | Strictly decreasing |
   | $r = r^*$ | $0$ | $0$ | Unique global minimum |
   | $(r^*, \infty)$ | $+$ | $+$ | Strictly increasing |

   At the boundaries of the open domain $(0, \infty)$:

   $$
   \lim_{r \to 0^+} S(r) = +\infty, \qquad \lim_{r \to \infty} S(r) = +\infty.
   $$

   Very thin, tall cans and very flat, wide cans both require arbitrarily large amounts of material.

#### Relation Between $h$ and $r$
Substituting $V = 2\pi (r^*)^3$ into the height formula $h = \dfrac{V}{\pi r^2}$:

$$
\begin{aligned}
h^* &= \frac{V}{\pi (r^*)^2} \\
    &= \frac{2\pi (r^*)^3}{\pi (r^*)^2} \\
    &= 2r^*.
\end{aligned}
$$

Equivalently, letting $d^* = 2r^*$ be the diameter of the base, $h^* = d^*$. The corresponding minimal surface area is:

$$
S_{\min} = 2\pi (r^*)^2 + 2\pi r^*(2r^*) = 6\pi (r^*)^2 = 3(2\pi)^{1/3} V^{2/3} \approx 5.5358\,V^{2/3}.
$$

![Optimal cylinder schematic with h = 2r and normalized surface area curve for Problem 9](images/problem_09_cylinder_optimization.png)

### Geometric Interpretation
To enclose a fixed volume $V$ using the least possible surface area, the **height of the closed cylinder must equal the diameter of its base** ($h^* = 2r^* = d^*$). Geometrically, this means:

- Any axial cross-section passing through the central axis of the cylinder is a **square** of side length $2r^*$.
- The lateral surface area ($2\pi r^* h^* = 4\pi (r^*)^2$) is exactly **twice** the combined area of the two circular lids ($2\pi (r^*)^2$), so the lateral wall accounts for $\dfrac{2}{3}$ of the total material and the two bases together account for $\dfrac{1}{3}$.

## Final Answer

$$
\begin{aligned}
\pi r^2 h &= V, \qquad h = \frac{V}{\pi r^2}, \\
S(r) &= 2\pi r^2 + \frac{2V}{r}, \qquad r \in (0, \infty), \\
r^* &= \left(\frac{V}{2\pi}\right)^{1/3}, \qquad h^* = 2r^* = d^*, \qquad S_{\min} = 3(2\pi)^{1/3} V^{2/3}.
\end{aligned}
$$
