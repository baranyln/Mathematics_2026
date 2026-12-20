# Problem 04 Solution

## Question
Find the area of the region bounded by the graphs

$$
y = x
$$

and

$$
y = x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

## Applied Hint (`hints.md`)
This solution follows `hints.md`: neutral academic phrasing, dollar-only delimiters with blank lines surrounding every display block, `aligned` for multiline derivations, `\left[ F(x) \right]_{a}^{b}` for definite-integral evaluation brackets, and `\lvert ... \rvert` instead of raw vertical bars. The area between two continuous curves $f(x)$ and $g(x)$ on $[a, b]$ is given by $\int_a^b \lvert f(x) - g(x) \rvert\,dx$.

## Solution

### Variables and Definitions
Define the two continuous functions on $\mathbb{R}$:

$$
f(x) = x, \qquad g(x) = x^2.
$$

Here $x$ and $y$ are dimensionless Cartesian coordinates, so the resulting area $A$ is expressed in generic square units.

### Step 1. Intersection Points
The endpoints of the bounded region are determined by solving $f(x) = g(x)$:

$$
\begin{aligned}
x &= x^2 \\
x^2 - x &= 0 \\
x(x - 1) &= 0.
\end{aligned}
$$

By the zero-product property, the solutions are $x = 0$ and $x = 1$. Substituting back into $y = x$ yields the two intersection points:

$$
P_1 = (0, 0) \qquad \mathrm{and} \qquad P_2 = (1, 1).
$$

Therefore, the enclosed region lies entirely over the closed interval $x \in [0, 1]$.

### Step 2. Order of the Functions on $[0, 1]$
Consider the difference function:

$$
f(x) - g(x) = x - x^2 = x(1 - x).
$$

On the open interval $(0, 1)$, both factors satisfy $x > 0$ and $1 - x > 0$, so their product is strictly positive:

$$
x - x^2 > 0 \implies x > x^2 \qquad (\forall x \in (0, 1)).
$$

At the endpoints $x = 0$ and $x = 1$, equality holds ($f(x) = g(x)$). As a numerical check at the midpoint $x = \dfrac{1}{2}$:

$$
f\left(\frac{1}{2}\right) = \frac{1}{2} = 0.5 > \frac{1}{4} = 0.25 = g\left(\frac{1}{2}\right).
$$

Hence the line $y = x$ is the **upper curve** and the parabola $y = x^2$ is the **lower curve** throughout $[0, 1]$, so $\lvert x - x^2 \rvert = x - x^2$ on $[0, 1]$.

![Bounded region between y = x and y = x^2 for Problem 4](images/problem_04_area_between_curves.png)

### Step 3. Computation of the Area
Integrating the vertical distance (upper minus lower curve) over $[0, 1]$ gives:

$$
\begin{aligned}
A &= \int_{0}^{1} \lvert x - x^2 \rvert\,dx \\
  &= \int_{0}^{1} \left(x - x^2\right)\,dx \\
  &= \left[ \frac{x^2}{2} - \frac{x^3}{3} \right]_{0}^{1} \\
  &= \left(\frac{1^2}{2} - \frac{1^3}{3}\right) - \left(\frac{0^2}{2} - \frac{0^3}{3}\right) \\
  &= \frac{1}{2} - \frac{1}{3} \\
  &= \frac{3 - 2}{6} \\
  &= \frac{1}{6}.
\end{aligned}
$$

As a consistency check, the area under the line $y = x$ on $[0, 1]$ is the area of a right triangle with base $1$ and height $1$, equal to $\dfrac{1}{2}$, while the area under the parabola $y = x^2$ on $[0, 1]$ is $\dfrac{1}{3}$. Their difference is indeed $\dfrac{1}{2} - \dfrac{1}{3} = \dfrac{1}{6} \approx 0.1667$ square units.

### Interpretation
The lens-shaped region enclosed by the line $y = x$ above and the parabola $y = x^2$ below between $(0, 0)$ and $(1, 1)$ has an exact area of $\dfrac{1}{6}$ square units (one-sixth of the unit square $[0, 1] \times [0, 1]$).

## Final Answer

$$
P_1 = (0, 0), \qquad P_2 = (1, 1), \qquad A = \frac{1}{6}.
$$

The bounded region has exact area $\dfrac{1}{6}$ square units.
