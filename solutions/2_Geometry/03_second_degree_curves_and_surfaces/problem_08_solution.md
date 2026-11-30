# Problem 08 Solution

## Problem Statement
Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Canonical Form of a Sphere in $\mathbb{R}^3$:

$$
(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2
$$

where $(x_0, y_0, z_0)$ is the center of the sphere and $R > 0$ is its radius.
- Completing the Square in Three Variables:
  Group and complete squares independently for $x, y,$ and $z$:

$$
x^2 - 2x_0 x = (x - x_0)^2 - x_0^2, \quad y^2 - 2y_0 y = (y - y_0)^2 - y_0^2, \quad z^2 - 2z_0 z = (z - z_0)^2 - z_0^2
$$

- Point Verification: Choose cardinal boundary points along coordinate directions through the center $(x_0 \pm R, y_0, z_0)$ and check their validity in both the canonical form and the original general equation.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the general second-degree equation in three variables:

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

We will group the terms for each variable, complete the square for $x, y,$ and $z$, determine the canonical equation, identify the center $C$ and radius $R$, select two points on the sphere, and verify them in both equations.

2. **Intermediate Calculations:**
- **Step 1: Group terms by variable:**
Rearrange the polynomial into three separate single-variable groups:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) - 2 = 0
$$

- **Step 2: Complete the square for each group:**
1. For $x$:

$$
x^2 - 4x = (x - 2)^2 - 2^2 = (x - 2)^2 - 4
$$

2. For $y$:

$$
y^2 + 2y = (y + 1)^2 - 1^2 = (y + 1)^2 - 1
$$

3. For $z$:

$$
z^2 - 6z = (z - 3)^2 - 3^2 = (z - 3)^2 - 9
$$

Substitute these into the equation:

$$
\begin{aligned}
[(x - 2)^2 - 4] + [(y + 1)^2 - 1] + [(z - 3)^2 - 9] - 2 &= 0 \\
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 - (4 + 1 + 9 + 2) &= 0 \\
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 - 16 &= 0 \\
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 &= 16
\end{aligned}
$$

Since $16 = 4^2$, the canonical form is:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 4^2
$$

- **Step 3: Read off center and radius:**
Comparing with $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:
- Center: $C = (x_0, y_0, z_0) = (2, -1, 3)$
- Radius: $R = \sqrt{16} = 4$

- **Step 4: Select two simple points on the sphere:**
Starting from the center $C(2, -1, 3)$, displace by $R = 4$ along coordinate axes:
1. Point $P_1$: Displace along $+x$:

$$
P_1 = (2 + 4, -1, 3) = (6, -1, 3)
$$

2. Point $P_2$: Displace along $+z$:

$$
P_2 = (2, -1, 3 + 4) = (2, -1, 7)
$$

- **Step 5: Verify point $P_1(6, -1, 3)$:**
1. In canonical form:

$$
\begin{aligned}
(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 &= 4^2 + 0^2 + 0^2 \\
                                   &= 16 + 0 + 0 \\
                                   &= 16
\end{aligned}
$$

2. In original general form:

$$
\begin{aligned}
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 &= 6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 \\
                                  &= 36 + 1 + 9 - 24 - 2 - 18 - 2 \\
                                  &= 46 - 46 \\
                                  &= 0
\end{aligned}
$$

Point $P_1$ satisfies both equations.

- **Step 6: Verify point $P_2(2, -1, 7)$:**
1. In canonical form:

$$
\begin{aligned}
(2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 &= 0^2 + 0^2 + 4^2 \\
                                   &= 0 + 0 + 16 \\
                                   &= 16
\end{aligned}
$$

2. In original general form:

$$
\begin{aligned}
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 &= 2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 \\
                                  &= 4 + 1 + 49 - 8 - 2 - 42 - 2 \\
                                  &= 54 - 54 \\
                                  &= 0
\end{aligned}
$$

Point $P_2$ satisfies both equations.

3. **Evaluation:**
- Completing the square in three dimensions directly generalizes the circular planar case.
- The sphere is the locus of all points in $\mathbb{R}^3$ at distance $R = 4$ from center $C(2, -1, 3)$.

## Final Answer

$$
\mathrm{Canonical\ form:} \quad (x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

$$
\mathrm{Center:} \quad C = (2, -1, 3), \qquad \mathrm{Radius:} \quad R = 4
$$

$$
\mathrm{Point\ 1:} \quad P_1 = (6, -1, 3) \quad (\mathrm{verified\ in\ both\ forms})
$$

$$
\mathrm{Point\ 2:} \quad P_2 = (2, -1, 7) \quad (\mathrm{verified\ in\ both\ forms})
$$
