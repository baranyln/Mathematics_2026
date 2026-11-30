# Problem 02 Solution

## Problem Statement
Reduce

$$
x^2+y^2-6x+4y-3=0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Applied Hint (`hints.md`)
Following the repository guidelines in `hints.md`:
- Completing the Square: For quadratic expressions in two variables, group like terms and complete the square independently for $x$ and $y$:

$$
x^2 - 2 x_0 x = (x - x_0)^2 - x_0^2, \qquad y^2 - 2 y_0 y = (y - y_0)^2 - y_0^2
$$

- Canonical Form of a Shifted Circle:

$$
(x - x_0)^2 + (y - y_0)^2 = R^2
$$

where $(x_0, y_0)$ is the coordinates of the center and $R > 0$ is the radius.
- Point Verification: Select cardinal boundary points $X = (x_0 \pm R, y_0)$ or $(x_0, y_0 \pm R)$ and substitute into both canonical and original general forms to verify consistency.
- Formatting Standards: Display math with `$$` on separate lines, no `\text` macros, and all arithmetic steps shown explicitly.

## Detailed Step-by-Step Solution
1. **Setup & Method Selection:**
We are given the general second-degree polynomial equation:

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

We will group the $x$-terms and $y$-terms, complete the squares to convert the equation into canonical form $(x - x_0)^2 + (y - y_0)^2 = R^2$, identify the center $C(x_0, y_0)$ and radius $R$, choose two simple cardinal points on the circle, and evaluate them in both forms.

2. **Intermediate Calculations:**
- **Step 1: Group variables and complete the square:**
Group the $x$-dependent and $y$-dependent terms:

$$
(x^2 - 6x) + (y^2 + 4y) - 3 = 0
$$

Complete the square for $x$:

$$
x^2 - 6x = x^2 - 2(3)x = (x - 3)^2 - 3^2 = (x - 3)^2 - 9
$$

Complete the square for $y$:

$$
y^2 + 4y = y^2 + 2(2)y = (y + 2)^2 - 2^2 = (y + 2)^2 - 4
$$

Substitute these expressions back into the equation:

$$
\begin{aligned}
[(x - 3)^2 - 9] + [(y + 2)^2 - 4] - 3 &= 0 \\
(x - 3)^2 + (y + 2)^2 - 9 - 4 - 3 &= 0 \\
(x - 3)^2 + (y + 2)^2 - 16 &= 0 \\
(x - 3)^2 + (y + 2)^2 &= 16
\end{aligned}
$$

Since $16 = 4^2$, the canonical equation is:

$$
(x - 3)^2 + (y + 2)^2 = 4^2
$$

- **Step 2: Read off center and radius:**
Comparing with $(x - x_0)^2 + (y - y_0)^2 = R^2$:
- Center: $C = (x_0, y_0) = (3, -2)$
- Radius: $R = \sqrt{16} = 4$

- **Step 3: Select two simple points on the circle:**
Using the center $(3, -2)$ and radius $R = 4$:
1. Topmost point $P_1$: add $R = 4$ to the $y$-coordinate:

$$
P_1 = (3, -2 + 4) = (3, 2)
$$

2. Rightmost point $P_2$: add $R = 4$ to the $x$-coordinate:

$$
P_2 = (3 + 4, -2) = (7, -2)
$$

- **Step 4: Check point $P_1(3, 2)$ in both forms:**
1. In canonical form:

$$
(x - 3)^2 + (y + 2)^2 = (3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 0 + 16 = 16
$$

2. In original general form:

$$
\begin{aligned}
x^2 + y^2 - 6x + 4y - 3 &= 3^2 + 2^2 - 6(3) + 4(2) - 3 \\
                        &= 9 + 4 - 18 + 8 - 3 \\
                        &= 13 - 18 + 8 - 3 \\
                        &= -5 + 8 - 3 \\
                        &= 3 - 3 \\
                        &= 0
\end{aligned}
$$

Point $P_1(3, 2)$ satisfies both equations.

- **Step 5: Check point $P_2(7, -2)$ in both forms:**
1. In canonical form:

$$
(x - 3)^2 + (y + 2)^2 = (7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16 + 0 = 16
$$

2. In original general form:

$$
\begin{aligned}
x^2 + y^2 - 6x + 4y - 3 &= 7^2 + (-2)^2 - 6(7) + 4(-2) - 3 \\
                        &= 49 + 4 - 42 - 8 - 3 \\
                        &= 53 - 42 - 8 - 3 \\
                        &= 11 - 8 - 3 \\
                        &= 3 - 3 \\
                        &= 0
\end{aligned}
$$

Point $P_2(7, -2)$ satisfies both equations.

3. **Evaluation:**
- Completing the square transforms the implicit relation into explicit geometric parameters: center $C(3, -2)$ and radius $R = 4$.
- The two boundary points $(3, 2)$ and $(7, -2)$ verify the algebraic equivalence of the general and canonical representations.

## Final Answer

$$
\mathrm{Canonical\ form:} \quad (x - 3)^2 + (y + 2)^2 = 16
$$

$$
\mathrm{Center:} \quad C = (3, -2), \qquad \mathrm{Radius:} \quad R = 4
$$

$$
\mathrm{Point\ 1:} \quad P_1(3, 2) \quad \implies \quad 3^2 + 2^2 - 6(3) + 4(2) - 3 = 0
$$

$$
\mathrm{Point\ 2:} \quad P_2(7, -2) \quad \implies \quad 7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 0
$$
